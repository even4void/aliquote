---
title: "Chicken 6 on macOS"
date: 2026-12-25T10:30:22+01:00
draft: false
tags: ["scheme"]
categories: ["2026"]
---

## Managing eggs

I updated my Chicken scheme installation as soon as v6 was published, via
Homebrew, but I didn't do any Scheme since then, only Racket. Of course, all my
eggs are outdated and I needed to reinstall them.

I follow (more or less) XDG conventions for storing things on my Mac and I have
this environment variables defined in my Zsh config:

```shell
export CHICKEN_INSTALL_REPOSITORY="$HOME/.local/lib/scheme/chicken"
export CHICKEN_REPOSITORY_PATH="$HOME/.local/lib/scheme/chicken:/opt/homebrew/Cellar/chicken/6.1.0/lib/chicken/12"
```

You can check where's your local directory for Chicken eggs using the following:

```shell
csi -R chicken.platform -p '(repository-path)'
```

First, I copied all the libraries I installed:

```shell
ls /Users/chl/.local/lib/scheme/chicken/*.egg-info \
  | xargs -n 1 basename -s .egg-info > ~/chicken-eggs-list.txt
```

And then I reinstall everything from scratch. It may take a while depending on
what you install. In my case I have some BLAS-related numerical libraries and so
it took about 5-7 minutes:

```shell
while read -r egg; do
  chicken-install "$egg"
done < ~/chicken-eggs-list.txt
```

## Working with Quarto

To the best of my knowledge, there's no established Jupyter kernel for Chicken 6
but it is quite easy to build one based on `csi`. On macOS, we can put kernels
either in `$HOME/.local/share/jupyter` or `$HOME/Library/Jupyter/`. I choose the
latter since all my kernels are already in this directory.

If you don't have Jupyter on your machine, first install it (Homebrew or
uv[^1]):

```python
uv tool install --with pexpect --with-executables-from jupyter-core notebook
```

Next, we need a wrapper to talk to the server. Here's the critical part of [this
script][1], which is otherwise copy-pasted from other existing kernels:

```python
        self.proc = subprocess.Popen(
            ['/opt/homebrew/bin/csi', '-:c', '-n', '-q'],
            stdin=subprocess.PIPE,
            stdout=subprocess.PIPE,
            stderr=subprocess.STDOUT,
            text=True,
            bufsize=1,
            env=env,
        )
```

As for `kernel.json`, it reads:

```json
{
  "argv": [
    "/Users/chl/.local/share/uv/tools/notebook/bin/python",
    "/Users/chl/Library/Jupyter/kernels/chicken/chicken_kernel.py",
    "-f",
    "{connection_file}"
  ],
  "display_name": "CHICKEN Scheme",
  "language": "scheme"
}
```

Be sure to point to the virtual environment or the right Python you use for
Jupyter. I everything goes well, you should now be able to use this new kernel
and Quarto will find it as well:

```shell
» quarto check jupyter
Quarto 1.11.10
[✓] Checking Python 3 installation....OK
      Version: 3.13.7
      Path: /Users/chl/.local/share/uv/tools/notebook/bin/python
      Jupyter: 5.9.1
      Kernels: python3, racket, clojure, wolfram, chicken, julia, common-lisp
```

If everything works, you'll be able to compile Quarto document with the Chicken
kernel just defined:

{{< figure src="/img/2026-12-25-10-03-26.png" >}}

{{% music %}}Morrissey • *Maladjusted*{{% /music %}}

[^1]: If you install Jupyter via `uv tool` like I did, you'll likely need to
    install libzmq along the way (`brew install zeromq`) since other kernels,
    like [iracket][2], depend on it. Good news is that in the case of Racket,
    you no longer need to [symlink the dylib][3] into Racket `lib` directory
    like in the past since it is able to find it directly now (or maybe I was
    doing something wrong previously).

[1]: /pub/chicken_kernel.py
[2]: https://docs.racket-lang.org/iracket/index.html
[3]: /micro/2025-03-04-20-19-14/
