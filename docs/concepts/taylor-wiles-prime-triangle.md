---
slug: taylor-wiles-prime-triangle
term: Taylor–Wiles prime triangle
aliases: ["Taylor-Wiles prime triangle", "prime triangle", "even Tate-twist class", "weak-lift root chain"]
inline_glimpse: "A ladder of auxiliary primes, ordered by Tate-twist exponent, whose reciprocity laws kill each even cyclotomic class in turn, so clearing denominators never needs to bound the even class group."
visual_ref: assets/stage07-ribet-triangle-to-regular-family.svg
where_analogy_breaks: "Thinking of a Taylor–Wiles prime triangle as proving that the even Tate-twist cohomology groups (and Vandiver's conjecture) are small is completely backwards: Stage 07 never bounds the order of the even classes at all—instead, adding auxiliary primes in an upper-triangular order detects and clears even classes through polynomial tie relations whose valuations depend only on cyclotomic separation (halfGap^22 * h), never on the size of the even class group."
sources:
  - title: "Ring-theoretic properties of certain Hecke algebras"
    citation: "R. Taylor & A. Wiles, Ann. of Math. 141 (1995), 553–572."
    kind: paper
  - title: "Extensions cycliques T-ramifiées"
    citation: "G. Gras & A. Munnier, Publ. Math. Fac. Sci. Besançon (1998), 1–17."
    kind: paper
  - title: "Cutting towers of number fields"
    citation: "F. Hajir, C. Maire & R. Ramakrishna, Ann. Inst. Fourier 72 (2022), 2059–2095."
    kind: paper
  - title: "Modular Forms and Fermat's Last Theorem"
    citation: "G. Cornell, J. H. Silverman (eds.), Springer, 1997."
    kind: book
lean_anchors:
  - 07_congruences/denominator_bound.lean#New.Selmer.exists_cyclotomicChar_pow_sub_one_dvd
  - 07_congruences/denominator_bound.lean#New.Selmer.exists_eventually_hasRootChain_mostFrobeniiAt
  - 07_congruences/denominator_bound.lean#New.Selmer.exists_taylorWilesPlaces_hasRootChain
  - 07_congruences/denominator_bound.lean#New.Selmer.IsWeakLift
child_concepts:
  - galois-main-summand
  - prime-number
  - hecke-operator
  - arithmetic-height
  - ribet-clearing-operator
---

# Taylor–Wiles Prime Triangle

## Level 1 — First-Principles

Ribet's method compares two different powers of the same cyclotomic twist of a {{concept:galois-main-summand|Galois main summand}}. The comparison produces classes in twisted coefficient modules over the CM field $E$, and complex conjugation splits them into two very different halves. The **odd** half is bounded unconditionally by the Mazur–Wiles / Greither theory of odd cyclotomic classes. The **even** half lies over the totally real subfield $E^+$ — exactly where Vandiver's conjecture ($\ell \nmid h_{E^+}$) lives, so there is no general bound available for it.

The **Taylor–Wiles prime triangle** is how Stage 07 clears the even half without ever counting it. The idea is a ladder of auxiliary primes:

1. **Order the exponents.** The even classes are indexed by a twist exponent $e$. Fix a finite list of auxiliary {{concept:prime-number|primes}} $Q_j$, one per exponent, ordered so that the exponents increase along the list. Each prime has norm $1$ modulo a high power of $\ell$, so working modulo $\ell$ it behaves like a unit at the level of the twist.
2. **Test in triangular order.** A **Kummer reciprocity law** over $E^+$ reads the class against each auxiliary prime in turn. At step $j$, every class belonging to an earlier exponent has already been killed, so the only freedom left at the $j$-th generator is confined to an explicit tiny subgroup of size $\ell^{h_2 h}$. The $j$-th step therefore kills the $j$-th exponent, and the process marches up the triangle.
3. **Pay only the separation.** The whole ladder costs one explicit {{concept:arithmetic-height|valuation}} separation $h_2^{22} h$, where $h \le v_\ell(D.\mathrm{chosenGroupOrder})$ separates the powers of a cyclotomic generator and $h = 0$ for $\ell > h_2^2$. The cardinality of the even class group never appears.

The construction also has to preserve the objects it must not disturb: at each auxiliary prime, the rescaled {{concept:hecke-operator|Hecke polynomial}} of every {{concept:ribet-clearing-operator|weak lift}} factors with a controlled **root chain**, so the later clearing operator sees the same roots it is supposed to clear around. That is the second half of the theorem — the triangle both kills even classes and keeps the true lifts intact.

### Limits of the intuition

Do not read the triangle as a trick that secretly proves the even classes are small. It never bounds their cardinality at all. What it does is trade an unknown global class-group order for a finite family of well-chosen auxiliary primes, at the explicit price $h_2^{22} h$; for all primes $\ell > h_2^2 = r^{16}$ that price is identically zero, and in general it depends only on $\ell$-adic separation, never on the unknown group.

## Level 2 — Undergrad Bridge

In `src/New/Congruences/FirstOrder/DenominatorBound.lean` (37 declarations, 0 stub truncations), three lemmas construct the Taylor–Wiles prime triangle before passing it to Ribet's element:

1. **Cyclotomic separation (`exists_isUnit_cyclotomicChar_pow_sub_one`, `exists_cyclotomicChar_pow_sub_one_dvd_pow_padicValNat`, `exists_cyclotomicChar_pow_sub_one_dvd`):**
   Finds a topological generator $\gamma = g_1$ of $\operatorname{Gal}(\overline{\mathbb{Q}}/E)$ modulo $\ker(\chi_{\mathrm{cyc}})$ and an integer $h \le v_\ell(D.\mathrm{chosenGroupOrder})$ (with $h = 0$ whenever $\ell > D.\mathrm{halfGap}^2$) such that $(\chi_{\mathrm{cyc}}(g_1)^a - 1) \mid \ell^h$ in $\mathbb{Z}_\ell$ for all $0 < a < D.t$.
2. **Dense Frobenius test points (`exists_eventually_hasRootChain_mostFrobeniiAt`):**
   For any $\nu$ and $g \in \operatorname{Gal}(\overline{\mathbb{Q}}/E)$, picks $\delta \in \ker(\chi_{\mathrm{cyc}})$ so that along `mostFrobeniiAt D.E (δ ^ ℓ ^ ν * g)`, places $y.\mathrm{place}$ avoid `badPlaces D ℓ` and base level, keep $\|\det(1 - \vartheta^{-1}(\varphi) R(\varphi))\| \ge 1$, and force every **weak lift** (`IsWeakLift O x.val`) whose characteristic polynomial modulo $\ell$ factors as $S \cdot \prod_{i < t'}(X - \chi_{\mathrm{cyc}}^{-i}(\varphi))$ (with $\|S(1)\| \ge 1$) to have a rescaled Hecke polynomial with **weak-lift root chain** `HasRootChain` times a divisor of an integral $e$ with $e(1) = 1$.
3. **Assembling the triangle (`exists_taylorWilesPlaces_hasRootChain`):**
   Produces a finite linear order $J$ and monotone map `exponent : J →o {e : Fin O.rankDiff // 0 < e}` such that for every $\nu > 0$, there exist `Q : TaylorWilesPlaces D.E J (ℓ ^ ν)` (so $(Q.\mathrm{place}\ j).q \equiv 1 \pmod{\ell^\nu}$) satisfying:
   - **(a)** `IsPrimeTriangle ν Q.place tame frob g₁⁻¹ O.rankDiff exponent (D.halfGap * h) (D.halfGap ^ 22 * h)`;
   - **(b)** Every $Q.\mathrm{place}\ j$ avoids `badPlaces D ℓ` and is off the base level `B.IsOffLevel ![]`;
   - **(c)** One tuple of integral polynomials `e : J → EllAdicIntegers[X]` with `(e j).eval 1 = 1` witnesses `HasRootChain` uniformly for *every* weak lift $x$ congruent to $x_0$ modulo $\ell$.

## Level 3 — Formal Lean Contract

All four anchors extract completely untruncated in `skeleton/07_congruences/denominator_bound.lean` (37 declarations, 0 stub truncations):

- `07_congruences/denominator_bound.lean#New.Selmer.exists_cyclotomicChar_pow_sub_one_dvd` (upstream `DenominatorBound.lean:124-146`).
- `07_congruences/denominator_bound.lean#New.Selmer.IsWeakLift` (upstream `DenominatorBound.lean:148-153`).
- `07_congruences/denominator_bound.lean#New.Selmer.exists_eventually_hasRootChain_mostFrobeniiAt` (upstream `DenominatorBound.lean:209-281`).
- `07_congruences/denominator_bound.lean#New.Selmer.exists_taylorWilesPlaces_hasRootChain` (upstream `DenominatorBound.lean:283-391`):
  ```lean
  lemma New.Selmer.exists_taylorWilesPlaces_hasRootChain ... :
      ∃ (J : Type) (_ : Fintype J) (_ : LinearOrder J)
        (exponent : J →o {e : Fin O.rankDiff // 0 < (e : ℕ)}),
        ∀ ν > (0 : ℕ), ∃ Q : TaylorWilesPlaces D.E J (ℓ ^ ν),
        IsPrimeTriangle ν Q.place (fun j : J ↦ (Q.frobData j).isPlaceOver.tameGenerator)
          (fun j : J ↦ (Q.frobData j).frob) g₁⁻¹ O.rankDiff exponent (D.halfGap * h)
          (D.halfGap ^ 22 * h) ∧
        (∀ j : J, Q.place j ∉ badPlaces D ℓ) ∧
        (∀ j : J, B.IsOffLevel ![] (Q.place j)) ∧
        ∃ e : J → EllAdicIntegers[X], (∀ j : J, (e j).eval 1 = 1) ∧
          ∀ (j : J) (x : B.Eigensystem ![]),
          (∀ (g : Gal(Ω/D.E)) (k : ℕ), ‖(normalisedRep O x.val.galRep g).val.charpoly.coeff k -
            (normalisedRep O x₀.galRep g).val.charpoly.coeff k‖ < 1) →
          IsWeakLift O x.val →
          HasRootChain (x.val.heckePolyAt (Q.place j)) ((e j).map (algebraMap EllAdicIntegers ℂ))
            (Q.place j).q (ιℓ.symm (normalizingAvatar O (Q.frobData j).frob).val)⁻¹ O.rankDiff
  ```

See the page's live `<VerificationBanner />` (`audit/verification-status.json`) for the pinned upstream commit and local Lean build status (`build_status: unverified-locally`).
