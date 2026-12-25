# Written on the Wall II Conjecture 22 — Lean 4 Formal Disproof (Palomar v0.4 Release Candidate)

- **Author:** Alp Albayrak, Independent researcher, Istanbul, Turkiye (ORCID 0009-0008-9737-4477)
- **Upstream Target:** `WrittenOnTheWallII.GraphConjecture22.conjecture22` in [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/WrittenOnTheWallII/GraphConjecture22.lean) (blob SHA `21dac435e59557b26b4f8e5a4711f7512d057e97`, zero open upstream PRs)
- **Toolchain:** `leanprover/lean4:v4.37.0-rc1` (`mathlib4` rev `6ebcce37335bcb6bca64596e5d57bb3035648030`)
- **Palomar Submission Portal:** <https://submit.palomar-registry.org/>

## Statement Proved

Refutes Written on the Wall II Conjecture 22 in the exact upstream `formal-conjectures` statement:

```lean
open scoped Classical in
theorem conjecture22 :
    ¬ ∀ (α : Type) [Fintype α] [DecidableEq α] (G : SimpleGraph α) [DecidableRel G.Adj],
      G.Connected →
      let B := Finset.univ.filter fun v => v ∈ G.maxEccentricityVertices
      let PB := (B ×ˢ Finset.univ).filter fun p => 0 < G.dist p.1 p.2
      let avgB := (∑ p ∈ PB, (G.dist p.1 p.2 : ℝ)) / PB.card
      ⌈2 * G.averageDistance⌉ ≤ ⌈2 * avgB⌉
```

## Doubly-Extremal Witness (`G12` on `Fin 12`, 29 Edges)

1. **Graph Construction (`G12`)**: Attaches the 4-edge tree tail `{0--1, 1--2, 2--3, 2--4}` to hub `4` of an 8-clique `K_8` on `{4..11}` minus the 3-matching `{{5, 6}, {7, 8}, {9, 10}}` (`4 + 25 = 29` edges). Exhaustive census and CP-SAT certification establish both `n_min = 12` and `m_min(12) = 29` (improving the 42-vertex, 80-edge upstream docstring witness by 3.5x in vertices and 2.75x in edges).
2. **Geodesic Metric & Diameter (`g12_connected`, `g12_dist_eq`, `g12_eccent_eq`, `g12_ediam_eq`)**: Explicit step-down `step12` constructs a walk of length `d12 u v` while `d12_lipschitz` proves `d12 u v <= p.length` for every walk `p`, establishing `G12.dist u v = d12 u v`, `G12.ediam = 4`, and periphery `B12 = {0, 5, 6, 7, 8, 9, 10, 11}` (`|B12| = 8`).
3. **Ceiling Inequality Refutation (`conjecture22`)**: On `PB12` (`|PB12| = 88`), the ordered distance sum is `176`, so `avgB = 176 / 88 = 2` and `ceil(2 * avgB) = 4`. Over all `12 * 11 = 132` ordered distinct pairs, the ordered distance sum is `266`, so `averageDistance(G12) = 266 / 132 = 133 / 66`, `2 * averageDistance(G12) = 133 / 33 > 4`, and `ceil(2 * averageDistance(G12)) = 5 > 4`.

## Mechanical Verification & AI Disclosure

- Unproved `sorry` declarations in `Solution.lean`: `0`; `native_decide` occurrences: `0`; custom axioms: `0`.
- Finite `decide` disclosure: Kernel-reduced `decide` (not `native_decide`) is used on finite `Fin 12` distance, eccentricity, and sum lemmas (`d12_zero`, `d12_step`, `d12_lipschitz`, `d12_le_ecc12`, `ecc12_attained`, `d12_le_four`, `pb12_card`, `pb12_sum`, `tot12_sum`).
- Axioms used by `WrittenOnTheWallII.GraphConjecture22.conjecture22`: `[propext, Quot.sound, Classical.choice]`.
- Verified via `lake build Challenge Solution`, `python3 scripts/check-lean-sources.py`, Dalga-20 8-gate preflight, and sandboxed 3-kernel `lake comparator` (`Lean default`, `nanoda`, `con-ron --verified`).
- AI contribution disclosure: Proof and witness discovered and formalized with Gemini (Google) via AlpLab Cloud Agent Hub under supervision of Alp Albayrak.
