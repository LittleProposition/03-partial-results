# A Counterexample to Thomassen's Conjecture on Subgraphs of Large Girth

[Read the article summary](https://littleproposition.github.io/03-partial-results/thomassen-counterexample/)

**Working draft** · [Read the PDF](https://littleproposition.github.io/03-partial-results/thomassen-counterexample/Thomassen-counterexample.pdf) · [LaTeX source](Thomassen-counterexample.tex)

## Original problem

Carsten Thomassen asked whether for every pair of positive integers d and g, every graph of sufficiently large average degree contains a subgraph of average degree at least d and girth at least g.

- [Thomassen, Girth in graphs (1983)](https://doi.org/10.1016/0095-8956%2883%2990067-9)
- [Open Problem Garden, Subgraph of large average degree and large girth (OPG-46708)](https://www.unsolvedmath.com/problems/OPG-46708)

## Main result

The manuscript establishes the following candidate theorem: there is an absolute integer $g_0$ such that, for every positive integer $D$, there exists a finite simple bipartite graph $G$ of average degree at least $D$ in which every nonempty subgraph $H$ of girth at least $g_0$ has average degree at most $60$.

## What remains open

Independent verification of the construction and the uniform degree bound is still needed. Taking d = 61 and g = g₀ would then refute the conjecture.

## Proof approach

The construction uses left and right multiplication in the finite group $\mathrm{SL}_2(\mathbb F_p)$, double cosets, and cyclic subgroups. Commuting left-right actions impose short-cycle constraints across degree layers, while spectral expansion controls edges on small vertex sets. The proof also uses probabilistic sampling, free products, and Bourgain–Gamburd expansion methods.

## Related work

- C. Thomassen, *Girth in graphs*, J. Combin. Theory Ser. B 35 (1983), 129–141.
- D. Kühn and D. Osthus, *Every graph of sufficiently large average degree contains a C4-free subgraph of large average degree*, Combinatorica 24 (2004), 155–162.
- O. Janzer and B. Sudakov, *Resolution of the Erdős–Sauer problem on regular subgraphs*, Forum of Mathematics, Pi 11 (2023), e19.
- Open Problem Garden: [Subgraph of large average degree and large girth (OPG-46708)](https://www.unsolvedmath.com/problems/OPG-46708).

## Keywords

Thomassen's conjecture; Carsten Thomassen; girth in graphs; large girth subgraphs; high-girth subgraphs; subgraphs of large average degree and large girth; dense graphs; average degree; minimum degree; maximum degree; counterexample; disproof; refutation; OPG-46708; extremal graph theory; extremal combinatorics; bipartite graphs; Erdős–Sauer problem; regular subgraphs; Kühn–Osthus theorem; Janzer–Sudakov; short cycles; finite groups; SL2(Fp); double cosets; cyclic subgroups; spectral expansion; expander graphs; Bourgain–Gamburd method; free products; probabilistic combinatorics.

## AI assistance

The proof was obtained by GPT-6.3.
