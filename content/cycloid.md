# Cycloid

**Summary**: §§521–522. The path of a point attached to a rolling circle. Ordinary when the point is on the circumference ($b = a$), *curtate* if inside ($b < a$), *prolate* if outside ($b > a$). Master equation $y = \sqrt{b^2 - t^2} + a\arccos(t/b)$ with axis through the center of generation. Drawn as figure 105.

**Sources**: chapter21.pdf §§521–522, figures103-105.pdf (figure 105).

**Last updated**: 2026-05-12

---

## Definition (§521)

> A curve of this genus called a CYCLOID or *trochoid*, which is defined to be the path of a point on the circumference of a circle which is rolling along a straight line. (source: chapter21.pdf, §521)

The rectangular form Euler gives immediately is

$$y = \sqrt{1 - x^2} + \arccos x \qquad (a = b = 1, \text{ ordinary case}).$$

The curve mixes a half-circle radical $\sqrt{1-x^2}$ with the arc $\arccos x$ — square-root and inverse-cosine. This is what makes it transcendental.

## General construction (§522, figure 105)

Generalize to a tracing point not necessarily on the circumference. Setup:

- Circle of radius $a$ rolls along the line $EA$.
- Tracing point $D$ lies on the *extended diameter* at distance $CD = b$ from the center (so $b = a$ for ordinary, $b > a$ for curtate, $b < a$ for prolate).
- Initial position: circle is tangent to line at $A$, with $C$ above, $B$ on the circumference, $D$ on the extension.

As the circle rolls so its center moves to position $Q$, with $aQ = z$ along the tangent line, the angle $aQ = z$ subtended at the rolling-circle center is $z/a$. The tracing point $d$ has:

$$cd = b, \qquad \angle dcQ = \pi - z/a.$$

Drop perpendiculars $dp \perp AQ$ and $dn \perp RQ$:

$$dn = b\sin(z/a), \qquad cn = -b\cos(z/a).$$

Hence $Qn = dp = a + b\cos(z/a)$. Extending $dn$ to meet $AD$ at $P$ and taking $DP = x, Pd = y$:

$$x = b + cn = b - b\cos(z/a), \qquad y = AQ + dn = z + b\sin(z/a).$$

Using $\cos(z/a) = 1 - x/b$ and $\sin(z/a) = \sqrt{2bx - x^2}/b$:

$$z = a\arccos(1 - x/b) = a\arcsin\frac{\sqrt{2bx - x^2}}{b}.$$

Substituting back gives the explicit form

$$\boxed{\,y = \sqrt{2bx - x^2} + a\arcsin\frac{\sqrt{2bx - x^2}}{b}.\,}$$

## Centered form (§522)

Shift the origin to the center $C$ of the tracing-point-extended diameter. Let $b - x = t$. Then $\sqrt{2bx - x^2} = \sqrt{b^2 - t^2}$ and

$$\boxed{\,y = \sqrt{b^2 - t^2} + a\arccos(t/b).\,}$$

When $b = a$ this is the ordinary cycloid.

## Three species (§522)

| Species | Condition | Tracing point | Equation feature |
|---|---|---|---|
| **Ordinary** | $b = a$ | On circumference | $\sqrt{a^2 - t^2}$ and $a\arccos(t/a)$ |
| **Curtate** | $b > a$ | Outside circumference (on extension beyond) | $\sqrt{b^2 - t^2} > 0$ throughout $|t| \leq b$ |
| **Prolate** | $b < a$ | Inside the circle | Same equation, smaller radical |

In all three, $y$ is an infinite-valued function of $x$ (or $t$) — any vertical line meets the curve in infinitely many points, unless $|t| > b$ (or $x > 2b$), when $\sqrt{b^2 - t^2}$ becomes complex.

## Why it merits attention

> This curve is worthy of note both because of the ease with which it is described, and also because of the many important properties which it possesses. Since most of these properties require analysis of the infinite for their explanation, we will now consider only a few which can be derived immediately from its description. (source: chapter21.pdf, §521)

Euler refers to the (then-recent) results on the cycloid being the **brachistochrone** and **tautochrone**, the rectifiability of its arc, and Pascal's quadrature of its area — all requiring integral calculus.

## Place in the chapter

The cycloid is the **prize specimen** of the circular-arc-curve genus, distinguished from the sine and tangent lines by its mechanical (rolling-circle) origin and its concrete physical importance (gear teeth, optimal-descent problem). The next section §523 generalizes the rolling motion from a straight line to a circle — [[epicycloid-and-hypocycloid]].

## Figures

<!-- figures: auto-embedded -->

![Figures 103–105](figures/figures103-105.png)
*Figures 103–105*

## Related pages

- [[chapter-21-on-transcendental-curves]]
- [[sine-line]] — the same genus, simpler equation.
- [[tangent-and-secant-lines]] — same genus, distinct member.
- [[epicycloid-and-hypocycloid]] — natural generalization (rolling on a circle).
- [[arccos-log-curve]] — combines arccos with log; §525 generalization in a different direction.
- [[transcendental-curves]]
