# Large connected components using few colours

*Working draft — December 2026*

This manuscript resolves the logarithmic-exponent question in Conjecture 4.2 of Alon, Bucić, Christoph and Krivelevich in [The power of many colours](https://doi.org/10.1017/fms.2024.120) (Forum of Mathematics, Sigma, 2024) in the range $\lceil\log\log r\rceil\le s\le\sqrt r/\log r$.

Let $f(n,r,s)$ denote the largest order of a connected subgraph using at most $s$ colours guaranteed in every $r$-edge-colouring of $K_n$. Writing $a=\log\log r$, we prove that for sufficiently large $r$, $n\ge r^2$, and $\lceil a\rceil\le s\le\sqrt r/\log r$,

$$
f(n,r,s)\ge c\frac{(1+s-\lceil a\rceil)^2 n}{r}
\max\left(\log\frac{r}{s^2},\frac{\log r}{a^2}\right)
$$

for an absolute constant $c>0$. In particular, the uniform lower bound is of order $s^2n\log r/(r(\log\log r)^2)$, with the power two best possible in a uniform bound. For every fixed $0<\varepsilon<1/2$, we also obtain the tight estimate $f(n,r,s)=\Theta_\varepsilon(s^2n\log r/r)$ throughout $(1+\varepsilon)\log\log r\le s\le r^{1/2-\varepsilon}$.

## Manuscript

- [PDF](many-colours.pdf)
- [LaTeX source](many-colours.tex)

## Keywords

Graph theory; extremal graph theory; edge colourings; multicoloured connected subgraphs; Ramsey theory; probabilistic combinatorics; Alon–Bucić–Christoph–Krivelevich conjecture; Conjecture 4.2.

## AI disclosure

The proof was developed with ChatGPT. This is a preliminary working draft; detailed verification and manuscript preparation are ongoing.
