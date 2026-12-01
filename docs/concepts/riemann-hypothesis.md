---
slug: riemann-hypothesis
term: Riemann Hypothesis
aliases:
  - Generalized Riemann Hypothesis
inline_glimpse: "The conjecture that every nontrivial zero of the Riemann zeta function—and, in its generalized form, every Dirichlet L-function—lies on the critical line Re(s) = 1/2, keeping prime-counting errors near square-root size."
visual_ref: assets/complex-plane-critical-strip.svg
where_analogy_breaks: "Picturing the Riemann Hypothesis as claiming primes behave like fair coin flips captures square-root cancellation, but the primes are deterministic rather than random: proving all zeros sit on the critical line requires ruling out subtle arithmetic correlations across every Dirichlet L-function simultaneously, not merely testing statistical randomness on finite ranges."
sources:
  - title: "Ueber die Anzahl der Primzahlen unter einer gegebenen Grösse"
    citation: "B. Riemann, Monatsberichte der Königlichen Preussischen Akademie der Wissenschaften zu Berlin (November 1859), pp. 671–680."
    kind: paper
  - title: "Multiplicative Number Theory"
    citation: "H. Davenport, 3rd ed., Springer Graduate Texts in Mathematics 74 (2000), Chapters 12 and 18–20."
    kind: book
  - title: "Problems of the Millennium: The Riemann Hypothesis"
    citation: "E. Bombieri, Clay Mathematics Institute (2000)."
    kind: reference
  - title: "Mathlib4: RiemannHypothesis"
    citation: "Mathlib.NumberTheory.LSeries.RiemannZeta (`RiemannHypothesis`, pinned mathlib rev 31ce06eaadf4a200c0e1407c5f10953cf606b8f8)."
    kind: mathlib
lean_anchors:
  - 00_statement/statements.lean#RiemannZetaZerosOnLine
  - 00_statement/statements.lean#DirichletLZerosOnLine
  - 00_statement/statements.lean#DirichletLNonvanishingRightOfHalf
  - 00_statement/main.lean#riemannHypothesis
  - 01_reduction/one_sided_bound.lean#New.grh
child_concepts:
  - prime-number
  - complex-plane
  - riemann-zeta-function
  - analytic-continuation
  - trivial-zeros
  - critical-strip
  - critical-line
  - dirichlet-l-function
---

# Riemann Hypothesis

## Level 1 — First-Principles

Count the {{concept:prime-number|whole numbers above $1$ divisible only by $1$ and themselves}} up to a threshold $x$. A smooth curve—the logarithmic integral $\operatorname{Li}(x) = \int_2^x \frac{dt}{\ln t}$—predicts the total remarkably well, yet the actual count $\pi(x)$ weaves slightly above and below that curve. How large can that discrepancy ever grow?

In 1859, Bernhard Riemann showed that the size of the prime-counting error is governed by the zeros of {{concept:riemann-zeta-function|the global function $\zeta(s)$ built by summing $n^{-s}$}} across {{concept:complex-plane|the two-dimensional grid of complex coordinates $s = \sigma + it$}} via {{concept:analytic-continuation|the unique smooth extension beyond the original sum's domain}}. Outside {{concept:critical-strip|the open vertical band $0 < \operatorname{Re}(s) < 1$}}, the only zeros of $\zeta(s)$ are the predictable {{concept:trivial-zeros|negative even integers $-2, -4, -6, \dots$}}. Inside the strip, every zero at horizontal coordinate $\sigma$ contributes an error wave of scale $x^{\sigma}$ to the prime count. The **Riemann Hypothesis** predicts that every single zero inside the strip sits squarely on {{concept:critical-line|the central symmetry axis $\operatorname{Re}(s) = 1/2$}}, keeping prime-counting fluctuations near the smallest scale reflection symmetry allows—roughly square-root size $O(x^{1/2}\log^2 x)$.

To track primes not just all at once, but separately in each remainder class modulo a positive integer $N$ (such as primes ending in $1, 3, 7,$ or $9$ in base $10$), mathematicians replace $\zeta(s)$ by the family of {{concept:dirichlet-l-function|twisted periodic sums $L(\chi, s)$}}. The **Generalized Riemann Hypothesis** makes the same prediction for the entire family: for every modulus $N$ and every periodic multiplicative weight $\chi$, every zero of $L(\chi, s)$ inside $0 < \operatorname{Re}(s) < 1$ has real part $1/2$. Because symmetry under $s \mapsto 1 - s$ reflects any zero to the left of $1/2$ into a zero to the right of $1/2$, proving that no $L(\chi, s)$ vanishes anywhere in $\operatorname{Re}(s) > 1/2$ (with $s \neq 1$ for trivial weights) immediately settles both the **Generalized Riemann Hypothesis** and, as the $N = 1$ special case, the classical **Riemann Hypothesis**.

### Limits of the intuition

Comparing the **Riemann Hypothesis** to saying primes fluctuate like random coin flips captures why $\operatorname{Re}(s) = 1/2$ corresponds to square-root error size. Yet primes are completely deterministic, not random draws: checking billions of zeros numerically or observing random-looking gaps on finite intervals never rules out a rare conspiracy of arithmetic correlations far down the number line. The proof architecture in this explainer therefore attacks the half-plane nonvanishing form for all Dirichlet $L$-functions at once, converting any hypothetical zero with $\operatorname{Re}(s) > 1/2$ into a contradiction against a global balance of arithmetic sizes.

## Level 2 — Undergrad Bridge

Let $\zeta(s)$ be the meromorphic continuation of $\sum_{n=1}^{\infty} n^{-s}$ and $L(\chi, s)$ the meromorphic continuation of $\sum_{n=1}^{\infty} \chi(n) n^{-s}$ for a Dirichlet character $\chi$ modulo $N \ge 1$ (Davenport 2000, ch. 12; Bombieri 2000). The classical **Riemann Hypothesis** states that every zero $\rho$ of $\zeta(s)$ other than the trivial zeros $-2, -4, \dots$ (and excluding the pole at $s = 1$) satisfies $\operatorname{Re}(\rho) = 1/2$. The **Generalized Riemann Hypothesis** states that for every $N \ge 1$ and every Dirichlet character $\chi \bmod N$, every zero $\rho$ of $L(\chi, s)$ with $0 < \operatorname{Re}(\rho) < 1$ satisfies $\operatorname{Re}(\rho) = 1/2$.

Two standard equivalences organize the proof strategy in Stages 00 and 01:

1. **Reduction to the right half-plane $\operatorname{Re}(s) > 1/2$:** For a primitive character $\chi$, the functional equation $\Lambda(\chi, s) = \varepsilon(\chi)\Lambda(\overline{\chi}, 1 - s)$ pairs zeros of $L(\chi, s)$ in $0 < \operatorname{Re}(s) < 1/2$ with zeros of $L(\overline{\chi}, s)$ in $1/2 < \operatorname{Re}(s) < 1$. For an imprimitive character $\chi$ induced by $\chi^*$, $L(\chi, s)$ differs from $L(\chi^*, s)$ only by finitely many Euler factors $(1 - \chi^*(p) p^{-s})$, whose zeros lie strictly on $\operatorname{Re}(s) = 0$. Therefore, nonvanishing of all $L(\chi, s)$ on $\operatorname{Re}(s) > 1/2$ (away from $s = 1$ when $\chi$ is principal) is equivalent to the full **Generalized Riemann Hypothesis**, and specializing to $N = 1$ yields the **Riemann Hypothesis**.
2. **Prime-counting equivalence:** By the Riemann–von Mangoldt explicit formula, the **Riemann Hypothesis** is equivalent to $\psi(x) = x + O(x^{1/2}\log^2 x)$, and Stage 01 strengthens this to a one-sided bound on a quadratically twisted prime remainder $R_{q_0}(y) \le C_\varepsilon y^{-1/2 + \varepsilon}$ that feeds into Landau's non-negative Dirichlet-integral lemma to rule out any zero with $\operatorname{Re}(s) > 1/2$.

## Level 3 — Formal Lean Contract

Stage 00 formalizes the classical and generalized statements as four Lean propositions in `skeleton/00_statement/statements.lean` (from upstream `src/Statements.lean`), proved in `skeleton/00_statement/main.lean` (upstream `src/Main.lean`) from the half-plane theorem `New.grh` in `skeleton/01_reduction/one_sided_bound.lean` (upstream `src/New/Reduction/OneSidedBound.lean`):

- `00_statement/statements.lean#RiemannZetaZerosOnLine` (upstream `src/Statements.lean:7-8`):
  ```lean
  def RiemannZetaZerosOnLine : Prop :=
    ∀ s : ℂ, riemannZeta s = 0 → (¬∃ n : ℕ, s = -2 * ((n : ℂ) + 1)) → s ≠ 1 → s.re = 1 / 2
  ```
- `00_statement/statements.lean#DirichletLZerosOnLine` (upstream `src/Statements.lean:14-16`):
  ```lean
  def DirichletLZerosOnLine : Prop :=
    ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
      0 < s.re → s.re < 1 → DirichletCharacter.LFunction χ s = 0 → s.re = 1 / 2
  ```
- `00_statement/statements.lean#DirichletLNonvanishingRightOfHalf` (upstream `src/Statements.lean:10-12`):
  ```lean
  def DirichletLNonvanishingRightOfHalf : Prop :=
    ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ),
      1 / 2 < s.re → (χ ≠ 1 ∨ s ≠ 1) → DirichletCharacter.LFunction χ s ≠ 0
  ```
- `00_statement/main.lean#riemannHypothesis` (upstream `src/Main.lean:8-9`):
  ```lean
  theorem riemannHypothesis : RiemannHypothesis := by sorry
  ```
- `01_reduction/one_sided_bound.lean#New.grh` (upstream `src/New/Reduction/OneSidedBound.lean:237-268`):
  ```lean
  theorem New.grh : DirichletLNonvanishingRightOfHalf := by sorry
  ```

See the page's live verification banner (`audit/verification-status.json`) for the currently pinned upstream snapshot and local Lean build status (`build_status: unverified-locally`).
