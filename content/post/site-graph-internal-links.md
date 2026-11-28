---
title: "All internal links on this site"
date: 2026-11-28T20:07:57+01:00
draft: true
tags: ["this", "racket"]
categories: ["2026"]
---

This all started with me wanting to make a graph of all the internal links of
this blog. I remember reading a very long time ago that a healthy website has a
good amount of internal cross-links. This is not about self-promoting oneself
but just having some topical clusters means there's some general guidelines or
ideas leading the site forward.

Surely, Hugo provides us with a `sitemap.xml` but it only includes all links
exposed to the world reading this poor-man blog. We can ask, for example:

```shell
aliquote master?
» grep -o '<loc>[^<]*</loc>' public/sitemap.xml | sed 's/<loc>//;s/<\/loc>//' | wc -l
    5443
```

This is close to what Hugo reports when building the site actually:

```shell
aliquote master?
» make serve
hugo server -D -F --renderToMemory
Watching for changes in /Users/chl/Sites/aliquote/archetypes, /Users/chl/Sites/aliquote/content/{micro,post}, /Users/chl/Sites/aliquote/layouts/{_default,page,shortcodes}, /Users/chl/Sites/aliquote/static/{articles,css,files,img,js}, /Users/chl/Sites/aliquote/themes/aliquote/archetypes, /Users/chl/Sites/aliquote/themes/aliquote/layouts/{_default,micro,partials,tweet}, /Users/chl/Sites/aliquote/themes/aliquote/static/{css,fonts,js}
Watching for config changes in /Users/chl/Sites/aliquote/config.toml
Start building sites …
hugo v0.170.1+withdeploy darwin/arm64 BuildDate=2026-11-17T16:38:13Z VendorInfo=Homebrew


                  │  EN
──────────────────┼──────
 Pages            │ 5524
 Paginator pages  │  448
 Non-page files   │    0
 Static files     │ 1542
 Processed images │    0
 Aliases          │    1
 Cleaned          │    0

Built in 2227 ms
```

So I started writing a quick Python script to fetch all internal links in my
Hugo blog post, after having read [A Simple Link Checker for Hugo and Blogdown
Websites][1]. Nothing really fancy, until I realized there are more edge cases.

```python
import re
from pathlib import Path

LINK = re.compile(r'(?<!\!)\[([^\]]+)\]\((/(?:post|micro)[^)\s"]*)\)')

site_root_dir = Path("/Users/chl/Sites/aliquote/content/post")

for f in sorted(site_root_dir.rglob("*.md")):
    text = f.read_text(encoding="utf-8")
    matches = LINK.findall(text)
    if matches:
        print(f"\n{f}:")
        for anchor, url in matches:
            print(f" > [{anchor}]({url})")
```

In particular, I may sometimes happen to write cross-links using the site root
URL instead of relative links like `/post/foo`. Furthermore, this site is
getting old and it all started before TLS came up, so `http://` is as valid as
`https://`. Then, at some point, I decided to rewrite everything in Racket,
because why not.

Of course, I started simple, then wanted to add command-line arguments, and
finally a Graphviz output, which also means pruning isolated nodes with at most
one or two children before generating a giant SVG graph with `sfdp`. I’ll spare
you my thoughts on double-checking with Mathematica which have excellent
capabilities when it comes to dealing with graphs.ca This might be the subject
of a separate post. For scripts like this, I usually just iterate in my text
editor, and never commit anything but (sometimes) the final version.

Here's the full Racket program:

```racket
#lang racket

(require racket/cmdline)

(define link-pattern
  #px"(?<!\\!)\\[([^\\]]+)\\]\\(((?:https?://aliquote\\.org)?/(?:post|micro)[^)\\s\"]*)\\)")

;; Normalizes full URLs to root-relative paths to avoid "/post/foo" and
;; "https://aliquote.org/foo" be counted twice
(define (normalize-url url)
  (regexp-replace #px"^https?://aliquote\\.org" url ""))

(define (scan-markdown-links site-dir verbose?)
  (define content-dir (build-path site-dir "post"))
  (unless (directory-exists? content-dir)
    (raise-user-error 'scan-links "Content directory not found: ~a" content-dir))

  (define md-files
    (sort
     (for/list ([p (in-directory content-dir)]
                #:when (and (file-exists? p)
                            (path-has-extension? p #".md")))
       p)
     path<?))

  (define unique-urls (mutable-set))

  (define total-links
    (for/sum ([md-file (in-list md-files)])
      (define text (file->string md-file))
      (define matches (regexp-match* link-pattern text #:match-select cdr))
      (unless (null? matches)
        (when verbose?
          (printf "\n~a:\n" md-file))
        (for ([m (in-list matches)])
          (define anchor (first m))
          (define url (second m))
          (set-add! unique-urls (normalize-url url))
          (when verbose?
            (printf "  - [~a](~a)\n" anchor url))))
      (length matches)))

  (define total-pages (length md-files))
  (define unique-count (set-count unique-urls))
  (define avg-links
    (if (zero? total-pages)
        0.0
        (/ (exact->inexact total-links) total-pages)))

  (printf "--- Summary ---\n")
  (printf "Total pages scanned: ~a\n" total-pages)
  (printf "Total internal links: ~a\n" total-links)
  (printf "Unique internal links: ~a\n" unique-count)
  (printf "Average links per page: ~a\n" (~r avg-links #:precision 2)))

(module+ main
  (define verbose? (make-parameter #f))
  (define site-path (make-parameter "."))

  (command-line
   #:program "better-sitemap"
   #:once-each
   [("-v" "--verbose") "Output all matched links per page"
                                  (verbose? #t)]
   [("-p" "--path") dir "Path to the Hugo site root directory (default: .)"
                            (site-path dir)])

  (scan-markdown-links (site-path) (verbose?)))
```

This version does not include the generation of the dot file. As you may notice,
regex pattern are as awful as in Vim. Except the double escape of back-slashes,
it's quite the same as the `LINK` pattern in Python, after accounting for
possible site root issue. This works fine as a first pass, though. Problems
began to arise when it came to filtering the subcomponents of the graph.

```racket
(define (prune-low-degree-edges edges [min-deg 3])
  (define deg (make-hash))
  (for ([e (in-list edges)])
    (define u (first e))
    (define v (second e))
    (hash-update! deg u add1 0)
    ;; Avoid double-counting self-loops
    (unless (equal? u v)
      (hash-update! deg v add1 0)))

  (filter (λ (e)
            (and (>= (hash-ref deg (first e) 0) min-deg)
                 (>= (hash-ref deg (second e) 0) min-deg)))
          edges))
```

{{% music %}}Bananarama • *Give In To Me*{{% /music %}}

[1]: https://nanx.me/blog/post/link-checker/
