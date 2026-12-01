---
slug: kummer-chart-cup-orthogonality
term: Kummer chart cup orthogonality
aliases: ["Kummer chart", "cup exponent", "cup orthogonality"]
inline_glimpse: "How many Frobenius moves must a mod-p torsion class be shifted before it becomes genuinely liftable to an honest crystalline class, and at what explicit loss?"
visual_ref: assets/stage07-kummer-chart-defect-regimes.svg
where_analogy_breaks: "Thinking of this as a classical exactness theorem (which needs all Hodge–Tate weights below p - 1) misses the point: in this proof the relevant weights reach b = a/x, far above small and medium primes p, so exact vanishing (dualDefect = 0) fails below b and must be replaced by an explicit, regime-by-regime move count."
sources:
  - title: "On the lifting of crystalline cohomology classes"
    citation: "A. Iovita & A. Marmora, Adv. Math. 270 (2015), 255–290."
    kind: paper
  - title: "Loose crystalline lifts and overconvergence of étale (φ, τ)-modules"
    citation: "H. Gao & T. Liu, Compos. Math. 160 (2024), 835–872."
    kind: paper
  - title: "Local models for Galois deformation rings and applications"
    citation: "D. Le, B. V. Le Hung, B. Levin & S. Morra, Invent. Math. 231 (2023), 1277–1488."
    kind: paper
  - title: "CMI Summer School Notes on p-adic Hodge Theory"
    citation: "O. Brinon & B. Conrad, lecture notes, 2009."
    kind: reference
lean_anchors:
  - 07_congruences/cup_orthogonality_bounds.lean#New.Lift.KummerChart.universalSide
  - 07_congruences/cup_orthogonality_bounds.lean#New.Lift.KummerChart.dualDefect_eq_zero_and_dualDefect_le
  - 07_congruences/cup_orthogonality_bounds.lean#New.Lift.KummerChart.hasCupExponent_any_pattern
  - 07_congruences/cup_orthogonality_bounds.lean#New.Lift.KummerChart.hasCupExponent_sparse_thick
  - 07_congruences/cup_orthogonality_bounds.lean#New.Lift.hasCupExponent_of_isTameType
  - 07_congruences/cup_orthogonality_bounds.lean#New.Lift.IsTameType
child_concepts:
  - prime-number
  - arithmetic-height
  - frobenius-cycle
  - galois-main-summand
---

# Kummer Chart Cup Orthogonality

## Level 1 — First-Principles

Ribet's method turns a congruence between modular forms into a *torsion* Galois class modulo $\ell^M$. One question decides whether the method can use it: **can that mod-$\ell^M$ class be lifted to an honest, genuinely crystalline class — and if not, what does the failed lifting cost?**

The failure is local. At each {{concept:prime-number|prime}} $p$ above the coefficient field, the class sits inside a lattice, and it may fail to be orthogonal — under the local cup product — to the crystalline classes of congruent dual lattices. The **Kummer chart** measures exactly this. Picture it as a ledger with one slot per finite-field digit, where a Frobenius step cycles the slots. Walking the class along the chart and testing orthogonality produces the smallest power $p^e$ that clears the obstruction. That exponent is the **cup exponent**: the honest, explicit price of lifting.

The price depends on how far the {{concept:galois-main-summand|Hodge–Tate weights of the main summand}} sit above $p$. When every weight is smaller than $p - 1$, the classical theorem gives price zero. In this proof the relevant weights reach $b = a/x$, far above small and medium primes, so exact vanishing fails; the four regimes in Level 2 record what replaces it and how the worst case stays inside Stage 07's prime-weighted {{concept:arithmetic-height|valuation budget}}.

### Limits of the intuition

The cup exponent is not one uniform formula: it trades prime size against weight geometry. At tiny primes, a general weight pattern would blow up the budget unless three far-weight slots in a row are forbidden along a Frobenius orbit — which is exactly why Stage 01 built its far-weight places {{concept:frobenius-cycle|progression-free}}. Reading the move count as a smooth function of $p$ hides this discrete behavior.

## Level 2 — Undergrad Bridge

`src/New/Congruences/Lifting/CupOrthogonalityBounds.lean` (25 declarations, 0 stub truncations) translates Kisin-module bounds on `PairingSide`s into lattice-level cup-orthogonality theorems:

1. **Sides, letter jumps, and opposite windows (`universalSide`, `mem_letterJumps`, `fitsWindows_letterJumps`, `FitsWindows.neg_add_le_of_opposite`, `sum_card_algHom_le_finrank`, `pow_smul_mem_cupOrthogonal_of_isScaledCupCoboundary`):**
   Using a root `ζ : k.LetterRoot O` ($\zeta^{p^f - 1} = 1$), each embedding $g : O \to \mathbb{C}_p$ maps to at most one letter $i$ via $g(\zeta) = \theta(\omega(i))$. If `U` and `U'` sit in opposite windows $[-\eta, \eta] \cup \mp \varepsilon_i [b_i, b_i + W]$, Tate-dual tensor jumps $-(v + v') - 1$ stay bounded by $\max(2\eta, b_i + W + \eta)$.
2. **Generic primes & few low jumps (`crysCocycles_le_cupOrthogonal_of_no_small_neg_jump`, `dualDefect_le_of_few_low_weights`, `dualDefect_eq_zero_and_dualDefect_le`):**
   For unramified $k$, $p \ge 5$, $\eta \ge 1$, $b_i + W + \eta \le (p - 3)a$, $6(a + \eta + W) < b_i$, and `NoMultipleNear p (6(a + η + W)) (b i)`:
   - **(a)** `dualDefect (InClass ⊤ ⊥ U) L = 0` if $U, U'$ avoid $[-a, 0)$ or $U' \subseteq [-\eta, 0]$;
   - **(b)** `dualDefect ≤ 11 * k.f * (m * (a + 1) + finrank O L * (W + 1)) * length O (O / p)` when $\sum_{u \in [-\eta, \eta]} \mathrm{jump}(L, g, u) \le m$.
3. **Two-size far windows (`hasCupExponent_any_pattern`, `hasCupExponent_sparse_thick`):**
   - Arbitrary `IsBLetter` ($p \ge 7$, $V + 4\eta \le M$, $0 < G \le b < K p^2$, $2G < K p$, $M \le K$): `HasCupExponent (InClass ⊤ ⊥ U) L (10^4 * (K + p.log (2 * (b + M))))`.
   - Sparse `IsBLetter` ($G + V \le \eta$, $J \ge 1$, no $i$ with `IsBLetter` at $i$, $\varphi^s(i)$, $\varphi^{s+t}(i)$ for $s, t \in [1, J]$, plus depth $2e(b + 5\eta) \le p^{J+1}\delta$ and $20(J + 1 + d)\eta + \lfloor\log_p(2(b + 5\eta))\rfloor \le M$): `HasCupExponent (InClass ⊤ ⊥ U) L (10^3 * (δ + (J + 1) * M))`.
4. **Tame inertial descent (`IsTameType`, `lcm_pow_sub_one_le`, `TameChart.inClass_of_pow_sub_one`, `exists_tameChart_e_eq_lcm`, `hasCupExponent_of_isTameType`):**
   For $p > b + 6(W + \eta) + r^2(N + 1)^2 + 2$ and inertia killed by $X^e - 1$ ($e = \mathrm{lcm}_{1 \le i \le r}(p^i - 1) \le p^{r^2}$) and a monic degree-$\le N$ polynomial over $\mathbb{Z}_p$, descent along `TameChart` yields `HasCupExponent (InClass F K U) L (3 * r^2 * (N + 1)^2 + 150 * (η + W + 1))`.

## Level 3 — Formal Lean Contract

All six anchors extract completely untruncated in `skeleton/07_congruences/cup_orthogonality_bounds.lean` (25 declarations, 0 stub truncations):

- `07_congruences/cup_orthogonality_bounds.lean#New.Lift.IsTameType` (upstream `CupOrthogonalityBounds.lean:76-80`).
- `07_congruences/cup_orthogonality_bounds.lean#New.Lift.KummerChart.universalSide` (upstream `CupOrthogonalityBounds.lean:89-106`).
- `07_congruences/cup_orthogonality_bounds.lean#New.Lift.KummerChart.dualDefect_eq_zero_and_dualDefect_le` (upstream `CupOrthogonalityBounds.lean:346-376`).
- `07_congruences/cup_orthogonality_bounds.lean#New.Lift.KummerChart.hasCupExponent_any_pattern` (upstream `CupOrthogonalityBounds.lean:378-397`).
- `07_congruences/cup_orthogonality_bounds.lean#New.Lift.KummerChart.hasCupExponent_sparse_thick` (upstream `CupOrthogonalityBounds.lean:399-429`).
- `07_congruences/cup_orthogonality_bounds.lean#New.Lift.hasCupExponent_of_isTameType` (upstream `CupOrthogonalityBounds.lean:513-589`):
  ```lean
  lemma New.Lift.hasCupExponent_of_isTameType [TopologicalSpace Γ] (ho : IsOpenEmbedding Γ.overGp.toGp)
      (h_surj : Surjective Γ.overGp.toGp) {F : Filter Γ} {K : Γ → O[X] → Prop}
      (hL : InClass F (fun s : Γ ↦ K s⁻¹) U' L)
      (hK : ∀ s : Γ, IsWeilPair (toGp s) 0 → IsTameType p r N (K s)) {η W b : ℕ} {ε : ℤˣ}
      (hU : ∀ g : O →ₐ[ℤ_[p]] ℂ_[p], FitsWindows η (-ε) b W (U g))
      (hU' : ∀ g : O →ₐ[ℤ_[p]] ℂ_[p], FitsWindows η ε b W (U' g))
      (hp : b + 6 * (W + η) + r ^ 2 * (N + 1) ^ 2 + 2 < p) :
      HasCupExponent (InClass F K U) L (3 * (r ^ 2 * (N + 1) ^ 2) + 150 * (η + W + 1))
  ```

See the page's live `<VerificationBanner />` (`audit/verification-status.json`) for the pinned upstream commit and local Lean build status (`build_status: unverified-locally`).
