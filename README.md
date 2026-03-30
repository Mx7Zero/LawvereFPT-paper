# Lawvere's Fixed-Point Theorem: From Category Theory to Quantum Contextuality

**Author:** Matthew Chrestenson
**Date:** March 2026
**Preprint:** [OSF](https://osf.io/bgrf8/)

## Paper

[lawvere_fpt_contextuality.pdf](lawvere_fpt_contextuality.pdf)

## Summary

A Lean 4 / Mathlib formalization connecting Lawvere's fixed-point theorem to quantum contextuality through a verified proof chain, with a three-way taxonomy of Lawvere diagonal arguments.

**985 lines. 8 files. Zero `sorry`. Clean `lake build`.**

## Contributions

1. **Liar cycle bridge** — first formalization of the Liar cycle structure connecting strong contextuality to the Lawvere diagonal argument
2. **Quantum contextuality via Lawvere** — first machine-verified proof that the PR box in the Bell (2,2,2) scenario is contextual as an instance of the Lawvere diagonal
3. **Three-way taxonomy** — formal classification of Lawvere instances as pure cardinality (Cantor), structural diagonal (Bell), or self-referential (Godel), with a boundary observation that no Set-level instance admits a section

## Proof Chain

```
lawvere_fixed_point           (CCC, any category)
  → lawvere_fixed_point_Set   (Type instantiation)
    → diagonal_no_surjection  (Bool, fpf negation)
      → liar_cycle_no_global_section (bridge)
        → prBox_contextual_via_lawvere (physics)
```

Plus taxonomy: `taxonomy_boundary` classifying all Lawvere instances in Set.

## File Structure

| File | Lines | Content |
|------|-------|---------|
| Basic.lean | 80 | Lawvere's FPT in arbitrary CCC |
| Contrapositive.lean | 44 | Contrapositive form |
| MeasurementScenario.lean | 121 | Measurement scenarios, contextuality, Set diagonal |
| Bell.lean | 67 | Bell (2,2,2) scenario |
| LiarCycle.lean | 137 | Liar cycle structure + bridge theorem |
| BellLiarCycle.lean | 221 | PR box model + contextuality via Lawvere |
| Taxonomy.lean | 227 | Three-way classification |
| SetInstantiation.lean | 88 | CCC to Type instantiation + consistency proof |

## Prior Work

The categorical formalization of Lawvere's theorem builds on existing work:
- [mdnestor/LawvereFixedPoint](https://github.com/mdnestor/LawvereFixedPoint) — Lean 4 / Mathlib, CartesianClosed + HasFiniteProducts
- Fritz (2014) — Coq, Set/Type level
- Escardo — Agda, Type level with applications to Cantor and Coquand
- Roberts (2023) — substructural generalizations to magmoidal categories ([paper](https://doi.org/10.32408/compositionality-5-8))
- Agda-Unimath (Rijke, Bakke et al.) — univalent type-theoretic version

The novel contributions of this work are the quantum contextuality application, the Liar cycle bridge, and the taxonomy — not the categorical proof itself.

## Code

The complete Lean 4 source (985 lines, zero sorry) is available from the author upon request.

## License

Paper: CC-BY 4.0
