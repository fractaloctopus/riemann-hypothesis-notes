# Three-point tests for the Riemann xi function

**James Ward** · [orcid.org/0009-0005-2476-7489](https://orcid.org/0009-0005-2476-7489) · [github.com/fractaloctopus](https://github.com/fractaloctopus)  
[linkedin.com/in/james-ward-3869252b0](https://www.linkedin.com/in/james-ward-3869252b0/) · [X @1fractaloctopus](https://x.com/1fractaloctopus)

[Moving References 1.1](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Moving-References-1.1/Ward-Moving-References-1.1.pdf) · [Seven papers by problem](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Reading-copies/README.md) · [Edition 03 PDF](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Reading-copies/Published/Mathematical-Notes-03.pdf) · [Reader’s guide 1.2](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Reading-copies/Published/Readers-Guide-1.2.pdf)

[Original xi draft](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Reading-copies/Earlier/Xi-25186700.pdf) · [Xi version 3](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Reading-copies/Earlier/Xi-25216906.pdf) · [Fixed-step review](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Reading-copies/Earlier/Xi-25222960.pdf)

## What changed at 17? · 24 December 2026

[Edition 03](https://doi.org/10.5281/zenodo.25586264) · [Reader’s guide 1.2](https://doi.org/10.5281/zenodo.25586265) · [Moving References 1.1](https://doi.org/10.5281/zenodo.25587172) · [Version 1.0](https://doi.org/10.5281/zenodo.25586277) · [Comparison 017](https://doi.org/10.5281/zenodo.25582426)

At 130, did I keep the prime at 127? With the real primes the reversal can disappear and return. If I keep the earlier history fixed and try one first arrival at a time, the passing lengths form a single interval whenever any pass.

[Moving References 1.1 and the evidence for Study 022](https://github.com/fractaloctopus/millennium-problem-notes/tree/main/Moving-References-1.1)

If I keep the peak fixed and change the reference, I can change the sign of the score. The [new study](https://github.com/fractaloctopus/millennium-problem-notes/tree/main/Edition-03/Companion/Studies/Peaks/044) separates what I already knew from what the later primes added. See [the worked example and checks](https://github.com/fractaloctopus/millennium-problem-notes/tree/main/Edition-03) and [the comparison of the two scores](METHODS.md#two-scores-at-the-same-peak).

I used the Factor ForWard architecture and the WardXI engine to follow this question across fields. The original xi article below concerns a different measurement, the spacing of a fixed grid.

## The xi article

*Integer minima, convexity and the limits of a fixed grid*  
Research note for discussion · 14 December 2026

[Five-page article · Zenodo v3](https://doi.org/10.5281/zenodo.25216906) · [Version history](https://doi.org/10.5281/zenodo.25186698) · [Prime peaks, theta lifts and tensors](METHODS.md)

[Reading the seven Millennium notes · Note 01](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Guide/Guide.md#note-01) · [Zenodo · Guide 1.1 · 10.5281/zenodo.25516724](https://doi.org/10.5281/zenodo.25516724)

The [Millennium collection](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/READING-LIST.md) cites version 3 in Note 01. The fourth record contains a different fixed-step attachment. Use version 3 for the five-page article.

Can comparing a point with its two neighbors locate the minimum of a function? For a convex sequence on the integers, the answer is yes. For a continuous function sampled at equally spaced points, the grid can miss both minima.

## Where the two tests lead · 23 December 2026

[Comparison 017](https://github.com/fractaloctopus/millennium-problem-notes/tree/main/Comparison-017) puts the formal RH statements side by side and asks what they tell us about the selected prime peaks. The [new calculation](METHODS.md#two-scores-at-the-same-peak) separates the bound I still need from the conclusions about zeros.

[Comparison 017 on Zenodo](https://doi.org/10.5281/zenodo.25582426) · [Earlier comparison](https://doi.org/10.5281/zenodo.25552641) · [Prime peaks through 600 million](https://doi.org/10.5281/zenodo.25552379) · [Updated ledger](https://github.com/fractaloctopus/millennium-problem-notes/blob/main/Comparison-017/Ledger.csv)

## A test that misses two minima

Consider $g(x)=(x^2-\tfrac14)^2$. At every integer $k$, the centered second difference is positive.

$$
g(k+1)-2g(k)+g(k-1)=12k^2+1.
$$

Halving the step reverses the sign at the origin. Both $g(-1/2)$ and $g(1/2)$ are zero, while $g(0)=1/16$. The second difference is now $-1/8$.

![Integer samples miss the two minima at minus and plus one half.](grid-example.png)

## The connection to the Riemann hypothesis

Let $F(t,x)=|\xi(\tfrac12+x+it)|^2$. A classical criterion makes the Riemann hypothesis equivalent to convexity in $x$ at every real height $t$. By continuity, this is equivalent to asking whether

$$
F(t,x+h)+F(t,x-h)\ \geq\ 2F(t,x)
$$

holds for **every** real $t$ and $x$ and **every** $h>0$.

The draft explains why one can restrict the tests to rational heights, dyadic steps $h=2^{-n}$ for integers $n\geq 0$, and grid points $x=kh$ for integers $k$. That still requires infinitely many tests. The polynomial example illustrates the limitation of a single grid for general functions.

**Scope.** This note explains a known equivalence. It supplies no independent proof of the Riemann hypothesis. Comments on the passage from discrete samples to continuous convexity are welcome.

For the classical criterion and its history, see [Matiyasevich, Saidak and Zvengrowski (2014), p. 190](https://doi.org/10.4064/aa166-2-4). For the definition and symmetry of the completed function, see [NIST DLMF §25.4](https://dlmf.nist.gov/25.4).

[Download the bibliography in BibTeX format](references.bib)

This review draft was prepared with AI assistance. Independent mathematical review remains open.
