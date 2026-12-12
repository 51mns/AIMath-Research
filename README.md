# AIMath Research

**Reproducible mathematics, with statements, proofs and verification records.**

[日本語](README.ja.md)

## Public results and contributions

| Project | Mathematical result | Evidence |
| --- | --- | --- |
| [Local TP2](https://github.com/51mns/Local-TP2) | The specified adjacent Laurent-coefficient minor is positive along every finite path in the original problem, including the terminal index. | Lean 4 verifies both endpoint formulations. [Release v1.0.0](https://github.com/51mns/Local-TP2/releases/tag/v1.0.0) · [Replay](https://github.com/51mns/Local-TP2#reproducing-the-check) |
| [Mirror Markov](https://github.com/51mns/Mirror-Markov) | A counterexample to the printed §6.1 sign, a corrected fixed-branch identity, strict coefficient positivity in §6.2, and the specified maximum-degree uniqueness in §6.3. | Lean 4 verifies the named statements in the mirror mutation tree. [Release v0.2.0](https://github.com/51mns/Mirror-Markov/releases/tag/v0.2.0) · [Replay](https://github.com/51mns/Mirror-Markov/blob/v0.2.0/README.md#reproduce) |
| [Markov Polynomials](https://github.com/51mns/Markov-Polynomials) | Sequence-independent coefficient entropy, strictly concave and real analytic in the interior at each fixed limiting slope. Also gives eventual three-direction interior log-concavity and a slanted-strip theorem for the residues ±1. | [Release v1.0.0](https://github.com/51mns/Markov-Polynomials/releases/tag/v1.0.0) contains the hand proofs. Later Lean 4 supplements verify the stated scope of [B1](https://github.com/51mns/Markov-Polynomials/blob/5991d77/research/b1-lean/README.md) · [I1](https://github.com/51mns/Markov-Polynomials/blob/ba5b976/research/i1_lean/README.md) · [E1](https://github.com/51mns/Markov-Polynomials/blob/532df4a/formalization/e1/README.md). No external peer review. EVW Conjecture 6.3 remains open. |
| [Boolean Difference Graphs](https://github.com/51mns/Boolean-Difference-Graphs/releases/tag/v1.0.0) | Classifies independent generator systems attaining the maximum component diameter and counts the systems on fixed labelled reduced coordinates. | General proof and independent internal checks. No priority or external peer-review claim. [Release v1.0.0](https://github.com/51mns/Boolean-Difference-Graphs/releases/tag/v1.0.0) |
| [Weak Augmented Zarankiewicz 5 × 4](https://github.com/51mns/Weak-Augmented-Zarankiewicz-5x4) | The full simple weak-admissible class has maximum score 12 on a 5 × 4 grid, without requiring a maximum-size singleton graph. | Exact independent enumerations and a verified witness. The weak limited value 12 is already known; no priority claim. [Fixed note and replay](https://github.com/51mns/Weak-Augmented-Zarankiewicz-5x4/blob/42768cbe839aaa06e4e67d8db876cd8881ea03bb/README.md#reproduce) |
| [Mixed-hierarchy TSP](https://github.com/51mns/TSP-Mixed-Hierarchy) | A 4/3 tour-existence bound for mixed doubled-cycle and simple K₅ critical hierarchies. The Held–Karp comparison requires that the half-copy point be optimal. | Lean 4 proof (65 modules) and an exact 22-vertex example. Not the general 4/3 conjecture. [Research note](https://github.com/51mns/TSP-Mixed-Hierarchy/blob/55c7ad5ee98f1f8d74eb76a153161fb30ce22c9e/MANUSCRIPT.md) · [Replay](https://github.com/51mns/TSP-Mixed-Hierarchy/blob/55c7ad5ee98f1f8d74eb76a153161fb30ce22c9e/REPLAY.md) |
| [Generalized discrete Markov spectra](GYODA.md) | なしみるく supplied an infinite family of counterexamples to the former Conjecture 7.6, which asserted that the map from fraction labels to generalized Markov numbers is injective for arbitrary parameters. The equal-parameter Conjecture 7.8 remains open. | The contribution is credited in Yasuaki Gyoda’s preprint, immediately before Proposition 7.7 and in the acknowledgements. [arXiv:2512.04547v5](https://arxiv.org/html/2512.04547v5) |

## How to read the evidence

A release links to a versioned source snapshot. Its theorem statement fixes the mathematical scope. Its replay instructions specify what can be checked from source. A Lean verification label applies to the named declarations. Repository review, publication priority and human peer review have separate records.

New results enter this index after their mathematical scope, reproduction instructions and publication permissions are checked. [Research project format](PROJECT-FORMAT.md)

## Attribution

AIMath Research indexes AI-assisted mathematics and records individual mathematical contributions with their source attribution. Cite the particular release or preprint for a result. [Portal citation](CITATION.cff) · [Portal license](LICENSE.md)
