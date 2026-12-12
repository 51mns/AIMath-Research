# AIMath Research

[日本語](README.ja.md) · [Preprints](#preprints) · [Proposed proof](#proposed-proof) · [Research notes](#research-notes) · [References](#references)

Mathematical statements, proofs and reproducible computations in combinatorial optimization, enumerative combinatorics and the theory of Markov polynomials. The three preprints and the proposed proof below have not undergone external peer review.

## Preprints

### Metric TSP with mixed critical hierarchies

[Paper](https://github.com/51mns/TSP-Mixed-Hierarchy/blob/v1.0.0/paper/tsp.pdf) · [Theorems and code](https://github.com/51mns/TSP-Mixed-Hierarchy) · [Reproduction](https://github.com/51mns/TSP-Mixed-Hierarchy/blob/v1.0.0/REPLAY.md) · [Scope of the Lean proofs](https://github.com/51mns/TSP-Mixed-Hierarchy/blob/v1.0.0/REVIEW.md#formal-boundary)

Let $x$ be a supplied half-integral feasible point of the subtour LP. Suppose every quotient in its rooted critical-cut hierarchy is a doubled cycle or a simple $K_5$, in any order and at any depth. For rational metric costs $c$, a deterministic polynomial-time algorithm constructs a tour $T$ with

$$
c(T) \leq \frac{4}{3} c^\top x.
$$

Comparison with the Held–Karp optimum requires an optimal input point. The bound is sharp as an LP gap. There is a family with a unique half-integral optimum, exactly three $K_5$ quotients at every root and $\mathrm{OPT}/\mathrm{HK} \to 4/3$.

Lean covers the distribution and the eight-mask optimization, and parts of the lower-bound argument. The width-six algorithm has a written proof. The Python implementations have separate computational tests.

### Stability and uniqueness for mirror Markov polynomials

[Paper](https://github.com/51mns/Mirror-Markov/blob/f8721687f178457e0575113abaaae482cda6579e/paper/mirror.pdf) · [Check the counterexample](https://github.com/51mns/Mirror-Markov/tree/main/paper) · [Lean theorems](https://github.com/51mns/Mirror-Markov) · [Formal proof release](https://github.com/51mns/Mirror-Markov/releases/tag/v0.2.0)

Two consecutive triples on a red branch give incompatible values for the common factor in Conjecture 6.1 of [Bittmann et al., v1](https://arxiv.org/abs/2602.14802v1). With the mutation sign, both values at $q=2$ are 16. The paper proves a corrected branch identity, studies stability and coefficient positivity, and recovers a vertex from its maximum-degree polynomial. The uniqueness result concerns the polynomial before specialization at $q=1$.

### Entropy and interior log-concavity of Markov polynomial coefficients

[Paper](https://github.com/51mns/Markov-Polynomials/blob/d3e6dda6cd7ab8f50c7c7d973f2a3aa476b0c0e0/paper/markov.pdf) · [Theorem statements](https://github.com/51mns/Markov-Polynomials/blob/main/docs/THEOREMS.md) · [Reproduction](https://github.com/51mns/Markov-Polynomials/blob/main/docs/REPRODUCE.md) · [Written proofs](https://github.com/51mns/Markov-Polynomials/releases/tag/v1.0.0)

For reduced slopes $a_n/b_n \to \alpha$ with $b_n \to \infty$ and scaled coefficient coordinates tending to an interior point, the normalized logarithm of the coefficient has a sequence-independent limit. At fixed slope this entropy is real analytic with negative definite Hessian. The paper also proves strict log-concavity in three lattice directions under explicit distance and length conditions. The full Evans–Veselov–Winn Conjecture 6.3 remains open.

Lean supplements cover [E1, entropy](https://github.com/51mns/Markov-Polynomials/tree/main/formalization/e1), [I1, interior log-concavity](https://github.com/51mns/Markov-Polynomials/tree/main/research/i1_lean) and [B1, slanted strips for residues ±1](https://github.com/51mns/Markov-Polynomials/tree/main/research/b1-lean).

## Proposed proof

### Real zeros of conditional permutation polynomials

[English proof](https://github.com/51mns/Gessel-Zhuang-7-1/blob/v0.1.0/proof.pdf) · [Statement and code](https://github.com/51mns/Gessel-Zhuang-7-1) · [Reproduction](https://github.com/51mns/Gessel-Zhuang-7-1/blob/v0.1.0/REPLAY.md) · [Fixed version](https://github.com/51mns/Gessel-Zhuang-7-1/releases/tag/v0.1.0)

The manuscript proposes a computer-assisted proof of [Gessel and Zhuang’s Conjecture 7.1 (a)–(g)](https://arxiv.org/pdf/2306.15785v3#page=40) for every positive length and every attainable condition. It studies the real zeros of polynomials counting peaks or left peaks of inverse permutations. The finite checks passed. The analytic argument awaits independent review and has no Lean formalization.

## Research notes

- **[Local TP2](https://github.com/51mns/Local-TP2)**. Strict positivity of the specified adjacent Laurent-coefficient minors along every finite path, including the terminal index. [Lean release](https://github.com/51mns/Local-TP2/releases/tag/v1.0.0) · [Replay](https://github.com/51mns/Local-TP2#reproducing-the-check)
- **[Boolean difference graphs](https://github.com/51mns/Boolean-Difference-Graphs)**. Classification of independent systems of $r$ generators attaining component diameter $2^r-1$. The count on $r$ fixed labelled coordinates, modulo ordering and individual signs, is $2^{r-1}r!$. [Proof](https://github.com/51mns/Boolean-Difference-Graphs/blob/v1.0.0/NOTE.md)
- **[Weak augmented Zarankiewicz problem on a 5 × 4 grid](https://github.com/51mns/Weak-Augmented-Zarankiewicz-5x4)**. Two exact enumerations and a witness establish score 12 as the maximum in the full simple weak-admissible class. The value 12 for the weak limited class was already known. [Reproduction](https://github.com/51mns/Weak-Augmented-Zarankiewicz-5x4#reproduce)

## References

[Generalized discrete Markov spectra](GYODA.md) records the infinite family of counterexamples to the former Conjecture 7.6 in [Gyoda, v5, Proposition 7.7](https://arxiv.org/html/2512.04547v5). The equal-parameter Conjecture 7.8 remains open.

For each result, cite the specific paper or versioned release. [Index citation](CITATION.cff) · [License](LICENSE.md)
