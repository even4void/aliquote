---
title: "Depth first search"
date: 2026-12-16T16:56:54+01:00
draft: false
tags: ["racket", "python", "bioinformatics"]
categories: ["2026"]
---

Over at [Rosalind][1] you will find a nice explanation of the [depth-first
search][2] algorithm for undirected graphs. There was a time where I solved some
of Rosalind problems using Python. I recently revisited the following Python
script which computes connected components from a graph in edge list format:[^1]

```python
def cc(g):
    def dfs(g, t, seen):
        for v in g[t]:
            if v not in seen:
                seen.add(v)
                dfs(g, v, seen)

    seen = set()
    cnt = 0
    for v in range(len(g)):
        if v in seen:
            continue
        dfs(g, v, seen)
        cnt += 1
    return cnt
```

You can run the script using this dataset, [cc.txt][4] and the following
standalone `main` function:

```python
if __name__ == '__main__':
    with open('cc.txt') as f:
        line = f.readline()
        n, m = [int(x.strip()) for x in line.strip().split()]
        graph = [[] for _ in range(n)]
        for edge in range(m):
            line = f.readline()
            i, j = [int(x.strip()) for x in line.strip().split()]
            graph[i-1].append(j-1)
            graph[j-1].append(i-1)

    value = cc(graph)
    print(value)
```

I was wondering how much it would take to write the same routine in Racket, and
I ended up with something that looks like this:

```racket
(define (connected-components n edges)
  (define adj (make-vector (add1 n) '()))
  (for ([edge edges])
    (define u (first edge))
    (define v (second edge))
    (vector-set! adj u (cons v (vector-ref adj u)))
    (vector-set! adj v (cons u (vector-ref adj v))))

  (define visited (make-vector (add1 n) #f))

  (define (dfs u)
    (vector-set! visited u #t)
    (for ([v (vector-ref adj u)])
      (unless (vector-ref visited v)
        (dfs v))))

  (define components 0)
  (for ([i (in-range 1 (add1 n))])
    (unless (vector-ref visited i)
      (set! components (add1 components))
      (dfs i)))

  components)
```

Notice how the `dfs` procedure looks similar to the Python recursive function.
Once we get an adjacency matrix, we keep tracking visited nodes and iterate over
all vertices. To load the data into Dr Racket, we can use the following helper
function:

```racket
(define (solve data)
  (define n (read data))
  (define m (read data))
  (define edges
    (for/list ([_ (in-range m)])
      (list (read data) (read data))))
  (connected-components n edges))
```

Next, `(call-with-input-file "cc.txt" solve)` gives the expected answer (84).
There's surely a more elegant way to read the input values, but it works.

{{% music %}}Natalie Merchant • *Butterfly*{{% /music %}}

[^1]: I also like [this algorithm][3].

[1]: https://rosalind.info
[2]: https://rosalind.info/glossary/algo-depth-first-search/
[3]: https://stackoverflow.com/a/13837045
[4]: /pub/cc.txt
