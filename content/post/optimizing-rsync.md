---
title: "Optimizing rsync for Hugo"
date: 2026-12-17T19:38:15+01:00
draft: false
tags: ["this"]
categories: ["2026"]
---

For a long time now I've been using a simple Makefile to sync my website with
GitHub and deploy it on a personal server. Basic tasks are just `serve` and
`deploy`. The `deploy` part takes care of syncing GH and the remote server. As
files accumulated in the `public` directory, all this syncing stuff started to
feel less snappy than it used to be some years ago.

As for an illustration, here's the original file transfers which will serve as
the baseline in what follows:

```shell
rsync -az ${LOCAL_DIR}/ ${USER}@${HOST}:~/${HOST_DIR}
# -%<--
make deploy  9,07s user 2,12s system 14% cpu 1:17,45 total
```

I know I can do better because I already got a significant speed up on my shell
scripts that take care of backing up part of it on a media SD. First off, it's
best to install a recent version from Homebrew. My `$PATH` is defined so that
`/opt/homebrew/bin` is the very first entry. Here, `rsync -a` will check both
file size and modification time while Hugo updates timestamps after every new
build. I don't use the `--delete` because I still have some leftovers on the
remote server that I never take time to inspect once for all. Also, ssh
handshake overhead probably adds some extra ms to the totalled timing. To sum
up, I'm sending all the files over and over again on the remote server.

I decided to try out a different upload strategy relying on checksums rather
than timestamps (`-c`) and to send the whole file (`-W`) instead of delta
transfers. Finally, I disabled pseudo-terminal allocation, X11 forwarding, and
SSH-level compression, as I do on one of the remote server I manage at work:

```shell
rsync -acW --info=stats2 -e "ssh -T -o Compression=no -x" \
    ${LOCAL_DIR}/ ${USER}@${HOST}:~/${HOST_DIR}
# -%<--
make deploy  8,34s user 2,51s system 14% cpu 1:17,36 total
```

As can be seen, this was not a great improvement: 1 minute and 17 seconds for
13.494 files (reg: 7.554, dir: 5.940, 1.31 GB)! Dropping the `-z` flag was
definitely not a great idea.

I ended up with what I will call the "best strategy" so far, namely compress
everything we can, switch from `-c` to `--size-only`, all this without wasting
time on images, videos and other tarballs:

```shell
rsync -aWz --size-only --skip-compress=jpg/jpeg/png/webp/gif/mp4/mp3/woff2/zip/gz \
   --info=stats2 ${LOCAL_DIR}/ ${USER}@${HOST}:~/${HOST_DIR} 

Number of files: 13.494 (reg: 7.554, dir: 5.940)
Number of created files: 0
Number of deleted files: 0
Number of regular files transferred: 0
Total file size: 1.310.989.686 bytes
Total transferred file size: 0 bytes
Literal data: 0 bytes
Matched data: 0 bytes
File list size: 49.152
File list generation time: 0,002 seconds
File list transfer time: 0,000 seconds
Total bytes sent: 404.508
Total bytes received: 23.966

sent 404.508 bytes  received 23.966 bytes  65.919,08 bytes/sec
total size is 1.310.989.686  speedup is 3.059,67
```

With all those new default parameters, I went from 41.6 s down to 6.1 s. After
removing the `--gc --minify` Hugo flags from the build step, I got a further
improvement, which is not really apparent from the first unminified file
transfer, but show larger improvements over successive runs:

```shell
Number of files: 13.494 (reg: 7.554, dir: 5.940)
Number of created files: 0
Number of deleted files: 0
Number of regular files transferred: 5.971
Total file size: 1.321.382.519 bytes
Total transferred file size: 94.393.456 bytes
Literal data: 94.393.456 bytes
Matched data: 0 bytes
File list size: 185.804
File list generation time: 0,002 seconds
File list transfer time: 0,000 seconds
Total bytes sent: 25.017.460
Total bytes received: 121.442

sent 25.017.460 bytes  received 121.442 bytes  1.026.077,63 bytes/sec
total size is 1.321.382.519  speedup is 52,56
make deploy  8,16s user 2,61s system 27% cpu 38,500 total
```

Now on a cold fresh run, I finally got interesting timing:

```shell
Number of files: 13.494 (reg: 7.554, dir: 5.940)
Number of created files: 0
Number of deleted files: 0
Number of regular files transferred: 3
Total file size: 1.321.383.005 bytes
Total transferred file size: 20.818.536 bytes
Literal data: 20.818.536 bytes
Matched data: 0 bytes
File list size: 49.152
File list generation time: 0,003 seconds
File list transfer time: 0,000 seconds
Total bytes sent: 5.749.060
Total bytes received: 24.014

sent 5.749.060 bytes  received 24.014 bytes  549.816,57 bytes/sec
total size is 1.321.383.005  speedup is 228,89
```

A 0 bytes transfer is now almost instant, pending the Hugo and Git i/o
operations:

```shell
sent 400.586 bytes  received 23.966 bytes  77.191,27 bytes/sec
total size is 1.321.383.005  speedup is 3.112,42
```

<br>

{{% alert note %}} 
<small>[2026-12-23]</small><br> Checking file sizes instead
of checksum made deployment really fast. However, the categories and tags pages
were not updated. A second round of try & test alternate strategies suggested I
could use a two-pass upload: first, upload all assets (`/img/` and `/files`)
which amount to 85% of the total size with `--size-only`, then upload the HTML
stuff with `-c` flag. Nice idea except that the real bottleneck was probably the
web host's disk I/O latency. In the end, I decided to make a snapshot of my
public directory, excluding all assets, and to upload the diff between this
snapshot and the current public directory before updating the previous snapshot
to the current state. Computing checksums on my HD is cheap compared to the
remote server. Here's the updated rule for my Makefile:

```shell
        @echo "\033[0;32m[+] Syncing media folders (size-only)\033[0m"
        rsync -aW --size-only \
                ${LOCAL_DIR}/img ${LOCAL_DIR}/files ${USER}@${HOST}:~/${HOST_DIR}
        @echo "\033[0;32m[+] Syncing changed HTML/XML/JS (local checksum)\033[0m"
        @mkdir -p ${SNAP1}
        @rsync -rcn --out-format='%n' \
                --exclude='/img/' --exclude='/files/' \
                ${LOCAL_DIR}/ ${SNAP1}/ | grep -v '/$$' | \
        rsync -aWz --files-from=- --info=stats2 \
                ${LOCAL_DIR}/ ${USER}@${HOST}:~/${HOST_DIR}
        @rsync -a --delete --exclude='/img/' --exclude='/files/' ${LOCAL_DIR}/ ${SNAP1}/
```

{{% /alert %}}

There are still some bottlenecks which are on the Hugo part, like I have some
partial and templates that take a fair amount of time:

```shell
» hugo --templateMetrics --templateMetricsHints                           
Start building sites … 
hugo v0.172.1+withdeploy darwin/arm64 BuildDate=2026-12-11T15:33:54Z VendorInfo=Homebrew


Template Metrics:

       cumulative       average       maximum      cache  percent  cached  total  
         duration      duration      duration  potential   cached   count  count  template
       ----------      --------      --------  ---------  -------  ------  -----  --------
          2.57  s     435.07 µs      21.41 ms         15        0       0   5907  _partials/header.html
          2.15  s     478.20 µs       8.43 ms          0        0       0   4493  tweet/single.html
          2.02  s       2.24 ms      21.60 ms          0        0       0    902  single.html
          1.46  s       3.25 ms      13.86 ms          0        0       0    450  index.html
        614.11 ms      10.07 ms     104.73 ms          0        0       0     61  rss.xml
        381.60 ms      13.75 µs       9.15 ms          0        0       0  27748  _markup/render-link.html
        162.37 ms     162.37 ms     162.37 ms          0        0       0      1  index.json
        158.39 ms      26.81 µs       2.02 ms        100        0       0   5907  _partials/head.html
        152.19 ms     152.19 ms     152.19 ms          0        0       0      1  micro/list.html
        106.36 ms       9.00 µs       3.91 ms        100        0       0  11814  _partials/_funcs/get-page-images.html
```

I'll need to find a way to optimize those partials and templates at some point.

Likewise, I guess it is possible to reduce GitHub transfer payload. As of this
writing, I only enabled background maintenance, and I will check back if
optimizing local packing improves the whole transfer rate. Other interesting
things I need to pay attention to:

```shell
git config --global pack.useSparse true
git config --global pack.threads 0
```

The first command is supposed to help with object counting on large repositories
with large histories, while the second asks to use all CPU cores when
compressing files. I still don't have a clear idea of how this behaves on newest
macOS with E/P cores (same for `make -j`, by the way), but we'll see.

{{% music %}}Soft Cell • *Chips on My Shoulder*{{% /music %}}
