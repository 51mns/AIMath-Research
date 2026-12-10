# Shared project format

Each independent research repository uses the following entry points.

1. **README.md** and **README.ja.md** introduce the mathematical question, one main result with precise scope, and the current release state.
2. **Mathematical statement** links to the exact theorem and identifies hypotheses, scope boundaries and imported results.
3. **Proof and verification** link to the proof text and any named Lean declarations. Use separate evidence descriptions for a prose proof, checked algebra, a degree-certified exact computation and finite diagnostics.
4. **Reproduction** gives pinned dependencies, an entry command, expected output and the source manifest.
5. **Review and open questions** record mathematical checks, unresolved cases, and the stage of external review or priority assessment.
6. **Citation and rights** point to the project's citation metadata, applicable licenses and AI-assistance statement.

Suggested evidence labels are **Lean verified**, **Hand proof**, **Exact certificate**, and **Finite check**. A result can have several labels with their individual scopes. Use **Not peer reviewed** when appropriate. A public version has a fixed release tag and a changelog for subsequent corrections.
