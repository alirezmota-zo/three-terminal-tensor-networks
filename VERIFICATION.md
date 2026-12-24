# Verification and scope

The archive contains the byte-identical PDF and LaTeX source, ten Lean source modules, individual strict compiler and native kernel replay receipts, a fresh source-only replay receipt, a portable replay script and SHA-256 manifest.

The recorded fresh replay completed successfully for all ten modules using Lean 4.34.1 (commit 5045d0056413266e57c625dcd7c365b10e377c52) and pinned Mathlib (commit d13f23b723b8a846827a245b89c10fc7d3f11612). The printed axiom dependencies are subsets of the standard propext, Classical.choice and Quot.sound axioms. There are no source sorry/admit/axiom declarations. External dependencies are not bundled; see the archive README for replay instructions and exact theorem-to-lemma correspondence.

The formalized components are finite algebraic, metric, convex and vector identities. The CAT(0) first-variation and tangent-cone arguments, geometric minimax and convex separation proofs, classical Kirszbraun/flow theorems, upstream format-capacity and spectral realization/comparison results, and real algebraic decision argument are written or cited mathematical proofs, not claimed as end-to-end Lean verification. The paper remains an unrefereed preprint.
