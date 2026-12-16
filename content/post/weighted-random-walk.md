---
title: "Weighted Random Walk"
date: 2026-12-02T21:26:07+01:00
draft: false
tags: ["racket"]
categories: ["2026"]
---

Some weeks ago I read the entire blog of [Taliesin Beynon][1], and [Visualizing
random walks][2] attracted my attention. It took me some days but I finished
rewriting it in Racket. In passing, I added a weighting scheme for the choice of
the direction to choose.

So, the basic idea is to translate the following fold-based function to Racket:

```wolfram
RandomWalk[t_, weights_ : {1, 1, 1}] :=
  FoldList[Plus, 0, RandomChoice[weights -> {-1, 0, 1}, t]]
```

Here it is, with weights added as an additional parameter:

```racket
(define (random-walk t [weights '(1 1 1)])
  (define step-dist (discrete-dist '(-1 0 1) weights))
  (for/fold ([pos 0]
             [acc '(0)]
             #:result (reverse acc))
            ([step (in-list (sample step-dist t))])
    (define next (+ pos step))
    (values next (cons next acc))))
```

The author also defined a `Distribution` function which is rewritten as follows:

```racket
(define (bin-counts xs lo hi [step 1])
  (define n-bins (exact-floor (/ (- hi lo) step)))
  (define counts (make-vector n-bins 0))
  (for ([x (in-list xs)])
    (define idx (exact-floor (/ (- x lo) step)))
    (when (and (>= idx 0) (< idx n-bins))
      (vector-set! counts idx (add1 (vector-ref counts idx)))))
  (vector->list counts))

(define (distribution length n [weights '(1 1 1)])
  (define width (* 2.2 (sqrt length)))
  (define lo (- width))
  (define hi width)
  (define walks (for/list ([_ (in-range n)]) (random-walk length weights)))
  (define slices (apply map list walks))
  (for/list ([slice (in-list slices)])
    (bin-counts slice lo hi 1)))
```

As you may have noted, I'm relying on the `math/distributions` module
(`discrete-dist` and `sample`). Last step is to build a nice image of all of
this:

```racket
(define (array-plot matrix)
  (define rows (length matrix))
  (define cols (length (first matrix)))
  (define max-val (apply max (flatten matrix)))
  (define rects
    (for*/list ([(row r) (in-indexed matrix)]
                [(val c) (in-indexed row)])
      (define y0 (- rows r 1))
      (define y1 (- rows r))
      (define shade (inexact->exact (round (* 255 (- 1 (/ val (max 1 max-val)))))))
      (rectangles (list (vector (ivl c (+ c 1)) (ivl y0 y1)))
                  #:color (list shade shade shade)
                  #:line-style 'transparent)))
  (plot rects
        #:x-min 0 #:x-max cols
        #:y-min 0 #:y-max rows
        #:x-label "Bin"
        #:y-label "Time step (top = 0)"))
```

This heatmap-like plot is something I used to build a bivariate density plot for
a [toy example][3] earlier this year.

An example of using symmetric weights, like the author did, would be
`(array-plot (distribution 50 100 '(1 1 1)))` (middle panel below). And here are
some examples with various settings (left `'(5 1 1)`, right `'(1 1 2)`):

{{< fluid_imgs "pure-u-1-3|/img/wrw-511.png" "pure-u-1-3|/img/wrw-111.png" "pure-u-1-3|/img/wrw-112.png" >}}

{{% music %}}outlands • *Com Ocean (Sacred Animals vs Outlands)*{{% /music %}}

[1]: https://tali.link
[2]: https://tali.link/posts/random-walks/
[3]: /pub/bivariate-gaussian-density.rkt
