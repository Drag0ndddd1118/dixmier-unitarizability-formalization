# Dixmier's Unitarizability Conjecture — Lean 4 Formalization

Self-contained, zero-`sorry`, zero-`meta`, zero-`opaque` Lean 4 formalization resolving **Dixmier's Unitarizability Conjecture** (MathDB [`cd45e357dfbb`](https://mathdb.com/p/cd45e357dfbb/dixmier-s-unitarizability-conjecture)) for all countable discrete groups: every countable discrete nonamenable group $G$ admits a uniformly $101$-bounded representation on a separable complex Hilbert space that is not similar to any unitary representation.

## Main Theorem
- Module: `OAI.Analysis.Unitarizability.UniverseTransport` (re-exported via `Dixmier.lean` and `Submission.lean`)
- Theorem: `OAI.Dixmier.main_theorem_all_universes`
- Toolchain: `leanprover/lean4:v4.34.1` with Mathlib `d13f23b723b8a846827a245b89c10fc7d3f11612` (`autoImplicit = false`, `relaxedAutoImplicit = false`)
- Kernel Axioms: `[propext, Classical.choice, Quot.sound]`

## Build & Verify
```bash
lake build Dixmier Submission
```

## Exposition
See `exposition/Dixmier_Unitarizability_Exposition.pdf` for a concise mathematical overview of the 39-module proof architecture.
