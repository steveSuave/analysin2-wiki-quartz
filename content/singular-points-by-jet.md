# Singular Points by Jet

**Summary**: When [[tangent-by-translation|the linear truncation]] of the translated equation has both coefficients $A = B = 0$, the point $M$ is singular: no single tangent direction. The next non-vanishing homogeneous form classifies the singularity. Quadratic form $Ct^2 + Dtu + Eu^2 = 0$: $D^2 < 4CE$ → conjugate point (vanishing oval); $D^2 > 4CE$ → node (two distinct tangent directions, figure 56); $D^2 = 4CE$ → tangent contact (cusp/tacnode). Cubic form classifies triple points, quartic form quadruple points, and so on. This is the *jet-theoretic* counterpart to [[multiple-points-on-curves|chapter 12's discriminant-collision]] approach to the same taxonomy.

**Sources**: `raw/chapter13.pdf` (§§293–298). Figure 56 (in `figures55-60.pdf`).

**Last updated**: 2026-05-07.

---

## Set-up: when the linear part vanishes (§293)

Recall (from [[tangent-by-translation]]) that translating the origin to $M = (p, q)$ via $x = p + t$, $y = q + u$ gives an equation

$$0 = At + Bu + Ct^2 + Dtu + Eu^2 + Ft^3 + Gt^2 u + Htu^2 + Iu^3 + \cdots,$$

with the constants gone because $M$ is on the curve. When $A = B = 0$ — i.e., both first-degree coefficients vanish — the linear truncation gives no tangent direction. Higher-degree terms cannot then be neglected: they are now the leading terms. Drop everything of degree $\geq 3$ to obtain

$$Ct^2 + Dtu + Eu^2 = 0.$$

This homogeneous quadratic in $(t, u)$ is the **second jet** of the curve at $M$.

## The trichotomy on $D^2 - 4CE$ (§§294–296)

Solving for $u/t$ in $Ct^2 + Dtu + Eu^2 = 0$ gives

$$\frac{u}{t} = \frac{-D \pm \sqrt{D^2 - 4CE}}{2E}.$$

Three cases on the discriminant:

| Discriminant | Roots | Local picture |
|---:|---|---|
| $D^2 < 4CE$ | complex | **conjugate point** — $M$ is on the curve but isolated; vanishing oval |
| $D^2 > 4CE$ | two distinct real | **node** — two real branches cross at $M$, each with its own tangent direction (figure 56) |
| $D^2 = 4CE$ | one repeated real | **tangent contact** (cusp/tacnode) — two branches share a tangent direction |

### Conjugate point (§294)

If $D^2 < 4CE$, the equation $Ct^2 + Dtu + Eu^2 = 0$ has no real solutions for $u/t$ except the trivial one $t = u = 0$. So $M$ is on the curve but no real arc passes through it — it is isolated, an oval shrunk to nothing. There is no tangent because a tangent requires *two* adjacent real points on the curve, while here there is only one. (This is the same conjugate point arising in [[multiple-points-on-curves|chapter 12]] as a vanishing oval.)

### Node (§295)

If $D^2 > 4CE$, the quadratic factors over the reals as
$$(\alpha t + \beta u)(\alpha' t + \beta' u) = 0,$$
giving two distinct linear equations $\alpha t + \beta u = 0$ and $\alpha' t + \beta' u = 0$, each of which is the tangent direction of one of two real branches passing through $M$ (figure 56). The two branches cross at $M$, making $M$ a **double point** in the sense of [[multiple-points-on-curves]].

Since the equation $Ct^2 + Dtu + Eu^2 = 0$ always indicates a double point — whether the roots are real (node) or complex (conjugate point) — Euler treats both as "double points," distinguished by the sign of the discriminant.

### Tangent contact (§296)

If $D^2 = 4CE$, the two factors coincide:
$$(\alpha t + \beta u)^2 = 0,$$
so the two branches share the same tangent direction at $M$. They are mutually tangent. $M$ is still a double point: a straight line through it in the common tangent direction is considered to cut the curve in two coincident points there.

In modern terms this case decomposes further once higher-degree terms are taken into account: a *cusp* (e.g. $y^2 = x^3$ has lowest jet $y^2$) versus a *tacnode* (where two distinct arcs are tangent, e.g. $(y - x^2)(y + x^2) = 0$). Euler's classification at the second-jet level does not distinguish these; both fall under "two branches mutually tangent."

## Summary: three species of double point

> Whenever the equation we obtained in section 286 has both $A$ and $B$ equal to zero, we conclude that the curve has a double point, of which there are three species: an oval shrinks to a point (conjugate point); two branches intersect in a node; or two branches are mutually tangent. — §296

## Higher-order jets (§§297–298)

If in addition $C = D = E = 0$, the next non-vanishing form is the cubic

$$Ft^3 + Gt^2 u + Htu^2 + Iu^3 = 0.$$

This gives three (possibly complex, possibly equal) roots for $u/t$:
- **Three distinct real roots** → three branches cross at $M$, each with its own tangent direction. $M$ is a **triple point**.
- **One real root, two complex roots** → one branch through $M$ together with a vanishing oval glued at $M$.
- **Three real roots, two equal** → two of the three branches are mutually tangent at $M$.
- **Three equal real roots** → all three branches share a tangent direction.

In every case $M$ is a **triple point**: a straight line through $M$ in any tangent direction cuts the curve in three coincident points there.

If $F, G, H, I$ all vanish too, the next non-vanishing form is the quartic

$$Pt^4 + Qt^3 u + Rt^2 u^2 + St u^3 + Tu^4 = 0,$$

classifying **quadruple points** by the multiplicity pattern of its roots: four distinct real → four crossing branches; two real + one complex pair → two branches with a vanishing oval; two complex pairs → two coincident vanishing ovals; et cetera. In general, if all forms up to degree $k - 1$ vanish, the lowest non-vanishing form has degree $k$ and $M$ is a **$k$-fold point**.

## Connection to the discriminant-collision picture

[[multiple-points-on-curves]] derives the same taxonomy (conjugate point, node, cusp, triple/multiple) by a different route: as collisions of the real roots of the discriminant $P^2 - QR$ in the chapter-12 setup. The two views are dual:

- Chapter 12: read singularities off the discriminant *as a function of $x$*.
- Chapter 13: read singularities off the *lowest jet at the point*.

Both produce the same list because they characterize the same local objects.

## Why the recipe works

The argument generalizes [[tangent-by-translation|the §288 argument for the tangent]]: when the curve is expanded around $M$ in $(t, u)$, the *local behavior* near $M$ is dominated by the lowest-degree terms. If linear terms are present they fix a unique tangent line. If they are absent the next homogeneous form takes over and fixes a *bundle* of tangent directions — one for each linear factor over $\mathbb{C}$. The number of distinct *real* factors is the number of real branches through $M$; coincident factors signify tangency among branches; complex factors signify isolated (conjugate) ovals.

## Figures

<!-- figures: auto-embedded -->

![Figures 55–60](figures/figures55-60.png)
*Figures 55–60*

## Related pages

- [[chapter-13-on-the-dispositions-of-curves]] — chapter summary.
- [[tangent-by-translation]] — the linear case (when the lowest jet has degree 1).
- [[multiple-points-on-curves]] — chapter 12's discriminant-collision derivation of the same taxonomy.
- [[general-equation-multiple-point]] — synthetic counterpart: equations that *prescribe* a $k$-fold point.
- [[first-species-cubic-configurations]] — explicit cubic instances of conjugate point, node, and cusp arising from this analysis.
