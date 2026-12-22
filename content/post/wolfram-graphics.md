---
title: "Wolfram graphics are hard sometimes"
date: 2026-12-22T21:16:34+01:00
draft: false
tags: ["mathematica", "dataviz"]
categories: ["2026"]
---

Making publication-ready graphics are hard with Mathematica. I mean, most of the
times, default graphics are already good-looking ones. I'm working hard on
completing my [biostats][1] project on GitHub. The idea is to replicate common
biostatistical analysis made in R with Stata, Python, Wolfram or some Lisp
favors. Here's a default plot from three years ago with Mathematica 13 which
displays age at diagnosis for a given disease for three different genotype
carriers:

{{< figure src="/img/2026-12-22-21-22-56.png" >}}

Not the best graphic of my life for sure, but it was a quick and easy one-liner:

```wolfram
d = Import["../data/polymorphism.dta", "Dataset"];
(* -%<-- *)
hist = GroupBy[d, "genotype"][All, Histogram[#, {30, 90, 5}] &, "age"];
fig01 = GraphicsRow[{hist[1], hist[2], hist[2]}];
```

A little more involved solution was the following snippet:

```wolfram
baseStyle = {
  FontFamily -> "Helvetica", FontSize -> 11, Frame -> True,
  FrameStyle -> Directive[GrayLevel[0.8]], GridLines -> Automatic,
  GridLinesStyle -> Directive[GrayLevel[0.92]], ImageSize -> {8*72, 6*72}
};
grouped = GroupBy[Normal[d], #genotype &];
genotypes = Sort[Keys[grouped]];
fig01 = GraphicsGrid[
  {Table[
    Histogram[
      grouped[g][[All, "age"]], {5},
      PlotLabel -> Style[g, Bold, 11],
      FrameLabel -> {"Age at diagnosis", If[g === First[genotypes], "Count", None]},
      ChartStyle -> RGBColor[0.27, 0.51, 0.71],
      ChartStyle -> EdgeForm[RGBColor[0.21, 0.39, 0.55]],
      PlotRange -> {{Automatic, Automatic}, {0, Automatic}},
      Evaluate@FilterRules[baseStyle, Options[Histogram]]
    ],
    {g, genotypes}
  ]}
];
```

{{< figure src="/img/2026-12-22-21-37-06.png" >}}

At least the colors are okay, but the y-axis exhibits varying ranges, subtitle
are not informative at all (Stata label were lost during importing). So here's a
better version:

```wolfram
lbls = <|1 -> "1.6/1.6", 2 -> "1.6/0.7", 3 -> "0.7/0.7"|>;
genotypes = Sort[Keys[grouped]];
ymax = Max[Table[HistogramList[grouped[g][[All, "age"]], {5}][[2]],
  {g, genotypes}]];

fig01 = GraphicsGrid[{Table[Histogram[grouped[g][[All, "age"]], {5},
  PlotLabel -> Style[Lookup[lbls, Round[g], g], Bold, 11],
  FrameLabel -> {"Age at diagnosis", If[g === First[genotypes], "Count", None]},
  ChartStyle -> Directive[RGBColor[0.27, 0.51, 0.71],
    EdgeForm[RGBColor[0.21, 0.39, 0.55]]],
  PlotRange -> {{Automatic, Automatic}, {0, ymax}},
  Evaluate@FilterRules[baseStyle, Options[Histogram]]],
  {g, genotypes}]}];
```

<small>Here, I'm testing my new formatting rules, BTW.</small>

{{< figure src="/img/2026-12-22-21-43-15.png" >}}

That's it! It's all in the details, as always.

{{% music %}}Paralysed Age • *Patricia in Pain*{{% /music %}}

[1]: https://github.com/even4void/biostats
