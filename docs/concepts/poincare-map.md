---
slug: poincare-map
term: Poincaré map
aliases:
  - Poincare map
inline_glimpse: "A linear map that averages a local test function over rational symmetries to turn a form on a definite space into a target form on an indefinite space, encoding Bessel periods."
visual_ref: assets/stage03-seesaw-double-chain.svg
where_analogy_breaks: "Picturing the Poincaré map as copying vectors from a smaller source space into a larger target space hides that the average can collapse onto a low-dimensional subspace or vanish identically: Stage 03 proves it commutes with the double theta chain, while Stage 04 separately proves its translates nearly preserve energy and span."
sources:
  - title: "Analytic Number Theory"
    citation: "H. Iwaniec and E. Kowalski, AMS Colloquium Publications Vol. 53 (2004), Chapter 14."
    kind: book
  - title: "Über die Entwicklungskoeffizienten der automorphen Formen"
    citation: "H. Petersson, Acta Math. 58 (1932), 169–215."
    kind: paper
  - title: "Relative trace formulae toward Bessel and Fourier–Jacobi periods on unitary groups"
    citation: "Y. Liu, Manuscripta Math. 145 (2014), 1–69."
    kind: paper
lean_anchors:
  - 03_upper_bound/seesaw_identity.lean#New.Data.seesaw_identity
  - 04_spanning/spanning_theorem.lean#New.Data.scaledPoincare
  - 04_spanning/spanning_theorem.lean#New.Data.goodPoincare
  - 04_spanning/spanning_theorem.lean#New.Data.hasAmplitudeBlocks_scaledPoincare
child_concepts:
  - seesaw-duality
  - theta-correspondence
  - bessel-orbital-integral
  - hilbert-schmidt-norm
  - central-idempotent
  - trace-comparison
---

# Poincaré Map

## Level 1 — First-Principles

Suppose you have a compact, easy-to-control "source" space of automorphic forms on a definite Hermitian space $X_0$, and you want to manufacture automorphic forms on a harder, non-compact "target" space $Y_0$ whose inner products automatically read off a chosen period integral. How do you bridge the two spaces? Start with a localized wave packet built from a source form $\varphi$ on $X_0$ and sum its translates over all rational symmetries of $Y_0$ modulo a stabilizing subgroup. Because the sum averages over every rational symmetry, the resulting function is automatically invariant under the full discrete symmetry group of $Y_0$. That linear averaging bridge from source forms on $X_0$ to automorphic forms on $Y_0$ is the **Poincaré map** $\mathcal{P}$.

Think of the **Poincaré map** as a calibrated transfer cable connecting two halves of the proof:

1. **Upper bounds flow across it in Stage 03:** By {{concept:seesaw-duality|the crossing-diagram adjunction between theta lifts and restrictions}}, feeding $\mathcal{P}\varphi$ into the lower chain of $m$ lifts built from the {{concept:theta-correspondence|integral-kernel transform pairing automorphic forms between two dual symmetry groups}} gives the exact same output (up to a nonzero twist-independent scalar $c$) as lifting $\varphi$ directly along the definite upper chain and restricting at the top. That identity lets Stage 03 carry every size and divisibility upper bound from the definite upper ladder straight onto the image of $\mathcal{P}$.
2. **Spanning is proved on its translates in Stage 04:** An averaging map over an infinite group could in principle cancel out to zero or land inside a tiny corner of the target space. Stage 04 therefore rescales $\mathcal{P}$ into $P$, filters its image onto well-behaved cuspidal forms using a {{concept:central-idempotent|orthogonal projection built from finite-field polynomial labels}}, and unfolds the overlap $P^* \rho(s) P$ between two shifted copies into {{concept:bessel-orbital-integral|archimedean correlation integrals summed over rational group elements}}. Bounding those unfolded overlaps in {{concept:hilbert-schmidt-norm|root-sum-of-squares operator size}}—calibrated against the target dimension obtained from {{concept:trace-comparison|matching spherical traces across inner forms}}—proves that $e_0 P$ nearly preserves every subspace's energy and that a small batch of finite-group translates of $\mathcal{P}$ spans almost the entire target space.

### Limits of the intuition

Picturing the **Poincaré map** as a rigid embedding that copies source vectors faithfully into the target space hides the central risk of any Poincaré series: summing over an infinite discrete group can suffer massive cancellation, collapsing the image onto a low-dimensional subspace or even zero. That is why the proof splits its job cleanly across two stages: Stage 03's seesaw identity establishes $c \neq 0$ without proving that $\mathcal{P}\varphi$ itself is nonzero, while Stage 04 supplies the separate analytic near-isometry and second-moment proof that translates of $\mathcal{P}$ genuinely spread across the target space.

## Level 2 — Undergrad Bridge

Classically, a Poincaré series averages a local function $\Phi$ over a quotient $\Gamma_0 \backslash \Gamma$ so that its Petersson inner product against any automorphic form $f$ unfolds to the period of $f$ over $\Gamma_0$ (Petersson 1932; Iwaniec & Kowalski 2004, ch. 14). In the unitary Bessel setting (Liu 2014), the **Poincaré map** sends a source form $\varphi \in D.\mathrm{SourceForm}$ on the definite space $X_0$ to a principal-level automorphic form on the indefinite space $Y_0$ representing the Bessel period at a chosen archimedean point and linear functional.

Three concrete versions of the **Poincaré map** appear across Stages 03 and 04:

1. **Parametrized Poincaré map in Stage 03 (`D.poincareAt g t`):** Given an archimedean point $g \in G_\infty(Y_0)$ and a linear form $t$ on the values of forms on $X_0$, `D.poincareAt g t φ` builds the Poincaré series on $Y_0$ used in `New.Data.seesaw_identity`: there exists $c \in \mathbb{C}^\times$ (independent of twist $\vartheta$ and ramified source form $\varphi$) and an admissible chain datum $\Psi$ such that
   $$\operatorname{lowerChain}\ \vartheta\ (D.\mathrm{poincareAt}\ g\ t\ \varphi) = c \cdot \operatorname{compositeLift}\ \vartheta\ \Psi\ \varphi.$$
2. **Scaled Poincaré map in Stage 04 (`D.scaledPoincare`):** Fixing the canonical coordinates `D.sourceFormCoords` on `D.SourceForm` and multiplying the unscaled Poincaré map `D.poincare` by `D.poincareScale` $= (\operatorname{vol}(J) \cdot \nu)^{-1/2}$ (where $J$ is the principal level and $\nu$ is the unipotent covolume) produces `D.scaledPoincare`. By `hasAmplitudeBlocks_scaledPoincare`, its Petersson inner products unfold verbatim into class-indexed Bessel orbital integrals:
   $$\langle \rho(s) P e_{(c', j)},\, P e_{(c, i)} \rangle = \nu^{-1} \sum_{\gamma \in S.\mathrm{termsOver}\ c\ s\ c'} A_\gamma^{\mathrm{full}}(i, j),$$
   yielding $\|P^* P - 1\|_{\mathrm{HS}}^2 \le b^{-12} D_X$ and the whole-group second moment $\sum_{s \in \bar{G}} \|P^* \rho(s) P\|_{\mathrm{HS}}^2 \le (1 + 9 b^{-4}) \mathcal{D}_{\mathrm{main}}$.
3. **Translated good Poincaré maps (`D.goodPoincare s`):** For each $s \in \bar{G} = D.\mathrm{chosenGL}$, `D.goodPoincare s` applies `#Ḡ · e₀ s P` (unscaled Poincaré map followed by finite-group translation $s$ and target projection $e_0$). Because `D.scaledPoincare` and `D.goodPoincare` differ only by nonzero scalars after coordinate identification (`comap_scaledPoincare_eq_comap_goodPoincare`), `New.Data.isSpread_goodPoincare` proves that for any target subspace $F$ of dimension share $\alpha$, some translate $s \in \bar{G}$ has $\dim (\mathrm{goodPoincare}\ s)^{-1}(F) \le \frac{1 + \alpha + 3\varepsilon_0}{2} D_X$ with $\varepsilon_0 = (8 b^2)^{-1}$.

## Level 3 — Formal Lean Contract

The **Poincaré map** links `skeleton/03_upper_bound/seesaw_identity.lean` (upstream `src/New/UpperBound/Seesaw/SeesawIdentity.lean`) to `skeleton/04_spanning/spanning_theorem.lean` (upstream `src/New/Spanning/SecondMoment/SpanningTheorem.lean`):

- `03_upper_bound/seesaw_identity.lean#New.Data.seesaw_identity` (upstream `src/New/UpperBound/Seesaw/SeesawIdentity.lean:617-665`):
  ```lean
  theorem New.Data.seesaw_identity {P : Parameters} {D : Data P}
      (t : (WeylIndex (D.X 0) D.columnCount → ℂ) →ₗ[ℂ] ℂ) (g : GInf D.E (D.signsY 0)) :
      ∃ c : ℂˣ, ∀ ϑ : D.Twist, ∃ Ψ : D.Translations →₀ ℂ, IsChainDatum ϑ Ψ ∧
        ∀ φ : D.ramifiedSourceForms,
          lowerChain ϑ (D.poincareAt g t φ) = (c : ℂ) • compositeLift ϑ Ψ φ
  ```
- `04_spanning/spanning_theorem.lean#New.Data.scaledPoincare` (upstream `src/New/Spanning/SecondMoment/SpanningTheorem.lean:146-151`):
  ```lean
  noncomputable def New.Data.scaledPoincare :
      EuclideanSpace ℂ (D.filling.Classes × D.filling.BesselCoord) →ₗ[ℂ]
        D.principalForms (D.spaceY 0)
  ```
- `04_spanning/spanning_theorem.lean#New.Data.goodPoincare` (upstream `src/New/Spanning/SecondMoment/SpanningTheorem.lean:112-116`):
  ```lean
  noncomputable def New.Data.goodPoincare (s : D.chosenGL) : D.SourceForm →ₗ[ℂ] D.targetForms
  ```
- `04_spanning/spanning_theorem.lean#New.Data.hasAmplitudeBlocks_scaledPoincare` (upstream `src/New/Spanning/SecondMoment/SpanningTheorem.lean:153-173`):
  ```lean
  theorem New.Data.hasAmplitudeBlocks_scaledPoincare :
      D.filling.HasAmplitudeBlocks D.levelRepresentation D.scaledPoincare
  ```

See the page's live verification banner (`audit/verification-status.json`) for the currently pinned upstream snapshot and local Lean build status (`build_status: unverified-locally`).
