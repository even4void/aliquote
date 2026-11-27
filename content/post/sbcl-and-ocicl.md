---
title: "SBCL and OCICL on macOS"
date: 2026-11-27T20:24:17+01:00
draft: false
tags: ["apple", "lisp"]
categories: ["2026"]
---

I'm quick jotting some notes about my recent installation of SBCL and OCICL on
macOS. Once again I got tired of [Roswell][1]: It crashed and I to reinstall
everything on two occasions recently, I barely use the shebang-based scripting
facilities and I find it cumbersome to have to create an external command `sbcl`
to `ros exec` the main executable.

So I decided I would go with SBCL alone, and I thought it was a good opportunity
to install [OCICL][2] along the way. This would also allow me to use another
vibe-coded project, [icl][3].

If everything goes okay for you, you should end up with something like:

```shell
~
» alias sbcl
sbcl='sbcl --userinit ~/.config/sbcl/init.lisp'

~
» sbcl --eval '(format t "~&Registries: ~A~%" (remove-if-not (lambda (x) (member x '\''(:quicklisp :ocicl))) *features*))' --eval '(quit)'
This is SBCL 2.6.10, an implementation of ANSI Common Lisp.
More information about SBCL is available at <http://www.sbcl.org/>.

SBCL is free software, provided as is, with absolutely no warranty.
It is mostly in the public domain; some portions are provided under
BSD-style licenses.  See the CREDITS and COPYING files in the
distribution for more information.
Registries: (OCICL QUICKLISP)
```

Note the alias, defined in my Zsh config directory. I was unable to inform SBCL
to use XDG-compliant directory, I'm probably dumb.

First step is to install SBCL and OCICL with Homebrew, as well as optional
packages for icl, then Quicklisp:

```shell
brew install sbcl ocicl mpfr libfixposix
curl -O https://beta.quicklisp.org/quicklisp.lisp
```

You may want to install[rlwrap][4] but we can be fine with linedit too. I'll
show you later. Create a config file in your `$HOME/.config`, or use default
location for SNCL init file:

```shell
mkdir ~/.config/sbcl
vim ~/.config/sbcl/init.lisp
```

Here's the `init.lisp` in all its glory:

```lisp
(require :asdf)

#-quicklisp
(let ((quicklisp-init (merge-pathnames ".local/share/quicklisp/setup.lisp"
                                       (user-homedir-pathname))))
  (when (probe-file quicklisp-init)
    (load quicklisp-init)))

#-ocicl
(let ((ocicl-init (merge-pathnames ".local/share/ocicl/ocicl-runtime.lisp"
                                   (user-homedir-pathname))))
  (when (probe-file ocicl-init)
    (load ocicl-init)))

(asdf:initialize-source-registry
 (list :source-registry
       (list :directory (uiop:getcwd))
       :inherit-configuration))

#+(and sbcl (not swank) (not slynk))
(when (and (interactive-stream-p *standard-input*)
           (not (member (uiop:getenv "TERM") '("dumb" nil) :test #'equal))
           (find-package :ql))
  (ignore-errors
    (ql:quickload :linedit :silent t)
    (uiop:symbol-call :linedit :install-repl :wrap-current t :eof-quits t)))
```

Some words of caution here: I decided to install Quicklisp and OCICL in
`~/.local/share/`. If one or the other is not installed, this init file will
just ignore it. Installation of linedit is as easy as running:

```shell
sbcl --userinit ~/.config/sbcl/init.lisp --eval '(ql:quickload :linedit)' --eval '(quit)'
```

Then proceed with icl, using the instructions provided on GitHub: clone the repo
wherever you want (I use `~/.local/lib/icl`), and run `ocicl install && make`.
You can then symlink the executable in `~/.local/bin` or whichever directory
fits you best.

If everything went well, you might want to check the OCICL tree:

```shell
~ 1m25s
» ocicl --global tree
/Users/chl/.local/share/ocicl/ocicl.csv
├─ alexandria
├─ babel
├─ babel-streams
├─ babel-tests
├─ cffi
├─ cffi-examples
├─ cffi-grovel
├─ cffi-libffi
├─ cffi-tests
├─ cffi-toolchain
├─ cffi-uffi-compat
├─ linedit
├─ osicat
├─ terminfo
├─ trivial-features
├─ trivial-features-tests
└─ uffi
```

If any item appears in red or suffixed with a `!`, then it either means that
your installation tree is not correct or that a more recent version of the
package do exist.

You can disable icl colors by invoking it as `NO_COLOR=1 icl`, or by setting
`(setf icl:*colors-enabled* nil)` in `~/.config/icl/config.lisp` . Maybe a
`DUMB` terminal would do the trick as well. As for OCICL, `ocicl --color never`
will do the trick.

{{% music %}}Ladytron • *Until The Fire*{{% /music %}}

[1]: https://roswell.github.io
[2]: https://github.com/ocicl/ocicl
[3]: https://github.com/atgreen/icl
[4]: https://github.com/hanslub42/rlwrap
