---
slug: idle-direction-repayment
term: idle direction repayment
aliases: ["idle direction", "single-lift cost", "lift volume height"]
inline_glimpse: "Each theta lift carries k = r + 1 - m idle directions; a twisted single-lift determinant ratio earns one full credit per direction, lifting a naive 2/3 exponent to 1/2."
visual_ref: assets/stage06-comparison-operator-volume.svg
where_analogy_breaks: "Reading each lift as 'paying back k idle directions' is a helpful accounting metaphor, but the repayment does not cancel error terms directly inside a single determinant: it combines two separate height bounds—the compressed comparison determinant ratio (height <= d * (3A + r * denominatorBudget)) and the d-th power of the inverse Hecke product ratio (height <= d * (10 m x_1 + k * (6 * denominatorBudget - directionAmount)))—and then absorbs all positive errors into d * k * log b * denominatorBudget via the scale bound."
sources:
  - title: "Congruences of cusp forms and special values of their zeta functions"
    citation: "H. Hida, Invent. Math. 63 (1981), 225–261."
    kind: paper
  - title: "Yoshida lifts and Selmer groups"
    citation: "S. Böcherer, N. Dummigan & R. Schulze-Pillot, J. Math. Soc. Japan 64 (2012), 1353–1401."
    kind: paper
  - title: "Integrality of a ratio of Petersson norms and level-lowering congruences"
    citation: "K. Prasanna, Ann. of Math. 163 (2006), 901–941."
    kind: paper
  - title: "Introduction to the Spectral Theory of Automorphic Forms"
    citation: "H. Iwaniec, Biblioteca de la Revista Matemática Iberoamericana, 1995."
    kind: book
lean_anchors:
  - 06_one_lift/lift_volume_height.lean#New.Data.heightLe_liftDeterminant_ratio
  - 06_one_lift/lift_volume_height.lean#New.Data.IsComparisonOperator.norm_padic_det_liftCompression_le
  - 06_one_lift/lift_volume_height.lean#New.Data.IsComparisonOperator.norm_map_det_liftCompression_le
  - 06_one_lift/twisted_value_heights.lean#New.Data.exists_heckeValueProd_eq_mul_prod_ratio
  - 06_one_lift/twisted_value_heights.lean#New.Data.heightLe_inv_heckeValueProd_div
child_concepts:
  - arithmetic-height
  - gram-determinant
  - lift-comparison-operator
  - character-theta-lift
  - regular-twist-family
  - carrier-form
  - hecke-l-value-ratio
---

# Idle Direction Repayment

## Level 1 — First-Principles

One theta lift moves from a space of rank $r$ to a larger space of rank $r + t$ ($t = 5r$), and the extra dimensions do not come free. Beyond the active prime-counting direction, each lift differentiates along $k = r + 1 - m$ background **idle directions**. Each idle direction is charged $D.\mathrm{directionAmount}$ — its archimedean size minus its guaranteed prime-power divisibility — in the naive upper bound, and that charge would swallow the prime-divisibility gain unless the lift's {{concept:gram-determinant|Gram determinant}} ratio earns a matching credit.

**Idle direction repayment** is that credit. Across {{concept:regular-twist-family|a regular twist family}} $\theta$, the $j$-th single-lift ratio $Z_j(1)/Z_j(\theta(\iota)^j)$ has {{concept:arithmetic-height|arithmetic height}} at most
$$d \cdot k \cdot \bigl(\log b \cdot \mathrm{denominatorBudget} - D.\mathrm{directionAmount}\bigr).$$
Because $D.\mathrm{directionAmount}$ dwarfs $\log b \cdot \mathrm{denominatorBudget}$, the ceiling is strongly negative: every one of the $k$ idle directions contributes a full credit of $-D.\mathrm{directionAmount}$, and summing over the $m$ lifts yields $-d \cdot m \cdot k \cdot D.\mathrm{directionAmount} = -d \cdot D.\mathrm{mainAmount}$ — exactly the floor of Theorem C.

Where does that credit come from? Using {{concept:lift-comparison-operator|the lift comparison operator}}, Stage 06 splits the ratio into a cost and a gain:
$$\frac{Z_j(1)}{Z_j(\xi_\iota^j)} = \frac{\Delta(\xi_\iota^j)}{\Delta(1)} \cdot \rho_{\xi_\iota^j}^{-d}.$$
The determinant factor is a cost: it is bounded at infinity and at each prime, and its height is at most $d(3A + r\,\mathrm{denominatorBudget})$ with $A = f m b \log^2 b$. The inverse-Hecke factor is the gain. Factoring it over the {{concept:carrier-form|three-exchange pairs}} splits the squared $L$-values into exact counts:
- $k/2$ squared {{concept:hecke-l-value-ratio|main pairs}} — each a {{concept:character-theta-lift|rank-one character theta lift}} — supply **$k$ copies** of the negative main-pair height $6\,\mathrm{denominatorBudget} - D.\mathrm{directionAmount}$;
- $5m$ squared {{term:hecke-l-value-ratio|ramified pairs}} supply **$10m$ copies** of the small-ratio bound $x_1$.

Adding the two factors leaves all four positive error terms ($3A$, $r\,\mathrm{denominatorBudget}$, $10mx_1$, $6k\,\mathrm{denominatorBudget}$) below $k \log b \cdot \mathrm{denominatorBudget}$, which absorbs them at once while leaving $-k\,D.\mathrm{directionAmount}$ untouched. That is the whole accounting: the idle directions are not cancelled by wishful thinking — they are repaid by genuine negative main-pair heights, and the errors stay strictly below the credit.

### Limits of the intuition

Do not conflate the intermediate height $d(3A + r\,\mathrm{denominatorBudget})$ of $\Delta(\xi_\iota^j)/\Delta(1)$ with the final absorbed error $d k \log b \cdot \mathrm{denominatorBudget}$: the extra factor of $\log b$ is not produced by any single determinant bound, but is the slack needed to absorb all four positive terms at once — and in the Stage 05 assembly, $k \log b \cdot \mathrm{denominatorBudget}$ simplifies identically to $f a \log^4 b / m$.

## Level 2 — Undergrad Bridge

In Hida (1981), Prasanna (2006), and Böcherer–Dummigan–Schulze-Pillot (2012), congruence numbers link special $L$-values to norm ratios of modular forms; here, the same logic operates at rank $r \to 6r$ across $m$ lifts to defeat the $2/3$ barrier:

1. **Exact pair counts in `exists_heckeValueProd_eq_mul_prod_ratio` (`TwistedValueHeights.lean:1025-1062`):**
   The three `exchangePair j i` cutoffs are $z_{-1} = m/2$, $z_{+1} = m$, and $z_* = \mathrm{mainPairPoint} = 7(m/2) + k/2$. Since $m$ and $k$ are even:
   - Main pairs $A = (7(m/2),\, 7(m/2) + k/2]$ on `i = none` (all sign $+1$): $\#A = k/2$, so $2\#A = k$. Every $a \in A$ satisfies `IsMainPair j` (`isMainPair_lowerPoint_exchangePair_none`).
   - Remaining ramified pairs $B$: $(0, m/2]$ on `some (-1)` (sign $-1$), $(0, m]$ on `some 1` (sign $+1$), and $(0, 7(m/2)]$ on `none` (sign $+1$). Total cardinality: $\#B = 7(m/2) + m + m/2 = 5m$, so $2\#B = 10m$. Every $b \in B$ satisfies `IsRamified` (`isRamified_lowerPoint_exchangePair`).
   - Conductor power: $\mathrm{Nm}(Q)^e$ with $e = \sum_i z_i^2$ is a rational integer coprime to $\ell$ at every $\iota$, contributing $0$ to the height via `hθ.heightLe_of_eq_zpow_mul`.
   - Resulting bound (`heightLe_inv_heckeValueProd_div`): `HeightLe (10 * D.m * D.x₁ + D.k * (6 * D.denominatorBudget - D.directionAmount))` on `(heckeValueProd j ((θ ι).powTwist j) / heckeValueProd j 1)⁻¹`.
2. **Eigenvalue bounds on `liftCompression` (`LiftVolumeHeight.lean:648-716`):**
   - **Archimedean (`norm_map_det_liftCompression_le`):** For any eigenpair $(\alpha, z)$ of $\mathrm{pr}\,U_1$, false-lift orthogonality gives $\mathrm{normSqAt}(\mathrm{pr}\,U_1 z, \sigma) \le \mathrm{normSqAt}(U_1 z, \sigma) \le \exp(3A)^2\,\mathrm{normSqAt}(z, \sigma)$, forcing $\|\sigma\alpha\| \le \exp(3A)$. Multiplying across $d = \dim(D.\mathrm{goodForms}(W_j))$ eigenvalues gives $\|\sigma(\Delta(1))\| \le \exp(3 d A)$.
   - **$p$-adic (`norm_padic_det_liftCompression_le`):** Given `ClearsProjection` at $\beta$, an operator $\Lambda$ on $\mathrm{range}(\Theta_{j,\vartheta})$ with $|\iota(\det\Lambda)| \ge \exp(-d r \beta)$ maps integral forms orthogonal to false lifts into integral forms. Hence $\Lambda \circ (\mathrm{pr}\,U_\vartheta)$ preserves integrality, so its eigenvalues have $\iota$-norm $\le 1$, giving $\|\iota(\det(\Lambda\cdot \mathrm{pr}\,U_\vartheta))\| \le 1$ and thus $\|\iota(\Delta(\vartheta))\| \le \exp(d r \beta)$.
3. **Final assembly (`heightLe_liftDeterminant_ratio`, `LiftVolumeHeight.lean:726-783`):**
   Taking $\Delta(1)$ as the multiplier in `HeightLe.of_mul_le` yields `HeightLe (d * (3 * A) + d * (D.r * D.denominatorBudget))` on $\Delta(\xi_\iota^j) / \Delta(1)$. Multiplying by `(heightLe_inv_heckeValueProd_div hθ j).pow d` and applying `D.le_of_hasLogBound`:
   $$3A + r\,\mathrm{denominatorBudget} + 10 m x_1 + 6 k\,\mathrm{denominatorBudget} \le k \log b \cdot \mathrm{denominatorBudget}$$
   proves `HeightLe (D.targetDim * (D.k * (D.logB * D.denominatorBudget - D.directionAmount)))` on $Z_j(1)/Z_j(\theta(\iota)^j)$, where `D.targetDim_eq_finrank_goodForms_spaceW j` identifies $d = D.\mathrm{targetDim}$.

## Level 3 — Formal Lean Contract

All five anchors extract completely untruncated across `skeleton/06_one_lift/lift_volume_height.lean` and `skeleton/06_one_lift/twisted_value_heights.lean`:

- `06_one_lift/twisted_value_heights.lean#New.Data.exists_heckeValueProd_eq_mul_prod_ratio` (upstream `TwistedValueHeights.lean:1025-1062`) and `06_one_lift/twisted_value_heights.lean#New.Data.heightLe_inv_heckeValueProd_div` (upstream `TwistedValueHeights.lean:1064-1095`):
  ```lean
  theorem New.Data.heightLe_inv_heckeValueProd_div {θ : PrimePadicIso → D.MFoldTwist}
      (hθ : D.IsRegularFamily θ) (j : D.LiftIndex) :
      HeightLe (10 * D.m * D.x₁ + D.k * (6 * D.denominatorBudget - D.directionAmount))
        fun ι : PrimePadicIso ↦ (heckeValueProd j ((θ ι).powTwist j) / heckeValueProd j 1)⁻¹
  ```
- `06_one_lift/lift_volume_height.lean#New.Data.IsComparisonOperator.norm_padic_det_liftCompression_le` (upstream `LiftVolumeHeight.lean:648-691`) and `06_one_lift/lift_volume_height.lean#New.Data.IsComparisonOperator.norm_map_det_liftCompression_le` (upstream `LiftVolumeHeight.lean:693-716`).
- `06_one_lift/lift_volume_height.lean#New.Data.heightLe_liftDeterminant_ratio` (upstream `LiftVolumeHeight.lean:726-783`):
  ```lean
  lemma New.Data.heightLe_liftDeterminant_ratio {θ : PrimePadicIso → D.MFoldTwist} (hθ : D.IsRegularFamily θ)
      (j : D.LiftIndex) :
      HeightLe (D.targetDim * (D.k * (D.logB * D.denominatorBudget - D.directionAmount)))
        fun ι : PrimePadicIso ↦ D.liftDeterminant 1 j / D.liftDeterminant (θ ι) j
  ```

See the page's live `<VerificationBanner />` (`audit/verification-status.json`) for the pinned upstream commit and local Lean build status (`build_status: unverified-locally`).
