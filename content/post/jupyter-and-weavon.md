---
title: "Jupyter and Weavon"
date: 2026-12-24T12:28:09+01:00
draft: false
tags: ["misc"]
categories: ["2026"]
---

I rarely use Jupyter except I need its kernel for running Quarto. Recently, I
decided to try out [weavon][1] as a replacement to pandoc. I even made an alias
`~/.local/bin/pandoc` that points to weavon with pandoc settings, as recommended
in the on-line help. I also removed jupyterlab from my Homebrew directory which
means my Quarto installation broke since it relies on its python exec:

```shell
» echo $QUARTO_PYTHON
/opt/homebrew/opt/jupyterlab/libexec/bin/python
```

I tried to install jupterlab with uv, but I made the mistake of installing
jupyterlab which symlinks `jupyter-lab`, `jupyter-labextension`,
`jupyter-labhub` into `$HOME/.local/bin` but does not provide `jupyter` per se.
I finally found that I need to install `notebook`: [^1]

```shell
uv tool uninstall jupyterlab
uv cache clear
uv tool install notebook
```

Then I realized that I still don't have a valid Python version to point to
`$QUARTO_PYTHON`. In fact, we have to ask uv to expose the executables (from
`jupyter-core`) explicitly:

```shell
uv tool install --with-executables-from jupyter-core notebook
```

Now, we can update our default install and test if Quarto is happy with it:

```shell
» quarto check jupyter
Quarto 1.11.10
[✓] Checking Python 3 installation....OK
      Version: 3.13.7
      Path: /Users/chl/.local/share/uv/tools/notebook/bin/python
      Jupyter: 5.9.1
      Kernels: python3, racket, clojure, wolfram, julia, common-lisp

(|) Checking Jupyter engine render....[IPKernelApp] WARNING | Kernel is running over TCP without encryption. All communication (including code and outputs) is sent in plain text and is susceptible to eavesdropping. Use IPC transport or launch with kernel manager-provisioned CurveZMQ keys to enable transport encryption.
[✓] Checking Jupyter engine render....OK
```

And it looks it works as before when rendering a Quarto document to PDF, with
weavon as a replacement to pandoc.

{{< figure src="/img/2026-12-24-13-04-58.png" >}}

I got 303.4MB (pandoc) of free space. I don't think uv's `jupyter` is larger
than Homebrew's one.

```shell
» ls ~/.local/share/uv/tools
notebook/  osxphotos/ pytest/    ruff/      ty/

» du -sh ~/.local/share/uv/tools
340M    /Users/chl/.local/share/uv/tools
```

{{% music %}}Massive Attack • *Angel*{{% /music %}}

[^1]: Apparently it also possible to install the old notebook version with
    `nbclassic` instead of `notebook`.

[1]: https://weavon.org
