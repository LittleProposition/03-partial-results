# A power improvement on the logarithmic lower bound for the Erdős–Gyárfás function

[Read the article summary](https://littleproposition.github.io/03-partial-results/erdos-gyarfas-function/)

**Manuscript:** *A power improvement on the logarithmic lower bound for the Erdős–Gyárfás function.*

[Read the PDF](https://littleproposition.github.io/03-partial-results/erdos-gyarfas-function/main.pdf) · [LaTeX manuscript](./main.tex)

## Original problem

How many colours are needed to colour the edges of Kₙ so that every copy of K₄ receives at least three colours? Erdős and Gyárfás asked whether this minimum, f(n,4,3), grows faster than log n.

- [Erdős and Gyárfás, A variant of the classical Ramsey problem, p. 460 (1997)](https://doi.org/10.1007/BF01195000)
- [Conlon, Fox and Sudakov, Recent developments in graph Ramsey theory, Problem 3.25 (2015)](https://doi.org/10.1017/CBO9781316106853.003)

## Notation

This is a preliminary research manuscript on the **Erdős–Gyárfás function**
$f(n,p,q)$, the minimum number of colours needed in an edge-colouring
of $K_n$ in which every copy of $K_p$ receives at least $q$ colours.

## Main result

The revised draft proposes that there is an absolute constant $c>0$ such that, for all sufficiently large $n$,

$$
f(n,4,3)>(\log n)^{1+c}.
$$

This would imply $f(n,4,3)=\omega(\log n)$ and strengthen the [previous draft](https://github.com/LittleProposition/03-partial-results/tree/069e3f7e52df6122474eaa6a74ea9437e7de95b8/erdos-gyarfas-function). The new argument gives a very small positive exponent increment. The proof awaits independent verification.

## Relation to previous work

Erdős and Gyárfás posed this question in
[*A variant of the classical Ramsey problem*](https://doi.org/10.1007/BF01195000),
Combinatorica (1997), p. 460.
Mubayi obtained the upper bound $\exp(O(\sqrt{\log n}))$.
Kostochka and Mubayi proved a lower bound of order
$\log n/\log\log\log n$, subsequently improved to $\Omega(\log n)$
by Fox and Sudakov. The question also appears as Problem 3.25 in the
survey of Conlon, Fox and Sudakov.

## What remains open

The draft leaves open whether a lower bound of order (log n)² holds and what the asymptotic order of f(n,4,3) is.

## Outline of the argument

1. **Reduction to rainbow-clique-free colourings.** Pass to a large vertex
   set containing no large rainbow clique, using a reduction inspired by
   Fox and Sudakov.
2. **Partition trees.** Recursively split vertex sets into two large parts
   with a suitable dense, well-distributed colour between them. Mark each
   split by that colour; no colour can recur along a root-to-leaf path.
3. **Common marked colours.** Show that three appropriate randomly chosen
   paths in distinct trees must share many marked colours in expectation.
4. **Four-cycle densities.** A weighted four-cycle estimate bounds the probability of repeated common marks in an ordered sequence of rectangles of depths.
5. **Ordered scales.** A large set of common marks yields increasing chains of scales. Piecewise linear approximation gives a small family of rectangle sequences covering such chains, allowing a union bound.

## Keywords and related searches

Erdős–Gyárfás function; Erdős–Gyárfás problem; generalised Ramsey numbers;
generalized Ramsey numbers; $f(n,4,3)$; $(4,3)$-colourings;
almost monochromatic $K_4$; superlogarithmic lower bounds;
rainbow cliques; partition trees; common marked colours;
four-cycle densities; multiscale counting; Ramsey theory;
probabilistic combinatorics; extremal graph theory.

## AI assistance

This manuscript was prepared with AI assistance under the author's guidance.
