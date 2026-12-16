---
title: "Spatial distribution of SNPs"
date: 2026-12-07T09:54:15+01:00
draft: false
tags: ["bioinformatics", "statistics"]
categories: ["2026"]
---

This post is related to a preceding one on quickly analyzing the [distribution
of SNPs][1] across genome reads. This time we are interested in the spatial
distribution of SNPs under a simplified model which considers random mutations
without selective pressure nor sequence bias.[^1] In that particular case, the
distribution of SNPs is expected to follow a homogeneous Poisson process,
according to which the probability of finding $k$ SNPs in a window of size $w$
on a genome is given by:

$$
  P(K = k) = \frac{(\lambda w)^{k}e^{-\lambda w}}{k!},
$$

where $\lambda$ reflects the average density of SNP per bp. Henceforth, the
distance between any two neighbor SNP follows an Exponential distribution, with
parameter $\lambda$.

This simplified model does not hold for biological species I am interested in,
and probably not at all except in textbooks. In practice, the distribution of
SNPs is largely inhomogeneous, with highly conserved or core regions in part of
the genome and highly variable ones in other accessory regions.[^2] This, of
course, depends on the species of interest, but this is how it approximately
works in Ascomycete genomes. Our previous attempt with an overdispersed Poisson
model (Negative Binomial Distribution) showed there's room for improvement.

I've tried fitting a mixture of a Negative Binomial (NB) and a flat Gaussian to
account for the long tailed behavior, but even with simulated data I couldn't
achieve good parameter fit. I got better results with a mixture of Geometric
PDFs, that account for different regimes of inter-variant spacings. It feels
better anyway because it has a more direct genomic interpretation: if we model
the inter-variant distance as the number of failures (non-variant bp) before the
next success, the PMF is $P(X = k) = (1 - p)^kp$ and mean spacing is
$\frac{1}{1 - p}$. Like the exponential law, it is a memoryless process (each bp
is viewed as an independent Bernoulli trial) and the distribution is highly
right-skewed (short inter-variant gaps are the most likely events). Using a
mixture of such distributions allows to consider different regimes, especially
for strains that depart from the casual behavior of some reference strains in
the Sordariales order. Note that the NB distribution remains a good candidate to
account for overdispersion which arises as a consequence of varying mutation
rates across chromosomes (or contigs since we are not lucky enough to have
perfectly annotated and segmented genomes in the lab). I did various other
things like comparing the tail of the distributions or comparing whether a
two-component mixture was enough for the reference strain, but I ran short of
time before submitting the paper. And there's a lot of literature review that I
would need to do beforehand.

{{< figure src="/img/2026-12-16-09-25-05.png" caption=`Survival function for the tail of the distributions (reference in blue)` >}}

For the final version of the article, I settled to analyse empirical CDFs,
together with 1-Wasserstein distances between target and reference strains. This
provided sensible results. Due to the large amount of data (around 200k SNPs per
target strain, with classical 20% MAPQ and PHRED threshold), some of Mathematica
built-in functions have gone haywire so I rewrote the empirical CDF and
Wasserstein distance myself. Here's how it looks like on a log scale:

{{< figure src="/img/2026-12-15-21-46-53.png" caption=`Empirical CDFs for various strains and the reference strain (solid black)` >}}

Clearly, the target strains exhibit a tail-shifted inter-variant distance
distribution, with an average increase of 100–120 bp compared to the reference
strain, whereas the lower 65% of inter-variant spacing remain close to that of
the reference strain. The closeness of the empirical CDFs as well as the
comparable Wasserstein distance (≈ 100-120) confirms that all those target
strains behave similarly.

{{% music %}}Machines of Loving Grace • *Animal Mass*{{% /music %}}

[^1]: We discussed a related issue a while ago already, see [Finding a DNA
    sequence in a genome][2], .

[^2]: McCarthy, C.G.P. & Fitzpatrick, D.A. (2019). [Pan-genome analyses of model
    fungal species][3]. Microbial Genomics, 5(2): 1-23.

[1]: /post/snp-distribution-analysis/
[2]: /post/dna-sequence-probability/
[3]: https://www.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000243
