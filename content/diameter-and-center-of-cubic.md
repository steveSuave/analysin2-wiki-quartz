# Diameter and Center of a Third Order Line

**Summary**: For a cubic with $\alpha = 1$, the sum-of-roots $y_1 + y_2 + y_3 = -(\beta x + \epsilon)$ defines a "diameter" — the locus of points $O$ on each chord $LMN$ such that $LO = MO + NO$ — which is a straight line $z = -(\beta x + \epsilon)/3$ (§§240–241, figure 44). This is *not* a bisecting diameter, only a sum-conserving one. Different ordinate angles give different diameters; their intersection depends on the angle, so a cubic in general has no center (§§242–244). The center exists iff the coefficients satisfy a single algebraic condition (§245), which holds for species I–V (when $\alpha = 0$) and VIII–XIII (center at origin). VI–VII have no center; XIV–XVI have all triameters parallel — "center at infinity" (§246).

**Sources**: `raw/chapter10.pdf` (§§240–246); figures 44, 45 in `raw/figures44-46.pdf`.

**Last updated**: 2026-05-02.

---

## Vieta on the general cubic (§239)

The general third-order equation
$$\alpha y^3 + \beta y^2 x + \gamma y x^2 + \delta x^3 + \epsilon y^2 + \zeta yx + \eta x^2 + \theta y + \iota x + \kappa = 0$$
becomes, on dividing by $\alpha$ and reading as a cubic in $y$,
$$y^3 + (\beta x + \epsilon) y^2 + (\gamma x^2 + \zeta x + \theta) y + \delta x^3 + \eta x^2 + \iota x + \kappa = 0,$$
so the three ordinate roots at abscissa $x$ satisfy
$$y_1 + y_2 + y_3 = -(\beta x + \epsilon),\qquad y_1 y_2 + y_1 y_3 + y_2 y_3 = \gamma x^2 + \zeta x + \theta,\qquad y_1 y_2 y_3 = -(\delta x^3 + \eta x^2 + \iota x + \kappa).$$

The sum-of-roots formula drives the diameter / center analysis here; the product-of-roots drives [[chord-product-cubic]].

## The lo + mo = no diameter (§241, figure 44)

Take any axis $AZ$ and ordinates at a fixed angle. A secant cuts the curve in three points $L, M, N$, with two on one side of the axis and one on the other; let $AP = x$ and write the three signed ordinates as $PL, PM, -PN$ so that $PL + PM - PN = -(\beta x + \epsilon)$. Define
$$PO = z = \frac{PL + PM - PN}{3} = -\frac{\beta x + \epsilon}{3}.$$

Then $O$ lies "in the middle" of $L, M, N$ in the precise sense that
$$LO = MO + NO \qquad (\text{equivalently } lo + mo = no \text{ on a parallel chord}).$$

Because $z$ is linear in $x$, the locus of $O$'s is a straight line $OZ$:
$$3z + \beta x + \epsilon = 0.$$

> This property is analogous to the property of a diameter which each second order line possesses. (source: chapter10.pdf, §241)

In second-order theory the diameter condition was $LO = MO$ for the two ordinates on one chord; for a cubic the natural generalization is that $O$ partition the three ordinates so that one signed sum equals the other.

## Multiplicity of diameters (§242, figure 45)

Different choices of ordinate angle give different diameters. Substitute $y = nu$, $x = t - mu$ and expand: the new ordinate sum-of-roots formula gives
$$3v = \frac{-\beta n^2 t + 2\gamma mn t - 3\delta m^2 t - \epsilon n^2 + \zeta mn - \eta m^2}{n^3 - \beta m n^2 + \gamma m^2 n - \delta m^3},$$
where $v = OQ$ and $t = AQ$. This is the diameter equation in the new oblique coordinates $(t, u)$ associated with direction $(m, n)$.

## When two diameters intersect (§243)

Let $O$ be the intersection of the two diameters — the lo+mo=no line for the original axis and the analogous line for direction $(m, n)$. Drop a perpendicular from $O$ to $AZ$, and let $AP = x$, $PO = z$, $AQ = t$, $OQ = v$ (figure 45). The compatibility $z = nv$, $x = t - mv$ gives $v = z/n$, $t = x + mz/n$. Substituting $3z = -\beta x - \epsilon$ and the analogous formula for $3v$ yields a single relation in $x, m, n$ and the original coefficients.

## When all diameters concur — the center condition (§§244–245)

For *every* choice of $(m, n)$ to give the same intersection point, the relation must be independent of $m, n$. Euler isolates the terms in $mn$ and $m^2$ separately and equates each to zero, yielding
$$x = \frac{3\zeta - 2\beta\epsilon}{2\beta^2 - 6\gamma} = \frac{3\eta - \gamma\epsilon}{\beta\gamma - 9\delta} \qquad (\alpha = 1).$$

Setting these two expressions for $x$ equal gives, after clearing denominators,
$$\beta\gamma\zeta - 9\delta\zeta + 6\beta\delta\epsilon - 2\gamma^2\epsilon = (2\beta^2 - 6\gamma)\,\eta,$$
so the condition for a center is
$$\eta = \frac{\beta\gamma\zeta - 9\delta\zeta + 6\beta\delta\epsilon - 2\gamma^2\epsilon}{2\beta^2 - 6\gamma}.$$

Restoring general $\alpha$ (by the rescaling $\beta \mapsto \beta/\alpha$, $\gamma \mapsto \gamma/\alpha$, etc., that produced the $\alpha = 1$ form),
$$\eta = \frac{\beta\gamma\zeta - 9\alpha\delta\zeta + 6\beta\delta\epsilon - 2\gamma^2\epsilon}{2\beta^2 - 6\alpha\gamma},$$
and the center then sits at
$$AP = \frac{3\alpha\zeta - 2\beta\epsilon}{2\beta^2 - 6\alpha\gamma},\qquad PO = \frac{6\gamma\epsilon - 3\beta\zeta}{2\beta^2 - 6\alpha\gamma}.$$

(Note: the §245 OCR prints "$\beta\gamma\zeta - \alpha\delta\zeta + 6\beta\delta\epsilon - \gamma^2\epsilon$" in the numerator, which appears to drop the small numerals "$9$" and "$2$" present in the §244 derivation with $\alpha = 1$. The expression above is the algebraically consistent rescaling of §244.)

> Wherefore, if one chord which intersects the curve in three points is divided in such a way that two of the ordinates on one side are equal to the third on the other side, then the straight line through this division point and the center will so divide all other such chords which are parallel to the first. (source: chapter10.pdf, §245)

## Application to the sixteen species (§246)

Using the [[cubic-species-classification]] enumeration from chapter 9:

| Species | Behavior |
|---|---|
| I, II, III, IV, V | Center exists provided $\alpha = 0$ (the leading-factor rotation already places it at the origin). |
| VI, VII | No center: the coefficient $\alpha$ cannot vanish for these species. |
| VIII, IX, X, XI, XII, XIII | Center always exists and is taken at the origin. |
| XIV, XV, XVI | "Center at infinity" — all triameters of the curve are parallel. |

The species with three rectilinear asymptotes (III, IV, V — Case 2) and those with double-factor structure that admits a center (Case 3 sub-cases) match. Species VI, VII (parabolic asymptote $u^2 = At$ + one rectilinear, Case 3 §229) are precisely the cubics without a center, mirroring the parabola's centerlessness in the conic classification.

## The diameter is sum-preserving, not bisecting

A subtle but important caveat. The §241 line satisfies $LO = MO + NO$, not $LO = MO = NO$ or even $LO + MO = $ midpoint. It is *not* a chord-bisecting diameter in the sense of [[diameter-of-conic]]. A genuine bisecting diameter requires the cubic to be cut by parallel lines in only two points — see [[bisecting-diameter-cubic]] (§§253–257).

## Figures

<!-- figures: auto-embedded -->

![Figures 44–46](figures/figures44-46.png)
*Figures 44–46*

## Related pages

- [[chapter-10-on-the-principal-properties-of-third-order-lines]]
- [[diameter-of-conic]] — second-order analogue. The sum-of-roots construction $PM + PN = -(\epsilon x + \gamma)/\zeta$ goes through identically; only the meaning of "midpoint" differs.
- [[center-of-conic]] — second-order analogue. The conic center exists *unconditionally*; the cubic center only when the §245 algebraic condition is satisfied.
- [[bisecting-diameter-cubic]] — the genuine, chord-bisecting diameter (different concept).
- [[chord-product-cubic]] — the parallel construction from product-of-roots.
- [[cubic-species-classification]] — the per-species classification used in §246.
