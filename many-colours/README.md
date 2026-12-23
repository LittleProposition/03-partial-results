# Large connected components using few colours

[Read the article summary](https://littleproposition.github.io/03-partial-results/many-colours/) · [Direct PDF](https://littleproposition.github.io/03-partial-results/many-colours/many-colours.pdf)

*Working draft — December 2026*

## Original problem

In every r-edge-colouring of the complete graph Kₙ, how many vertices can one guarantee in a connected subgraph using at most s colours? Write f(n,r,s) for this guarantee. Conjecture 4.2 in The power of many colours asks for the exponent of log r in the bound for f(n,r,s).

- [Alon, Bucić, Christoph and Krivelevich, The power of many colours, Conjecture 4.2 (2024)](https://doi.org/10.1017/fms.2024.120)
- [Preprint of The power of many colours (arXiv:2308.15387)](https://arxiv.org/abs/2308.15387)

## Main result

This manuscript resolves the logarithmic-exponent question in Conjecture 4.2 of Alon, Bucić, Christoph and Krivelevich in [The power of many colours](https://doi.org/10.1017/fms.2024.120) (Forum of Mathematics, Sigma, 2024) in the range $\lceil\log\log r\rceil\le s\le\sqrt r/\log r$.

Let $f(n,r,s)$ denote the largest order of a connected subgraph using at most $s$ colours guaranteed in every $r$-edge-colouring of $K_n$. Writing $a=\log\log r$, we prove that for sufficiently large $r$, $n\ge r^2$, and $\lceil a\rceil\le s\le\sqrt r/\log r$,

$$
f(n,r,s)\ge c\frac{(1+s-\lceil a\rceil)^2 n}{r}
\max\left(\log\frac{r}{s^2},\frac{\log r}{a^2}\right)
$$

for an absolute constant $c>0$. In particular, the uniform lower bound is of order $s^2n\log r/(r(\log\log r)^2)$, with the power two best possible in a uniform bound. For every fixed $0<\varepsilon<1/2$, we also obtain the tight estimate $f(n,r,s)=\Theta_\varepsilon(s^2n\log r/r)$ throughout $(1+\varepsilon)\log\log r\le s\le r^{1/2-\varepsilon}$.

## What remains open

The remaining goal for this project is a matching estimate throughout the range, including the transition near s = log log r. The uniform bound alone does not give a matching estimate for each s.

## Proof method

The argument merges blocks of different sizes and constructs stars with a common set of centres, controlling the number of colours used by the resulting connected subgraph.

## Manuscript

- [PDF](many-colours.pdf)
- [LaTeX source](many-colours.tex)

## Keywords

Graph theory; extremal graph theory; edge colourings; multicoloured connected subgraphs; Ramsey theory; probabilistic combinatorics; Alon–Bucić–Christoph–Krivelevich conjecture; Conjecture 4.2.

## AI disclosure

The proof was developed with ChatGPT. This is a preliminary working draft; detailed verification and manuscript preparation are ongoing.
