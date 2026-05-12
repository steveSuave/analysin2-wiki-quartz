# Bisecting Diameter of a Third Order Line

**Summary**: A cubic admits a *genuine* (chord-bisecting) diameter only when it is cut by some family of parallel lines in only two points each — equivalent to the principal cubic member having a doubled real linear factor in some direction. The midpoints of such two-point chords lie on a hyperbola in general (§253, figure 48); the locus is a straight line iff $\gamma\epsilon^2 - \beta\epsilon\zeta + \beta^2\theta = 0$ (§254). Generalized algebraically (§§255–256) by demanding that, after the substitution $y = nu$, $x = t - mu$, the new $u^3$ coefficient vanish and the resulting $u$-coefficient be divisible by the $u^2$-coefficient. Per-species inventory in §257: I, III, VI, XV, XVI have none; II, VIII, X, XII, XIV have one (chords parallel to axis); IV, VII have one parallel to an asymptote; IX, XI, XIII have two; V has three. Closes with Euler's homage to Newton.

**Sources**: `raw/chapter10.pdf` (§§253–257); figure 48 in `raw/figures47-50.pdf`.

**Last updated**: 2026-05-02.

---

## Why the cubic admits no bisecting diameter in general

The §241 "diameter" of [[diameter-and-center-of-cubic]] satisfies $LO = MO + NO$ for chords cutting the curve in three points, but it does *not* bisect the chord. To get a genuine bisecting diameter — the kind that exists for every conic ([[diameter-of-conic]]) — the cubic must be cut by some family of parallel chords in *two* points rather than three. This happens precisely when the principal cubic member has a doubled real factor along the chord direction, so that one of the would-be three intersections has receded to infinity.

## Two-ordinate setup (§253, figure 48)

When the cubic is intersected by a family of parallel lines in only two points, choose those lines as the ordinate direction. The equation, originally cubic in $y$, has effectively dropped to a quadratic in $y$ once a factor of $\beta x + \epsilon$ is divided out (the doubled-factor coefficient now plays the role of leading coefficient):
$$y^2 + \frac{\gamma x^2 + \zeta x + \theta}{\beta x + \epsilon}\, y + \frac{\delta x^3 + \eta x^2 + \iota x + \kappa}{\beta x + \epsilon} = 0.$$

The two ordinate roots $PM$ and $-PN$ (with the figure-48 sign convention) satisfy
$$PM - PN = -\frac{\gamma x^2 + \zeta x + \theta}{\beta x + \epsilon}.$$

Letting $O$ be the chord midpoint and $PO = z$, Euler obtains the relation
$$z(\beta x + \epsilon) = \gamma x^2 + \zeta x + \theta.$$

## The midpoint locus is a hyperbola (§253)

Rewritten as $\beta xz + \epsilon z - \gamma x^2 - \zeta x - \theta = 0$, the midpoint locus is a conic of order two. The discriminant of its principal member ($-\gamma x^2 + \beta xz$) is $\beta^2 > 0$, so the conic is a hyperbola.

> Every $O$ which bisects a chord parallel to $MN$ lies on a hyperbola, unless $\gamma x^2 + \zeta x + \theta$ is divisible by $\beta x + \epsilon$, in which case the point $O$ lies on a straight line. (source: chapter10.pdf, §253)

## When the locus collapses to a straight line (§254)

Polynomial division: $\gamma x^2 + \zeta x + \theta = (\beta x + \epsilon) Q + R$ with remainder $R = \theta - \epsilon (\zeta\beta - \gamma\epsilon)/\beta^2 = (\beta^2\theta - \beta\epsilon\zeta + \gamma\epsilon^2)/\beta^2$. The locus is straight iff $R = 0$, i.e.,
$$\boxed{\;\gamma\epsilon^2 - \beta\epsilon\zeta + \beta^2\theta = 0.\;}$$

When this holds, the cubic *has a diameter*: the bisecting locus
$$z = Q(x) = \frac{\gamma}{\beta} x + \frac{\beta\zeta - \gamma\epsilon}{\beta^2}.$$

## General algebraic criterion (§§255–256)

Now drop the assumption that the doubled factor lies along the original ordinate direction. Substitute $y = nu$, $x = t - mu$ (with $(m, n)$ giving a new ordinate angle relative to the same axis) and expand the §239 cubic:

$$\alpha n^3 u^3 + \beta n^2 u^2 t + \gamma nu t^2 + \delta t^3 + \epsilon n^2 u^2 + \zeta nut + \eta t^2 + \theta nu + \iota t + \kappa$$
$$- \beta m n^2 u^3 - 2\gamma mnu^2 t - 3\delta m u t^2 - \zeta mn u^2 - 2\eta m u t - \iota m u$$
$$+ \gamma m^2 n u^3 + 3\delta m^2 u^2 t + \eta m^2 u^2 - \delta m^3 u^3 = 0.$$

For the new ordinate $u$ to admit only two values per abscissa $t$ — the prerequisite for bisecting — the leading $u^3$ coefficient must vanish:
$$\alpha n^3 - \beta m n^2 + \gamma m^2 n - \delta m^3 = 0. \qquad (\S 255)$$

This is exactly the condition that $(n, m)$ be a real linear factor direction of the principal cubic member $\alpha y^3 + \beta y^2 x + \gamma y x^2 + \delta x^3$ — confirming the geometric reading.

For the bisecting line to be straight, the coefficient of $u$ must additionally be divisible by the coefficient of $u^2$ as polynomials in $t$:
- Coefficient of $u^2$: $(\beta n^2 - 2\gamma mn + 3\delta m^2) t + (\epsilon n^2 - \zeta mn + \eta m^2)$.
- Coefficient of $u$: $(\gamma n - 3\delta m) t^2 + (\zeta n - 2\eta m) t + (\theta n - \iota m)$.

Divisibility means the $u$-coefficient must vanish at the root $t = -(\epsilon n^2 - \zeta mn + \eta m^2)/(\beta n^2 - 2\gamma mn + 3\delta m^2)$ of the $u^2$-coefficient, giving an explicit equation for $\iota$ (§256) in terms of the other coefficients and $(m, n)$.

## Per-species inventory (§257)

Apply the criterion to each of the 16 species enumerated in [[cubic-species-classification]]:

| Species | Bisecting diameter |
|---:|---|
| I | none |
| II | one — bisects chords parallel to the axis from which abscissas are taken |
| III | none |
| IV | one — bisects chords parallel to one of the asymptotes |
| V | three — one bisecting chords parallel to each asymptote |
| VI | none |
| VII | one — for chords parallel to the asymptote arising from the factor $x - my$ |
| VIII | one — for chords parallel to the axis |
| IX | two — one for chords parallel to the axis, one for chords parallel to the other asymptote |
| X | one (like VIII) |
| XI | two (like IX) |
| XII | one (like VIII) |
| XIII | two (like IX) |
| XIV | one — for chords parallel to the axis |
| XV | none — no chords meet the curve in only two points |
| XVI | none — no chords meet the curve in only two points |

The pattern matches the asymptote structure: species with three rectilinear asymptotes give up to three diameters (V); species with a parabolic asymptote and a rectilinear one give one diameter parallel to the rectilinear (IV, VII); species with parallel asymptotes and a transversal pick up two; the parabolic-only species (XV, XVI) give none because every line meets the curve in three points (or one).

## Closing remark (§257)

> These properties of diameters were well known to Newton, and for that reason it has been a pleasure to commemorate his work in this place. (source: chapter10.pdf, §257)

A graceful sign-off, paralleling the §124 acknowledgment of Newton's conic-tangent properties in [[tangent-properties-conic]].

## Figures

<!-- figures: auto-embedded -->

![Figures 47–50](figures/figures47-50.png)
*Figures 47–50*

## Related pages

- [[chapter-10-on-the-principal-properties-of-third-order-lines]]
- [[diameter-and-center-of-cubic]] — the lo+mo=no construction (different, weaker, unconditional sense of "diameter" for cubics).
- [[diameter-of-conic]] — second-order analogue. Every conic has a diameter for every chord direction; for cubics only special directions and only with extra coefficient conditions.
- [[cubic-species-classification]] — the 16-species enumeration used in §257.
- [[branches-at-infinity]] — the §255 condition $\alpha n^3 - \beta m n^2 + \gamma m^2 n - \delta m^3 = 0$ is the criterion for $(n, m)$ to give an infinite branch.
- [[tangent-properties-conic]] — earlier acknowledgment of Newton's prior work on the conic case.
