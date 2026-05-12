# Parabola

**Summary**: With the vertex $A$ as origin and the principal axis as $x$-axis, the parabola has the simple equation $y^2 = 2cx$ where $c$ is the semilatus rectum. The focus $F$ lies on the axis at $AF = c/2$, and for every point $M$ on the curve $FM = AP + AF$ — the focal radius equals abscissa-from-vertex plus vertex-focus distance. The parabola is an [[ellipse]] with infinite major semiaxis, so every ellipse property carries over with $a = \infty$: every diameter is parallel to the axis, the triangle $MFT$ formed by tangent and axis is isosceles, and the subnormal $PW = c/2$ is constant.

**Sources**: chapter6.pdf §§148-152; figure 32 (in figures30-32.pdf)

**Last updated**: 2026-04-26

---

## Set-up: parabola as limit of ellipse (§148)

In [[ellipse|the vertex-origin form of the ellipse]] $y^2 = 2cx - \frac{c(2d - c)}{d^2}x^2$, set the vertex-focus distance $d$ to half the semilatus rectum, $2d = c$. The $x^2$ term vanishes, leaving

$$\boxed{\,y^2 = 2cx.\,}$$

This is the [[classification-of-conics|γ = 0 case]] of $y^2 = \alpha + \beta x + \gamma x^2$ with the origin shifted by $\alpha/\beta$. The vertex is $A = (0, 0)$. The focus is $F$ at $AF = d = c/2$, and $c$ is the **semiparameter** (semilatus rectum), with $2c$ the latus rectum.

For every point $M = (x, y)$ on the parabola the defining identity is

$$PM^2 = 2 \cdot FH \cdot AP, \qquad \text{i.e.}\quad y^2 = 2c x.$$

As $x$ grows, $y$ grows without bound in both signs — two infinite branches. For $x < 0$ the ordinate is imaginary, so beyond $A$ in the opposite direction there is no curve. (This recovers the [[classification-of-conics|two-branches-to-infinity]] count.)

## Parabola as an ellipse with infinite axis (§149)

Since the equation of the ellipse becomes that of the parabola when $2d = c$, the parabola is an ellipse whose semiaxis $a = d^2/(2d - c)$ has gone to infinity. **All ellipse properties continue to apply with the major semiaxis taken as infinite**. This is the master principle of Euler's parabola section: every theorem is read off from its ellipse counterpart.

## The focal property $FM = AP + AF$ (§149)

Since $AF = c/2$, we have $FP = x - c/2$. Then

$$FM^2 = (x - c/2)^2 + y^2 = x^2 - cx + \tfrac14 c^2 + 2cx = x^2 + cx + \tfrac14 c^2,$$

so $FM = x + c/2 = AP + AF$. The focal radius equals the distance from the vertex to the foot of the ordinate, *plus* the vertex–focus distance (source: chapter6.pdf, §149). Equivalently, every point of the parabola is equidistant from the focus $F$ and the vertical line $x = -c/2$ — the directrix, although Euler does not use this name here.

## Tangent at infinity and oblique diameters (§§150-151)

In the [[ellipse]], the tangent at $M$ meets the axis at $T$ with $CT = a^2/x$ and $AT = ax/(a - x)$. For the parabola, $a$ is infinite, so $a - x \to a$ and (source: chapter6.pdf, §150):

$$AT = x = AP.$$

That is, **the tangent meets the axis at a point $T$ such that $AT = AP$**: the subtangent is twice the abscissa, $PT = 2x$. ([Equivalent statement.](https://en.wikipedia.org/wiki/Parabola#Tangent_at_a_point_of_the_parabola))

Likewise the line $MC$ from $M$ to the (infinite) centre is **parallel to the axis** $AC$. So *every diameter of a parabola is parallel to the principal axis* — a striking simplification of the [[diameter-of-conic|diameter notion]] for ellipses, where diameters meet at a finite centre. Each such oblique diameter $Mp$ bisects all chords $mn$ parallel to the tangent $MT$ at $M$ (source: chapter6.pdf, §151), in keeping with the [[diameter-of-conic|general diameter property]].

The diameter form, with $Mp = t$ and $pm = u$, becomes $u^2 = 4FM \cdot t$, i.e. $pm^2 = 4FM \cdot Mp$. **Each oblique diameter has its own latus rectum $4 \cdot FM$** — four times the focal distance to the vertex of that diameter. This is the parabolic generalisation of the diameter-form $y^2 = (h/k)(ax - x^2)$ from [[chord-rectangle-property|§95 of chapter 5]].

## Isosceles tangent triangle (§152)

Combining $FM = AP + AF$ and $AP = AT$ gives $FM = AT + AF = FT$. So **the triangle $MFT$ formed by the focus, the foot of the tangent on the axis, and the point of contact is isosceles** with $FM = FT$ (source: chapter6.pdf, §152). The angle $\angle MFr = 2\angle MTA$, doubling the tangent inclination — a parabolic version of the central angle being twice the inscribed angle.

The perpendicular $FS$ from the focus to the tangent satisfies $FS = \sqrt{AF \cdot FM}$ — **the focal perpendicular to the tangent is the geometric mean of $AF$ and $FM$**.

## Subnormal is constant (§152)

Drop the normal $MW$ at $M$, meeting the axis at $W$. Then from $PT/PM = PM/PW$ with $PT = 2x$ and $PM = y = \sqrt{2cx}$:

$$PW = \frac{PM^2}{PT} = \frac{2cx}{2x} = c.$$

Wait — Euler computes $PW = c$ where his $c$ is *twice* the modern semilatus rectum. Translating to the modern convention used above: **the distance from the foot of the ordinate to the foot of the normal is a constant, equal to half the latus rectum** (the modern semilatus rectum). The result $PW = c$ in Euler's notation is "half the latus rectum, that is, the ordinate $FH$" (source: chapter6.pdf, §152). Furthermore $FW = FT = FM$ and $MW = 2\sqrt{AF \cdot FM}$.

## Notable points

- **The cleanest equation in Book II.** Putting the vertex at the origin reduces the parabola to $y^2 = 2cx$ — one symbol $c$, one variable squared, one variable linear. Every other conic in this chapter requires two parameters $a, b$ (or $\alpha, \gamma$). Euler exploits this by reading off all properties as limits of ellipse properties (§149).
- **No metric centre.** The "centre" of the parabola is at infinity, which is why all diameters are parallel to the axis (§151) — every chord-direction has its own diameter, but those diameters never meet at a finite point. The result is that the parabola has no genuine [[conjugate-diameters|conjugate diameters]] in the ellipse sense; every diameter has the same "conjugate direction" (the tangent direction at its vertex).
- **Constant subnormal as the parabolic signature.** $PW = $ const distinguishes parabolas from all other conics: in an ellipse or hyperbola the subnormal grows linearly with $x$; in a parabola it stays fixed. This is one of the simplest tests for parabolicity from a graph.
- **$FM = AP + AF$ is the focus-directrix property in disguise.** The right-hand side is the distance from $M$ to the line $x = -AF$ (the directrix) — i.e. $FM$ equals the distance to the directrix. Euler does not introduce the directrix explicitly, but the equation he derives is exactly that property.
- **Latus rectum varies along oblique diameters.** While the principal latus rectum is $2c$, the latus rectum on an oblique diameter through $M$ is $4 \cdot FM$ (§151) — *four times* the focal radius to the diameter's vertex. This is sometimes called the "general latus rectum" and accounts for the parabola appearing differently when viewed along an oblique axis.

## Figures

<!-- figures: auto-embedded -->

![Figures 30–32](figures/figures30-32.png)
*Figures 30–32*

## Related pages

- [[chapter-6-on-the-subdivision-of-second-order-lines-into-genera]]
- [[classification-of-conics]]
- [[ellipse]]
- [[hyperbola]]
- [[diameter-of-conic]]
- [[chord-rectangle-property]]
- [[principal-axes-and-foci]]
