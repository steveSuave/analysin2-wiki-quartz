# Osculating Circle

**Summary**: §§308–310, §318. Having found that a curve admits, at each non-singular point $M$, an [[osculating-parabola|osculating parabola]] with latus rectum $(A^2+B^2)^{3/2}/(A^2 E - ABD + B^2 C)$, Euler defines the **curvature** of the curve at $M$ to equal that of the parabola at its vertex, and replaces the parabola with the unique *circle* of the same curvature. Its radius — the **radius of curvature** — is
$$R \;=\; \frac{(A^2 + B^2)\sqrt{A^2 + B^2}}{2\,(A^2 E - ABD + B^2 C)}.$$
This is the most consequential single formula of the chapter. Knowing $R$ at every point gives a complete approximate description of the curve as a chain of circular arcs.

**Sources**: `raw/chapter14.pdf` (§§308–310, §318).

**Last updated**: 2026-05-11.

---

## From parabola to circle (§§308–309)

The osculating parabola $s^2 = (A^2+B^2)^{3/2} r / (A^2 E - ABD + B^2 C)$ has latus rectum

$$\ell \;=\; \frac{(A^2 + B^2)\sqrt{A^2 + B^2}}{A^2 E - ABD + B^2 C}.$$

Since the curvature of a circle is uniform along its length and inversely proportional to its radius, the circle is the most convenient yardstick for curvature. Euler accordingly defines the curvature of any curve at $M$ to be the curvature of the circle that has *the same curvature as the osculating parabola at the parabola's vertex*. He then derives that radius by inverting the algorithm: write down a circle of (unknown) radius $a$, compute its osculating parabola via the [[osculating-parabola|§§305–307 procedure]], and compare. For the circle $y^2 = 2 a x - x^2$,

$$\text{osculating parabola: } s^2 = 2 a r.$$

Comparison gives the conversion rule:

> If a curve has an osculating parabola of equation $s^2 = b r$, then it has an osculating circle of radius $\tfrac12 b$.

## The radius of curvature formula (§310)

Combining the two steps,

$$\boxed{\;R \;=\; \frac{(A^2 + B^2)\sqrt{A^2 + B^2}}{2\,(A^2 E - ABD + B^2 C)}.\;}$$

This is the **osculating radius** (also called *radius of curvedness* or *radius of curvature*). It depends only on the coefficients $A, B, C, D, E$ of the lowest- and next-lowest-degree terms of the local expansion at $M$; the cubic and higher coefficients $F, G, H, \ldots$ do not enter.

### Direct algorithmic statement

Given a curve $f(x, y) = 0$ and a point $M = (p, q)$ on it, substitute $x = p + t$, $y = q + u$, drop the constant (it vanishes), and read off $A, B, C, D, E$ as the five coefficients of $t, u, t^2, tu, u^2$ in the expansion. The osculating radius at $M$ is then $(A^2+B^2)^{3/2} / (2(A^2 E - ABD + B^2 C))$.

## Sign and convexity

The bare formula gives a *signed* radius. Euler addresses the sign separately ([[convexity-from-osculating-circle]]):

- $A^2 E - ABD + B^2 C$ and $B$ same sign $\Rightarrow$ curve concave toward $N$ (the center of the osculating circle lies on $MN$ between $M$ and $N$);
- opposite signs $\Rightarrow$ curve convex with respect to $N$ (the center lies on the extension of $NM$ beyond $M$).

The unsigned radius is always $|R|$.

## Special cases of the formula

When the tangent direction is special, the formula collapses ([[convexity-from-osculating-circle]] §§313, 315):

| Configuration | Tangent | Osculating radius |
|---|---|---|
| $B = 0$ (figure 57) | ordinate $PM$ itself | $R = A/(2E)$ |
| $A = 0$ (figure 58) | parallel to the axis $AP$ | $R = B/(2C)$ |
| general (figure 55) | inclined | $R = (A^2+B^2)^{3/2}/(2(A^2 E - ABD + B^2 C))$ |

## Use of the osculating radius (§318)

> If we know the osculating radius at every point of a curve, the nature of the curve is seen quite clearly. Indeed, if the curve is divided into miniscule arcs, each of these particles of the curve can be given as an arc of a circle whose radius is the osculating radius at that place.

This is Euler's pre-calculus picture of a smooth curve as a chain of circular arcs glued together with continuous tangent and continuous radius — the geometric content that the modern formulation $\kappa = 1/R$ encodes as a function on the curve.

## Continuous curvature and the absence of corners (§319)

Because a very small portion of the curve through $M$ coincides not only with the arc $Mm$ on one side but also with the arc $Mn$ on the other, both arcs lie on the same osculating circle. The arc $Mn$ thus has the same curvature as $Mm$. Hence, whenever the osculating radius is finite, the curvature is *uniform* for at least a very small space, and there will be neither a cusp nor an inflection point at $M$. Cusps and inflections require the osculating radius to be either zero or infinite — see [[inflection-by-vanishing-curvature]] and [[curvature-at-multiple-points]]. The general statement is the §332 trichotomy ([[three-genera-of-local-curvature]]).

## Why the cubic and higher coefficients do not enter

The osculating circle is determined by *three* pieces of local data at $M$: a point, a tangent direction, and a curvature. Linear coefficients $A, B$ pin down point and direction; quadratic coefficients $C, D, E$ pin down the curvature. Once these five are known, no further input from $F, G, H, I, \ldots$ is needed for the osculating circle. Higher coefficients become relevant only when $A^2 E - ABD + B^2 C = 0$ — that is, when the second-order data degenerates — which is the case treated in [[inflection-by-vanishing-curvature]].

## Figures

<!-- figures: auto-embedded -->

![Figures 55–60](figures/figures55-60.png)
*Figures 55–60*

## Related pages

- [[chapter-14-on-the-curvature-of-a-curve]] — chapter summary.
- [[osculating-curves]] — overall program of osculation.
- [[osculating-parabola]] — §§305–307: the second-order osculator from which the circle is derived.
- [[convexity-from-osculating-circle]] — §§311–315: signed analysis and special cases.
- [[osculating-radius-of-ellipse]] — §§316–317: worked example.
- [[inflection-by-vanishing-curvature]] — §§319–322: when $A^2 E - ABD + B^2 C = 0$, the radius is infinite and higher terms take over.
- [[parabola]] — the comparison curve used to anchor the formula.
