---
title: "Wolfram pretty helper functions"
date: 2026-12-24T11:35:52+01:00
draft: true
tags: ["mathematica"]
categories: ["2026"]
---

For my biostats project, I often export results laid out as Datasets and the
plain ASCII text rendering is not great, IMO. I also need to export a bunch of
graphics as PDF with a specific aspect ratio and resolution.

For the second and easier task, I started with a [suggestion][1] from Wolfram
SE:

```wolfram
export[args__] := Export[args, ImageSize -> {8*72, 6*72}];
```

Then I thought that it would be great if I could just type `export[fig01];`
instead of `export["figs/fig-01-01.pdf", fig01];` since figures are numbered
consecutively in each handout, and each handout in turn is also numbered. Here's
what I came up with:

```wolfram
SetAttributes[export, HoldFirst];

export[expr_, opts___] := Module[{pad, src, fileno, figname, figno, path},
  pad[str_] := IntegerString[ToExpression[str], 10, 2];
  fileno = pad @ First[StringCases[FileBaseName[$InputFileName], DigitCharacter ..], "0"];
  figname = ToString[Unevaluated[expr]];
  figno = With[{m = StringCases[figname, DigitCharacter ..]},
    If[m =!= {}, pad[First[m]], figname]
  ];
  path = FileNameJoin[{"figs", "fig-" <> fileno <> "-" <> figno <> ".pdf"}];
  Export[path, expr, opts, ImageSize -> {8*72, 6*72}]
];

export[path_String, expr_, opts___] := Export[path, expr, opts, ImageSize -> {8*72, 6*72}];
```

While in I also included zero-padding, which is probably more convenient. The
only thing that really matters here is to prevent `fig1` or `fig01` to being
evaluated in the first place, hence the `HoldFirst` setting at the top. Note
that I also assume that the `figs/` directory already exists.

As for formatting Dataset as plain text tables, it was a little bit more
involved since I wanted to have both Markdown and Org mode export options, the
latter being closer to what Hmisc uses under the hood in R. Although there are
some options to pretty print R or Julia data frames and tables in Quarto, I
found nothing for Wolfram Datasets.

{{% music %}}Marta & Tricky • *Out The Way*{{% /music %}}

[1]: https://stackoverflow.com/a/23143451
