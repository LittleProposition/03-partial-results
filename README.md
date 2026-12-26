# Partial results

I plan to write up these projects once I have stronger results. The drafts below record the progress so far.

These are preliminary manuscripts. Their claims await independent verification.

## [Large connected components using few colours](https://littleproposition.github.io/03-partial-results/many-colours/)

The draft settles the logarithmic exponent in a specified range of Conjecture 4.2 of Alon, Bucić, Christoph and Krivelevich.

For large $r$, $n\ge r^2$ and $\lceil\log\log r\rceil\le s\le\sqrt r/\log r$, every $r$-edge-colouring of $K_n$ contains a connected subgraph with at most $s$ colours and at least $c s^2 n\log r/(r(\log\log r)^2)$ vertices.

The parameter $f(n,r,s)$ is the largest order of a connected subgraph using at most $s$ colours guaranteed in every $r$-edge-colouring of $K_n$. In the range $(1+\varepsilon)\log\log r\le s\le r^{1/2-\varepsilon}$, the draft gives the tight estimate $\Theta_{\varepsilon}(s^2n\log r/r)$. The transition near $s=\log\log r$ and a matching estimate throughout the full range remain unresolved in this draft.

[Article](https://littleproposition.github.io/03-partial-results/many-colours/) · [PDF](https://littleproposition.github.io/03-partial-results/many-colours/many-colours.pdf) · [TeX](./many-colours/many-colours.tex) · [Notes](./many-colours/README.md)

**Problem and background**  
[Alon, Bucić, Christoph and Krivelevich, The power of many colours, Conjecture 4.2 (2024)](https://doi.org/10.1017/fms.2024.120)

**Keywords and related searches**  
The power of many colours; The power of many colors; Alon–Bucić–Christoph–Krivelevich conjecture (Alon Bucic Christoph Krivelevich); Conjecture 4.2 (Forum of Mathematics, Sigma 2024, arXiv:2308.15387); large connected components using few colours; large connected subgraphs using few colors; monochromatic connected components; multicoloured connected components; multicolored connected subgraphs; r-edge-colouring of complete graphs; r-edge-colorings of K_n; at most s colours; union of s colour classes; f(n,r,s); guarantees for largest connected component; s^2 n log r/r; log log r; logarithmic exponent; log-log loss; s near log log r; s up to sqrt(r)/log r; uniform lower bound; near-optimal estimates; block-merging method; stars with common centres; multicolour Ramsey theory; extremal graph theory; combinatorial constructions; probabilistic combinatorics.

## [Thomassen’s conjecture on subgraphs of large girth](https://littleproposition.github.io/03-partial-results/thomassen-counterexample/)

A proposed counterexample to Thomassen’s 1983 conjecture on subgraphs of large average degree and large girth (OPG-46708).

The draft proposes bipartite graphs of arbitrarily large average degree in which every nonempty subgraph of girth at least an absolute $g_0$ has average degree at most $60$. The construction awaits verification.

The original conjecture asks whether for every pair $d,g$ of positive integers every graph of sufficiently large average degree contains a subgraph with average degree at least $d$ and girth at least $g$. The proposed counterexample would refute it by taking $d=61$ and $g=g_0$; this conclusion is conditional on independent verification of the construction.

[Article](https://littleproposition.github.io/03-partial-results/thomassen-counterexample/) · [PDF](https://littleproposition.github.io/03-partial-results/thomassen-counterexample/Thomassen-counterexample.pdf) · [TeX](./thomassen-counterexample/Thomassen-counterexample.tex) · [Notes](./thomassen-counterexample/README.md)

**Problem and background**  
[Thomassen, Girth in graphs (1983)](https://doi.org/10.1016/0095-8956%2883%2990067-9)

**Keywords and related searches**  
Carsten Thomassen's conjecture (Thomassen conjecture); *Girth in graphs* (JCTB 1983); Open Problem Garden OPG-46708, *Subgraph of large average degree and large girth*; graphs of large average degree; arbitrarily large average degree; large minimum degree; high-girth subgraphs; subgraphs of large girth; high-girth subgraphs of high average degree; large average degree and large girth conjecture; bipartite graphs; average degree obstruction; bounded average degree of high-girth subgraphs; candidate counterexample; proposed disproof; d=61; absolute girth g_0; uniform average degree bound 60; short cycles; Kühn–Osthus theorem (Kuhn-Osthus); C4-free subgraphs of large average degree; Erdős–Sauer problem (Erdos-Sauer); Janzer–Sudakov regular subgraphs; SL2(Fp); finite groups; left and right multiplication; double cosets; cyclic subgroups; commuting actions; spectral expansion; expander graphs; Bourgain–Gamburd; free products; probabilistic sampling; structural graph theory; extremal combinatorics. This is a proposed construction awaiting independent verification.

## [The Erdős–Gyárfás function f(n,4,3)](https://littleproposition.github.io/03-partial-results/erdos-gyarfas-function/)

The revised manuscript proposes that for some absolute constant $c>0$ and all sufficiently large $n$,

$$
f(n,4,3)>(\log n)^{1+c}.
$$

Here $f(n,p,q)$ is the minimum number of colours in an edge-colouring of $K_n$ in which every $K_p$ spans at least $q$ colours. The draft would answer the specific question whether $f(n,4,3)=\omega(\log n)$, rather than determine its precise order of magnitude. The question also appears as Problem 3.25 in the Conlon–Fox–Sudakov survey.

[Article](https://littleproposition.github.io/03-partial-results/erdos-gyarfas-function/) · [PDF](https://littleproposition.github.io/03-partial-results/erdos-gyarfas-function/main.pdf) · [TeX](./erdos-gyarfas-function/main.tex) · [Notes](./erdos-gyarfas-function/README.md)

**Problem and background**  
[Erdős and Gyárfás, A variant of the classical Ramsey problem, p. 460 (1997)](https://doi.org/10.1007/BF01195000)

**Keywords and related searches**  
Erdős–Gyárfás function (Erdos-Gyarfas function); Erdős–Gyárfás problem; *A variant of the classical Ramsey problem* (Combinatorica 1997, p. 460); Conlon–Fox–Sudakov, *Recent developments in graph Ramsey theory* (2015), Problem 3.25; generalized Ramsey numbers; generalised Ramsey numbers; generalized Ramsey colourings; generalized Ramsey colorings; f(n,p,q); f(n,4,3); (4,3)-colouring; (4,3)-coloring; minimum number of colours; edge-colouring of complete graphs; every K4 receives at least three colours; every K_4 spans at least three colors; two-coloured K4 forbidden; almost monochromatic K4; superlogarithmic lower bound; omega(log n); (log n)^(1+c); Omega(log n); Mubayi upper bound; Kostochka–Mubayi; Fox–Sudakov; rainbow cliques; rainbow-clique-free colourings; partition trees; common marked colours; four-cycle densities; multiscale counting; extremal graph theory; Ramsey theory; probabilistic combinatorics. The asymptotic order remains open in this draft.

## [Bounds for the Erdős–Hobbs problem on disjoint maximal independent sets](./erdos-hobbs-disjoint-maximal-independent-sets/)

This preliminary draft improves both sides of the Erdős–Hobbs (1977) problem on the minimum-degree threshold forcing two disjoint maximal independent sets. Let $f(n)$ be the largest integer such that every $n$-vertex graph $G$ with $\delta(G)>n-f(n)$ has two vertex-disjoint inclusion-maximal independent sets. Equivalently, $f(n)$ is the minimum of $\Delta(H)+1$ over $n$-vertex graphs $H$ in which all maximal cliques pairwise intersect.

The manuscript gives the bounds $n^{4/7}\le f(n)\le O(n^{46/77})$ and the existence of an asymptotic exponent $f(n)=n^{\alpha+o(1)}$ with $4/7\le\alpha\le46/77$. The upper construction improves the earlier draft bound $O(n^{3/5})$. The exact exponent remains unresolved; the preliminary manuscript awaits independent verification.

[PDF](./erdos-hobbs-disjoint-maximal-independent-sets/paper.pdf) · [TeX](./erdos-hobbs-disjoint-maximal-independent-sets/paper.tex) · [Notes](./erdos-hobbs-disjoint-maximal-independent-sets/README.md)

**Original problem and background**  
[Erdős, Problems and results in combinatorial analysis (1977), Problem II.5](https://www.renyi.hu/~p_erdos/1977-24.pdf#page=9) · [Erdős–Hobbs–Payan, Disjoint cliques and disjoint maximal independent sets of vertices in graphs (1982), pp. 60–61](https://www.renyi.hu/~p_erdos/1982-03.pdf#page=4)

**Keywords and related searches**  
Erdős–Hobbs problem (Erdos-Hobbs problem); Erdős–Hobbs–Payan (Erdos Hobbs Payan); Paul Erdős; Arthur M. Hobbs; C. Payan; Problems and results in combinatorial analysis (1977); Problem II.5; Disjoint cliques and disjoint maximal independent sets of vertices in graphs (Discrete Mathematics 42, 1982, pp. 57–61); two disjoint maximal independent sets; disjoint maximal stable sets; disjoint maximal cliques; pairwise intersecting maximal cliques; clique-complete graphs; inclusion-maximal cliques; maximal versus maximum independent sets; minimum-degree threshold; maximum-degree threshold in the complement; delta(G) > n - f(n); f(n); Delta(H)+1; B(G)=1; idomatic number; independent domination; independent dominating sets; independent domatic number; clique intersection property; n^(4/7); O(n^(46/77)); n^(3/5); n^(1/2); n^(2/3); 4/7; 46/77; 0.597403; f(n)=n^(alpha+o(1)); sharp asymptotic exponent; probability distributions on maximal cliques; triangle of clique intersections; matrix trace inequality; Cauchy–Schwarz; line graph of a complete graph; auxiliary witnesses; prefix matching; row cliques; strong graph product; clique blow-ups; extremal graph theory; graph theory open problems.


## [The optimal leading coefficient for cycle lengths in degree 3-critical graphs](./degree-three-critical-cycle-lengths/)

Narins–Pokrovskiy–Szabó Conjecture 6.2 (also Conjecture A of Di Braccio et al., Combinatorica 2026) asks whether every $n$-vertex degree 3-critical graph has at least $3\log_2n-O(1)$ distinct cycle lengths. A graph is degree 3-critical if $e(G)=2n-2$ and every nonempty proper induced subgraph has minimum degree at most two. The manuscript establishes $|L(G)|\ge3\log_2n-O(\log\log n)$, matching the conjectured leading coefficient. The constant-error refinement remains open.

Preliminary manuscript; internally reviewed, not externally peer reviewed.

[PDF](./degree-three-critical-cycle-lengths/main.pdf) · [TeX](./degree-three-critical-cycle-lengths/main.tex) · [Notes](./degree-three-critical-cycle-lengths/README.md)

**Problem and background**  
[Narins–Pokrovskiy–Szabó, original Conjecture 6.2](https://arxiv.org/abs/1408.5289) · [Di Braccio et al., Leaf-to-leaf paths and cycles in degree-critical graphs, Theorem 1 and Conjecture A (Combinatorica 2026)](https://arxiv.org/abs/2504.11656)

**Keywords and related searches**  
Narins–Pokrovskiy–Szabó (Narins Pokrovskiy Szabo); Conjecture 6.2; Conjecture A; Di Braccio–Katsamaktsis–Ma–Malekshahian–Zhao; Leaf-to-leaf paths and cycles in degree-critical graphs; 3-critical graph; degree 3-critical graph; 2-degenerate proper induced subgraphs; n vertices 2n−2 edges; minimum number of distinct cycle lengths; cycle spectrum; 3 log₂ n; O(log log n); Bollobás–Brightwell; forward orientation; vine; antichain; leaf-to-leaf distances; 3-critical 图圈长谱.


## [Disjoint triangles of one colour under a minimum degree condition](./monochromatic-triangles/)

The draft gives the leading term for the number of vertex-disjoint triangles of one colour guaranteed by the minimum degree of a red–blue graph. A five-part construction contradicts (C.1) and (C.2) of Balogh–Freschi–Treglown Question 1.6. The proposed first-order threshold for $\delta/5-o(n)$ is $10n/11$.

A separate computer-assisted argument gives the exact value $\lfloor(\delta+1)/5\rfloor$ for $\delta\ge35n/37$. Exact rounding in the intermediate ranges remains unresolved in this preliminary manuscript.

[PDF](./monochromatic-triangles/monochromatic-triangles.pdf) · [TeX](./monochromatic-triangles/monochromatic-triangles.tex) · [Notes](./monochromatic-triangles/README.md)

**Problem and background**  
[Balogh, Freschi and Treglown, *Ramsey-type problems for tilings in dense graphs*, Question 1.6](https://arxiv.org/pdf/2502.13876#page=4)

**Keywords and related searches**  
Monochromatic triangle tilings, vertex-disjoint triangles, minimum degree, Ramsey-type tilings in dense graphs, fractional triangle packings, Balogh–Freschi–Treglown Question 1.6.


---

[Manuscripts in preparation](https://github.com/LittleProposition/01-manuscripts-in-preparation) · [Complete results](https://github.com/LittleProposition/02-complete-results) · **Partial results**
