# Center of a Conic Section

**Summary**: All [[diameter-of-conic|diameters]] of a second-order line meet in a single point, the **center**. Computed by intersecting the diameter equations for two different chord directions, the center lies at
$$AD = \frac{2\beta\zeta - \gamma\epsilon}{\epsilon^2 - 4\delta\zeta},\qquad CD = \frac{2\gamma\delta - \beta\epsilon}{\epsilon^2 - 4\delta\zeta},$$
*independent of the obliquity* of the coordinate system (§§106–107). Each diameter is bisected by the center (§108). Euler defines the center in §107: "Since this point in any second order line is unique and all diameters pass through it, it is usually called the **CENTER** of the conic section."

**Sources**: chapter5.pdf §§101–110, figures23-25.pdf (figures 25, 26)

**Last updated**: 2026-04-25

---

## The diameter equation in the rectangular case (§101, figure 25)

For an ordinate of slope $\epsilon/\zeta$ relative to the axis, the [[diameter-of-conic|diameter]] is the locus of midpoints $L$ of chords $MN$ at varying abscissa. Letting $PL = z$ and applying the sum-of-roots formula,
$$z = \tfrac{1}{2}(PM + PN) = -\frac{\epsilon x + \gamma}{2\zeta},$$
so the diameter equation is
$$2\zeta z + \epsilon x + \gamma = 0. \qquad (\star)$$

This is a straight line in $(x, z)$, confirming that the diameter is straight (which §90 already asserted from a different angle).

## Length of the diameter (§102)

Where the diameter meets the curve — at points $G, I$ — the chord $MN$ collapses ($M = N = $ point on curve), so $PM = PN$, equivalently $(PM - PN)^2 = 0$. Using
$$PM + PN = -\frac{\epsilon x + \gamma}{\zeta},\qquad PM \cdot PN = \frac{\delta x^2 + \beta x + \alpha}{\zeta}$$
and $(PM - PN)^2 = (PM + PN)^2 - 4\,PM \cdot PN$,
$$0 = (PM - PN)^2 = \frac{(\epsilon^2 - 4\delta\zeta)x^2 + 2(\epsilon\gamma - 2\beta\zeta)x + (\gamma^2 - 4\alpha\zeta)}{\zeta^2}.$$

So the abscissas $AK, AH$ at which the diameter meets the curve satisfy
$$x^2 - \frac{2(\beta\zeta - \epsilon\gamma)}{\epsilon^2 - 4\delta\zeta}\,x + \frac{\gamma^2 - 4\alpha\zeta}{\epsilon^2 - 4\delta\zeta} = 0,$$
yielding
$$AK + AH = \frac{4\beta\zeta - 2\epsilon\gamma}{\epsilon^2 - 4\delta\zeta},\qquad AK \cdot AH = \frac{\gamma^2 - 4\alpha\zeta}{\epsilon^2 - 4\delta\zeta}.$$
The diameter length squared (in rectangular coordinates):
$$IG^2 = (AH - AK)^2(1 + \tfrac{\epsilon^2}{4\zeta^2}) = \frac{[\,4(2\beta\zeta - \epsilon\gamma)^2 - 4(\epsilon^2 - 4\delta\zeta)(\gamma^2 - 4\alpha\zeta)\,]}{(\epsilon^2 - 4\delta\zeta)^2}\cdot\frac{\epsilon^2 + 4\zeta^2}{4\zeta^2}.$$

Euler simplifies this to $IG^2 = (\epsilon^2 + 4\zeta^2)/(4\zeta^2)$ in a special calibration (§102 final line).

## Diameter equation in oblique coordinates (§§103–105)

Now substitute an oblique coordinate change: ordinate $Mp$ at angle to the axis with sine $\mu$ and cosine $\nu$, new abscissa $Ap = t$, new ordinate $pM = u$, so $y = \mu u$ and $x = t + \nu u$. Then the original equation
$$\alpha + \beta x + \gamma y + \delta x^2 + \epsilon xy + \zeta y^2 = 0$$
becomes
$$u^2 + \frac{((\mu\epsilon + 2\nu\delta)t + \mu\gamma + \nu\beta)u}{\mu^2\zeta + \mu\nu\epsilon + \nu^2\delta} + \frac{\delta t^2 + \beta t + \alpha}{\mu^2\zeta + \mu\nu\epsilon + \nu^2\delta} = 0.$$

The diameter equation for this new ordinate direction (sum-of-roots = $2v$ for midpoint $\ell$ at $p\ell = v$, with foot-of-perpendicular adjustments via $\mu = q/v$, $\nu = (p-t)/v$) reduces algebraically to the linear relation
$$(2\mu^2\zeta + \mu\nu\epsilon)q + (\mu\epsilon + 2\nu\delta)p + \mu\gamma + \nu\beta = 0,$$
or, dividing by $\mu$,
$$(2\mu\zeta + \nu\epsilon)q + (\mu\epsilon + 2\nu\delta)p + \mu\gamma + \nu\beta = 0. \qquad (\star\star)$$

This is the diameter equation in $(p, q)$ coordinates for the oblique direction $(\mu, \nu)$.

## Intersection of two diameters: the center (§106)

The center $C$ is the simultaneous solution of two diameter equations — say, the "axis-perpendicular" diameter $(\star)$ for one direction, and a different diameter $(\star\star)$ for another obliquity. Drop a perpendicular from $C$ to the axis, with foot $D$ and let $AD = g$, $CD = h$. Then $C$ satisfies both
$$2\zeta h + \epsilon g + \gamma = 0\qquad \text{(from }(\star)\text{)}$$
and
$$(2\mu\zeta + \nu\epsilon)h + (\mu\epsilon + 2\nu\delta)g + \mu\gamma + \nu\beta = 0\qquad \text{(from }(\star\star)\text{)}.$$

Multiply the first by $\mu$ and subtract:
$$\nu\epsilon h + 2\nu\delta g + \nu\beta = 0\quad\Longleftrightarrow\quad \epsilon h + 2\delta g + \beta = 0.$$

The factor $\nu$ has dropped out — the resulting equation contains *no* obliquity parameter. Combining with the first equation:
$$h = -\frac{\epsilon g + \gamma}{2\zeta} = -\frac{2\delta g + \beta}{\epsilon},$$
so
$$(\epsilon^2 - 4\delta\zeta)g = 2\beta\zeta - \gamma\epsilon,\qquad g = \frac{2\beta\zeta - \gamma\epsilon}{\epsilon^2 - 4\delta\zeta},$$
and
$$h = \frac{2\gamma\delta - \beta\epsilon}{\epsilon^2 - 4\delta\zeta}.$$

> In these calculations the quantities $\mu$ and $\nu$ do not appear; the obliquity of the ordinate $pMn$ depends on these, so that it is clear that the point $C$ remains the same no matter how the obliquity varies. (source: chapter5.pdf, §106)

This is the key fact: every diameter — whatever its associated chord direction — passes through this single point $(g, h)$.

## All diameters pass through the center (§107)

> It follows that all diameters $IG$ and $ig$ pass through the same point $C$. Once this point is found, all diameters pass through it, and conversely, all chords which pass through the point are diameters which bisect all chords drawn with a certain angle. (source: chapter5.pdf, §107)

This justifies Euler's naming:

> Since this point in any second order line is unique and all diameters pass through it, it is usually called the **CENTER** of the conic section. (source: chapter5.pdf, §107)

The "conversely" is significant: any chord through the center *is* a diameter — it bisects all chords parallel to *some* direction (namely, the direction whose diameter is that chord). So through the center there is a one-parameter family of diameter–chord-direction pairings. We will see in [[conjugate-diameters]] that for each diameter, the chord direction it bisects is itself a diameter — its *conjugate*.

## The center bisects each diameter (§108)

From §102, the abscissas of the two endpoints $K, H$ of a diameter on the curve satisfy
$$AK + AH = \frac{4\beta\zeta - 2\gamma\epsilon}{\epsilon^2 - 4\delta\zeta} = 2g.$$
So the *midpoint* of the segment $KH$ on the axis is at abscissa $g = AD$ — that is, exactly under the center $C$.

Since the diameter is a straight line and the center $C$ lies on it (§107), and the projection of $C$ onto the axis is the midpoint of $KH$ on the axis, $C$ is the midpoint of $KH$ on the diameter itself. Hence:

> Not only do all diameters pass through the same point $C$, but they are also bisected by that point. (source: chapter5.pdf, §108)

## Choosing the center as origin (§§109–110)

Once the center is identified, take any diameter $AI$ as the new axis with chord ordinates $MN$ at angle $\angle APM = q$ (figure 26). Now $PM = -PN$ (the two ordinates of the same chord are equal in length, opposite in sign), so the **sum** $PM + PN = 0$, forcing the linear-in-$y$ term to vanish:
$$y^2 = \alpha + \beta x + \gamma x^2.$$

Setting $y = 0$ gives the diameter's intersections with the curve at $G, I$:
$$AG + AI = -\beta/\gamma,\qquad AG \cdot AI = \alpha/\gamma.$$
The center $C$, midpoint of $GI$, is at $AC = -\beta/(2\gamma)$.

Now translate the origin to $C$: let $CP = t$, then $x = -\beta/(2\gamma) - t$ (or $+t$, by sign convention), and substituting,
$$y^2 = \alpha - \frac{\beta^2}{4\gamma} + \gamma t^2.$$

Renaming constants ($\alpha - \beta^2/(4\gamma) \to \alpha$, $\gamma \to -\beta$ with sign), Euler obtains the **center-form equation**
$$y^2 = \alpha - \beta x^2.$$

This is the workhorse equation for the rest of the chapter. It is what every conic looks like when (i) any diameter is taken as the axis and (ii) the origin is at the center.

In this form:
- The diameter length on the axis is $GI = 2\sqrt{\alpha/\beta}$.
- The chord through the center perpendicular (in the oblique sense — see §111) is $EF = 2\sqrt{\alpha}$.
- $\alpha$ and $\beta$ depend on which diameter was chosen as axis, but $\alpha/\beta$ encodes the diameter length.

## The center as a coordinate-invariant point

The remarkable feature of the §106 calculation is that the obliquity $(\mu, \nu)$ cancels out. This means: if we *change* the coordinate system arbitrarily — different obliquity, different angle, different units of $x$ or $y$ — and then recompute the center from the new coefficients, we land at the *same physical point* on the curve.

This is a coordinate-invariance theorem analogous to [[degree-invariance]] (the degree of the equation is preserved under all coordinate changes). The center is intrinsic to the conic, not to the equation.

> The point $C$ remains the same no matter how the obliquity varies. (source: chapter5.pdf, §106)

Three intrinsic invariants of a second-order line have now been identified: order ([[order-of-an-algebraic-curve]]), the diameter family (chapter 5 §§87–91), and the center (this page). Foci, latus rectum, and principal axes are upcoming intrinsics in [[principal-axes-and-foci]].

## Figures

<!-- figures: auto-embedded -->

![Figures 23–25](figures/figures23-25.png)
*Figures 23–25*

![Figures 26–29](figures/figures26-29.png)
*Figures 26–29*

## Related pages

- [[chapter-5-on-second-order-lines]]
- [[diameter-of-conic]] — diameters are the lines whose intersection defines the center
- [[conjugate-diameters]] — once the center is the origin, every diameter has a partner
- [[principal-axes-and-foci]] — among all conjugate pairs at the center, exactly one is orthogonal
- [[coordinate-transformations]] — the §103–105 oblique transformation
- [[degree-invariance]] — analogous coordinate-invariance result
