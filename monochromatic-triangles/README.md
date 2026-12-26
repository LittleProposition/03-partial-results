# Disjoint triangles of one colour under a minimum degree condition

[PDF](monochromatic-triangles.pdf) · [TeX source](monochromatic-triangles.tex)

**Preliminary manuscript.** The arguments await independent verification.

Let $f(n,\delta)$ be the largest number of vertex-disjoint triangles of a single colour guaranteed in every red–blue edge-colouring of an $n$-vertex graph of minimum degree at least $\delta$. All triangles in the tiling must have the same colour.

## Main result

For $d=n-\delta$, the draft gives the uniform estimate

$$
f(n,\delta)=\max\left\{0,\min\left\{\frac{n-5d}{2},\frac{n-3d}{4},\frac{n-d}{5}\right\}\right\}+O\left((n\log(en))^{2/3}\right).
$$

The intermediate term $(3\delta-2n)/4$ applies from $6n/7$ to $10n/11$. Section 2 gives a counterexample to parts (C.1) and (C.2) of Question 1.6. At $n=34$ and $\delta=30$, the construction permits at most five disjoint triangles of either colour, while both proposed bounds give six.

The asymptotic argument uses a weighted fractional packing inequality and a rounding lemma. Appendix A gives a separate computer-assisted proof of $f(n,\delta)=\lfloor(\delta+1)/5\rfloor$ for $\delta\ge35n/37$. The exact integer values throughout the intermediate ranges remain open in this draft.

## Reproducing the checks

Compile the TeX file twice with `pdflatex`. Appendix B includes the complete Python verifier for the exact high-degree result. Run the four-line snippet there from the manuscript directory with Python 3.9 or later and assertions enabled. The checks use only the standard library. Compiling the manuscript does not execute the script.

## Original problem

[Balogh, Freschi and Treglown, *Ramsey-type problems for tilings in dense graphs*, Question 1.6](https://arxiv.org/pdf/2502.13876#page=4) · [Published article](https://doi.org/10.1016/j.ejc.2025.104228)
