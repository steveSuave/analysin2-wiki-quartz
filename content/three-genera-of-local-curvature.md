# Three Genera of Local Curvature

**Summary**: §§332–335. Euler's classification claim: *every* local phenomenon on an algebraic curve falls into one of three genera. (1) **Continuous curvature** with no inflection and no cusp: osculating radius finite. (2) **Inflection point**: osculating radius infinitely large or infinitely small, with odd-exponent leading term. (3) **Cusp** (or *reflex point*): osculating radius infinitely large or infinitely small, with even-exponent leading term, two branches mutually tangent. Two configurations are *not* possible: a finite-angle corner like figure 66, and a "smooth-cusp" like figure 67 where two branches with a common tangent are one concave and one convex. The latter prohibition leads Euler into a discussion of L'Hospital's "cusps of the second species" and the subtle question of what counts as a continuation of an arc.

**Sources**: `raw/chapter14.pdf` (§§332–335). Figures 63, 64, 66, 67 (in `figures61-67.pdf`).

**Last updated**: 2026-05-11.

---

## The classification (§332)

Three local phenomena exhaust the possibilities:

| Genus | Local equation | Osculating radius | Configuration |
|---|---|---|---|
| 1. **Continuous curvature** | $\alpha r^m = s^n$ in general $r \sim s^k$ with $\alpha r$ leading | finite (or harmlessly $0/\infty$ at isolated points where curvature is constant) | smooth arc, no inflection, no cusp |
| 2. **Inflection point** | $\alpha r^m = s^n$, $m$ and $n$ both odd, $n > m$ | infinitely large (if $n > 2m$) or infinitely small (if $n < 2m$) | curve crosses through its tangent (figure 61) |
| 3. **Cusp** (*reflex point*) | $\alpha r^m = s^n$, $m$ even, $n$ odd | infinitely small or infinitely large | two branches concave to each other, meeting tangentially at $M$ (figure 63) |

(Genus 1 includes the special arcs $\alpha r^m = s^n$ where $m$ is odd, $n$ is even, $n > m$ — both branches lie on the same side of the tangent without an inflection: figure 62.)

## What is *not* possible (§333)

Two configurations Euler explicitly rules out:

**Figure 66** — a curve with a finite-angle corner at $C$ where $\angle ACB$ is a definite non-zero angle. There is no algebraic local form that produces this: the lowest-jet classification ([[singular-points-by-jet]], [[curvature-at-multiple-points]]) generates only smooth arcs, inflections, cusps, and crossings — never a kink.

**Figure 67** — two arcs $AC$ and $BC$ meeting at $C$ with a common tangent there, but with $AC$ concave and $BC$ convex toward the same side. Euler argues that algebraic curves cannot generate this either: at a cusp the two branches must preserve the same convexity (be concave toward each other), as Case I of [[curvature-at-multiple-points]] (figure 63) shows.

> If a curve is given completely in accord with an equation, then there may be a configuration like that given in figure 64. There are methods of describing curves according to which cusps $ACB$ arise, and these have been called *cusps of the second species* by L'HOPITAL. — §333

## Cusps of the second species (§§333–335)

A cusp of the second species is a configuration where two branches meet at a common point with a common tangent, on the *same side* of the tangent, but with one concave and the other convex with respect to that side — exactly the figure-67 picture. L'Hospital had named these and Euler had been understood to deny their algebraic existence. He now corrects himself.

> In spite of these arguments which would seem to discredit the existence of a cusp of the second species, there are innumerable algebraic curves endowed with such cusps. Among these is one which is even a line of the fourth order, contained in the equation
> $$y^4 - 2 y^2 x - 4 y x^2 - x^3 = 0,$$
> which results from the formula $y = \sqrt{x} \pm x^{3/4}$. Although the first term is $\sqrt{x}$, the sign is not ambiguous; it is necessarily positive. — §333

The example: $y = \sqrt{x} + x^{3/4}$ and $y = \sqrt{x} - x^{3/4}$ are two branches sharing the common tangent direction $y = \sqrt{x}$ at the origin. Both are real for $x > 0$. Their difference $\pm 2 x^{3/4}$ goes to zero faster than the leading $\sqrt{x}$ term, so they meet tangentially at $M = (0, 0)$. Squaring the formula $y - \sqrt{x} = \pm x^{3/4}$ gives $(y - \sqrt{x})^2 = x^{3/2}$, then squaring again $((y - \sqrt{x})^2)^2 = x^3$, expanding gives the printed equation. The first $\sqrt{x}$ is necessarily positive: assigning a negative sign would make the second term $x^{3/4} = (x \sqrt{x})^{1/2}$ complex, contradicting the algebraic real branch. Hence both branches are on the same (positive) side of the tangent, and one bends concavely and the other convexly relative to it.

## The "continuation" question (§§334–335)

Why does Euler's three-genus classification miss the second-species cusp? Because the classification implicitly assumes that, when two branches meet at $M$ with a common tangent and are described by *different* algebraic equations, each pair of arcs separated by $M$ (one to the left, one to the right) is a continuation of the corresponding arc on the other side. With two branches $Mm$, $M\mu$, $Mn$, $M\nu$ emanating from $M$ as in figure 64:

- If $Mm$ and $Mn$ come from one branch's equation and $M\mu$ and $M\nu$ from another's, there is no doubt that $Mm$ continues to $Mn$ and $M\mu$ to $M\nu$.
- If both pairs come from the *same* algebraic equation, then $Mm$ may equally well be considered the continuation of $\nu M$ rather than $nM$. We can pair them differently — and now $mM$ continues to $\mu M$, with two cusps of the second species $mM\mu$ and $nM\nu$ at the same point.

> This phenomenon can occur not only when two branches without a point of inflection have a common tangent at $M$ and are expressed by the same equation, but the same idea of continuity applies no matter what the genus might be of the two branches which are mutually tangent at $M$, provided that they are both expressed by the same equation. This occurs whenever the equation in $r$ and $s$ reduces to the form $\alpha^2 r^{2m} - 2 \alpha \beta r^m s^n + \beta^2 s^{2n} = 0$. In that case both branches are expressed by the same equation $\alpha r^m = \beta s^n$. — §335

So the second-species cusp is real and algebraic, but it is a feature of how arcs are *paired* into continuous curves, not a feature of the curve as a set of points. Mechanical descriptions (drawing devices, parametrizations) often produce only one pair of arcs, so they may yield a second-species-cusp picture even when the underlying algebraic equation contains both pairs.

## Summary

The three-genus classification is correct as a classification of curve-shapes-as-point-sets. Cusps of the second species are not new shapes — they are the figure-64 (or figure-65) shape of [[curvature-at-multiple-points|two tangentially meeting branches]] read with a different choice of which arc continues which. The L'Hospital nomenclature persists in mechanical and parametric contexts.

## Figures

<!-- figures: auto-embedded -->

![Figures 61–67](figures/figures61-67.png)
*Figures 61–67*

## Related pages

- [[chapter-14-on-the-curvature-of-a-curve]] — chapter summary.
- [[curvature-at-multiple-points]] — Case I (cusps with infinitesimal radius) and Case II (tangentially meeting arcs) of the local zoo.
- [[inflection-by-vanishing-curvature]] — how inflection arises in genus 2.
- [[osculating-circle]] — when the radius is finite (genus 1).
- [[singular-points-by-jet]] — chapter-13 jet classification consistent with this trichotomy.
- [[multiple-points-on-curves]] — chapter-12's discriminant view of the same singularities.
