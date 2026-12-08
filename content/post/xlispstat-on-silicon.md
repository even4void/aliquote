---
title: "XLispstat on Silicon"
date: 2026-12-06T11:06:12+01:00
draft: false
tags: ["apple", "lisp"]
categories: ["2026"]
---

TL;DR That was a long journey. When I [last talked][1] about xlispstat, I was
working on a Linux distro. I'm back to my [biostatistical computing][2] and I
wanted to check some of my Lispstat code, I got an error on macOS Golden Gate. I
installed xlispstat from Homebrew and everything seemed to work fine when using
it as a simple calculator (you know, `(+ 1 2)`)):

```shell
~/.config/vim
» brew info xlispstat
==> xlispstat (installed): stable 3.52.23 (bottled)
Statistical data science environment based on Lisp
https://homepage.stat.uiowa.edu/~luke/xls/xlsinfo/
Installed (on request)
From: https://github.com/Homebrew/homebrew-core/blob/HEAD/Formula/x/xlispstat.rb
License: HPND-sell-variant
==> Installed Versions
xlispstat (installed) 3.52.23_1 (42 files, 2.4MB) [Linked]
==> Dependencies
Required (1): libx11 (installed)
Recursive Runtime (5): all installed ✔
```

The error came from a very basic `read-data-columns` instruction. I haven't
installed XQuartz yet, but I don't think this was the issue in this case. I’d
told myself I was going to do it all without the graphics, but wait, if I can't
import any dataset, that's a problem.

Although I have a tarball of the source files somewhere on my HD, I thought it
would be quicker to fetch the source files from Homebrew directly:

```shell
cd ~/tmp
brew fetch --build-from-source xlispstat
tar -xzf "$(brew --cache --build-from-source xlispstat)" -C .
cd xlispstat-3-52-23
```

And then I tried to compile it myself:

```shell
CC="clang -Wno-implicit-int -Wno-int-conversion -D_FORTIFY_SOURCE=0" \
  ./configure --prefix="$HOME/.local/lib/xlispstat" \
  --x-includes=/opt/X11/include --x-libraries=/opt/X11/lib
```

I got plenty of errors, unrelated to the X server that I installed in the
meantime. I tried different settings for clang, and then, after half an hour or
so, having checked against Homebrew formula and all Google suggestions that I
could find, I gave up. I have tested it on Linux workstation, compiled it over
and over again in the past -- it's wonderful that we can still compile it after
all that years, isn't it?, so why not test the Apple native container to build a
micro-VM for it... The idea was pleasant, its implementation was far less,
though. But, in the end, I succeeded.

Here's the final Docker file I used:

```
FROM debian:bookworm-slim AS builder

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential ca-certificates curl libx11-dev \
 && URL="https://homepage.divms.uiowa.edu/~luke/xls/xlispstat/current/xlispstat-3-52-23.tar.gz" \
 && curl -fsSL "$URL" -o /tmp/xls.tar.gz \
 && tar -xzf /tmp/xls.tar.gz -C /tmp \
 && cd /tmp/xlispstat-3-52-23 \
 && CC="gcc -Wno-implicit-int -Wno-int-conversion" \
    ./configure --build=aarch64-unknown-linux-gnu --prefix=/usr/local \
 && make -j1 \
 && make install

FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    libx11-6 \
 && rm -rf /var/lib/apt/lists/*

COPY --from=builder /usr/local/bin/xlispstat /usr/local/bin/
COPY --from=builder /usr/local/lib/xlispstat /usr/local/lib/xlispstat

WORKDIR /work
ENTRYPOINT ["xlispstat"]
```

It's been a long time since I last wrote Docker stuff. I used a Debian slimbox
because one of our server runs a Debian distro and I tested the installation
process beforehand. The installation is quick and it works fine. Put this in
`$HOME/.config/containers/xlispstat/Containerfile` and build the vm using:

```shell
container build -t xlispstat-minimal ~/.config/containers/xlispstat
```

You can clean up compilation toolchain and artifacts with:

```shell
container builder stop && container builder delete
```

I then defined an alias in my Zsh directory to call it by its name:

```shell
xlispstat() {
  container system status >/dev/null 2>&1 || container system start >/dev/null

  local gw
  gw=$(container network inspect default 2>/dev/null | jq -r '.[0].status.ipv4Gateway // "192.168.64.1"')

  pgrep -xq X11.bin || {
    open -ga XQuartz
    for i in {1..50}; do
      DISPLAY=:0 xset q >/dev/null 2>&1 && break
      sleep 0.1
    done
  }

  DISPLAY=:0 xhost + >/dev/null

  container run -it --rm \
    -e DISPLAY="${GW:-$gw}:0" \
    -v "$(dirname "$PWD"):/project" \
    -w "/project/$(basename "$PWD")" \
    xlispstat-minimal "$@"
}
```

The very first line ensure that container daemon is started if it is not already
running. I don't want to let them run all day long on my machine, even if they
have a minimal RAM footprint.

If all this Looks simple, it took me another half an hour... All this because I
didn't restart my computer after installing XQuartz and I messed up with my
Terminal with XQuartz on or off each time.[^1]

Remember [XGobi][3]? We can install it as well, and the two of them only take
1.2 Go in Apple container directory.

{{< figure src="/img/2026-12-06-11-30-22.png" >}}

Happy statistics with LispStat and XGobi!

{{% music %}}Midlake • *Noble*{{% /music %}}

[^1]: BTW, you can launch the daemon simply using
    `launchctl load -w /Library/LaunchAgents/org.xquartz.startx.plist 2>/dev/null`.
    Then it's just a matter of defining `export DISPLAY=:0`.

[1]: /post/xlisp-arange/
[2]: https://github.com/even4void/biostats
[3]: /post/on-the-raise-and-fall-of-apple-products
