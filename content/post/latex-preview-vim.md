---
title: "Previewing Latex equations in Vim"
date: 2026-12-15T18:44:54+01:00
draft: false
tags: ["vim", "tex"]
categories: ["2026"]
---

Even if I'm comfortable reading $\LaTeX$ math expression as is, I sometimes wish
I could have a quick rendering of an equation as an image. I'm using Apple
Terminal which does not support rendering image directly, and I've stopped
trying to use Sixel at all costs. On macOS we have LateXiT app that comes
bundled with macTeX, but it is slow as hell. I tried disabling the defualt
preamble, but we need to keep the document class anyway, otherwise it get
rewritten. I wrote a custom fmt file that I put in
`~/Library/texmf/web2c/pdftex`, but it didn't help speeding up the rendering of
inline equations. It's not my pdflatex, which compile in sub-seconds the given
expression.

Now, since I already use `qlmanage` to quickly visualize any file from the
terminal, I though it might be a good fit for this task as well. Here's the
final result:

{{< figure src="/img/2026-12-15-19-00-17.png" >}}

And here's the Vim function that takes care of all of this:

```vim
function! general#quick_preview_math() abort
  let l:save_reg = @"
  let l:save_regtype = getregtype('"')
  silent normal! gvy
  let l:eq = trim(@")
  call setreg('"', l:save_reg, l:save_regtype)

  if empty(l:eq)
    return
  endif

  if l:eq =~# '^\%(\\begin{\|\\\[\|\\(\|\$\)'
    let l:body = split(l:eq, "\n")
  else
    let l:body = ['$' . l:eq . '$']
  endif

  let l:tex = [
        \ '\documentclass[preview,border=6pt]{standalone}',
        \ '\usepackage{amsmath,amssymb}',
        \ '\begin{document}'
        \ ] + l:body + [
        \ '\end{document}'
        \ ]

  call writefile(l:tex, '/tmp/vim_eq.tex')

  let l:cmd = 'pkill -f "qlmanage -p /tmp/vim_eq.pdf" 2>/dev/null || true; '
        \ . 'cd /tmp && pdflatex -interaction=nonstopmode -output-directory=/tmp vim_eq.tex >/dev/null '
        \ . '&& ( '
        \ . '  osascript -e ''tell application "System Events" to repeat 20 times'' '
        \ . '  -e ''if exists process "qlmanage" then'' '
        \ . '  -e ''set frontmost of process "qlmanage" to true'' '
        \ . '  -e ''exit repeat'' '
        \ . '  -e ''end if'' '
        \ . '  -e ''delay 0.05'' '
        \ . '  -e ''end repeat'' >/dev/null 2>&1 & '
        \ . '  qlmanage -p /tmp/vim_eq.pdf >/dev/null 2>&1; '
        \ . '  rm -f /tmp/vim_eq.tex /tmp/vim_eq.pdf /tmp/vim_eq.aux /tmp/vim_eq.log /tmp/l3backend-pdftex.* ./l3backend-pdftex.* '
        \ . ')'

  call job_start(['/bin/sh', '-c', l:cmd])
endfunction
```

This function receives a visual selection that is inserted into a minimal
$\LaTeX$ document. The command (`l:cmd`) is excessively long but only the first
three lines are important. The rest is Apple Script to make the qlmanage window
frontmost. It would even be better to delete the temporary file afterwards.[^1]

{{% music %}}Talking Heads • *Ruby Dear*{{% /music %}}

[^1]: I do this for Typora which acts as a previewer for my Markdown buffers.
