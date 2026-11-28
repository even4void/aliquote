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
finally a Graphviz output.

{{% music %}}Bananarama • *Give In To Me*{{% /music %}}

[1]: https://nanx.me/blog/post/link-checker/
