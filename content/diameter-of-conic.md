# Diameter of a Conic Section

**Summary**: A *diameter* of a second-order line is any straight line that bisects all chords drawn parallel to a fixed direction (§90). Every conic has innumerably many diameters — one per direction. The construction comes directly from the **sum of roots** of the conic's quadratic-in-$y$ equation: for parallel chords $PMN$ and $pmn$ at abscissas $x$ and $x'$, the difference of midpoint heights is the constant $\epsilon/(2\zeta)$ times the difference of abscissas, so the midpoints lie on a single straight line (§§87–89). Where a diameter meets the curve, the tangent at that point is parallel to the chords the diameter bisects.

**Sources**: chapter5.pdf §§87–91, figures19-22.pdf (figures 19, 20)

**Last updated**: 2026-04-25

---

## The general equation as a quadratic in $y$ (§86)

The general second-order equation
$$\alpha + \beta x + \gamma y + \delta x^2 + \epsilon x y + \zeta y^2 = 0$$
divided through by $\zeta$ becomes
$$y^2 + \frac{\epsilon x + \gamma}{\zeta}\,y + \frac{\delta x^2 + \beta x + \alpha}{\zeta} = 0.$$
For each abscissa $x$ this is a quadratic in $y$; its two roots are the two ordinates $PM, PN$ of the chord through $P$ perpendicular to the axis (or oblique, if the coordinate system is oblique). The roots are real, equal (tangent), or complex.

The case $\zeta = 0$ collapses one ordinate to infinity but does not affect the diameter analysis (§86).

## Sum of roots and the diameter direction (§87, figure 19)

For a chord $PMN$ at abscissa $AP = x$,
$$PM + PN = -\frac{\epsilon x + \gamma}{\zeta}.$$
Pick a parallel chord $pmn$ at abscissa $Ap$. Subtracting,
$$PM + PN - pm - pn = -\frac{\epsilon(AP - Ap)}{\zeta} = -\frac{\epsilon\,Pp}{\zeta}.$$

Drawing $m\mu, n\nu$ parallel to the axis to the original ordinate $PMN$,
$$M\mu + N\nu = \frac{\epsilon\,Pp}{\zeta}.$$
That is, the midpoint of one chord lies *higher* than the midpoint of the other by $\frac{\epsilon}{2\zeta}\,Pp$ — a fixed multiple of the horizontal separation.

Crucially, "this ratio is the same, no matter where on the curve the straight lines $MN$ and $mn$ may be drawn, provided only that they meet the axis with the given angle" (source: chapter5.pdf, §87). The ratio depends only on the *direction* of the chords, not on which two chords are picked.

## The bisection lemma (§§88–89, figure 20)

If we slide the ordinate $PMN$ until $M$ and $N$ coincide, the chord becomes the tangent to the curve, with point of contact $C$. Draw a "chord ordinate" $KCI$ through $C$ parallel to the chosen chord direction. From the parallel chord ratios, with the intervals $CK, Ck$ on opposite sides of $C$ taken with opposite signs:
$$\frac{CI - CK}{MI} = \frac{\epsilon}{\zeta} = \frac{Ci - Ck}{mi}, \quad\text{so}\quad \frac{MI}{mi} = \frac{CI - CK}{Ci - Ck}.$$

Now (§89) pick the parallel chords so that $CI = CK$. This means each chord is drawn to make $MI$ vanish — i.e., the chord midpoint lies on the line $CL$ from the tangent contact $C$ that bisects $MN$. The same condition forces $Ci - Ck = 0$, hence $mi = nl$, i.e., $\ell$ also bisects the parallel chord $mn$.

**Conclusion (§89):** the line $CL\ell$ — drawn from the point of contact $C$ of the tangent, bisecting one chord $MN$ — bisects *every* chord parallel to that one.

## Definition and abundance (§90)

> Since the straight line $CL\ell$ cuts all ordinates parallel to the tangent into two equal parts, this line $CL\ell$ is usually called the DIAMETER of the second order line or the conic section. (source: chapter5.pdf, §90)

A conic has *innumerably many* diameters — one for each tangent direction at a point of the curve. Concretely: pick any point $C$ on the curve and the tangent there; draw any chord parallel to that tangent and bisect it at $L$; then $CL$ extended is the diameter for that family of parallel chords.

## Dual construction: midpoints of two parallel chords (§91)

The construction above starts from a point of tangency. The same diameter can be reached from any two parallel chords:

> If a straight line $L\ell$ bisects any two parallel ordinates $MN$ and $mn$, then it also bisects all the other ordinates which are parallel to these. (source: chapter5.pdf, §91)

So another method is: pick any two parallel chord ordinates $MN, mn$, bisect them at $L, \ell$, then $L\ell$ is a diameter and bisects every chord parallel to $MN$. Where $L\ell$ extended meets the curve at a point $C$, the tangent at $C$ is parallel to $MN$.

This duality — **point-of-contact ↔ midpoint of any chord in the family** — is the key construction of conic geometry. Both descriptions select the same line.

## Why diameters bisect: the algebra

The "magic" of the diameter property reduces to the formula $PM + PN = -(\epsilon x + \gamma)/\zeta$. The midpoint of the chord $PMN$ has ordinate
$$\frac{PM + PN}{2} = -\frac{\epsilon x + \gamma}{2\zeta}.$$
This is a *linear* function of $x$ — and the locus of points $(x, y)$ with $y = -(\epsilon x + \gamma)/(2\zeta)$ is a straight line. That straight line *is* the diameter for chords drawn at the angle of the given coordinate system.

If the coordinate system's ordinate angle is changed, the formula transforms but stays linear in the new abscissa (cf. §103–105 in [[center-of-conic]]) — so a new diameter is obtained for the new chord direction. Different obliquity, different diameter; but always a straight line.

## Tangent at the endpoint of a diameter

When a diameter $L\ell$ extended meets the curve, it does so at one or two points. Each such point $C$ is a point of *tangency* for the chord direction the diameter bisects: the tangent at $C$ is parallel to the chords. This is the converse of the §89 construction:

- §89: tangent at $C$ → diameter as bisector locus.
- §91: bisector locus of parallel chords → meets curve at points where the tangent is parallel to the chords.

Both converge on the same line through $C$.

## Special-case behavior of $\zeta$

When $\zeta = 0$, the equation becomes linear in $y$: each abscissa has one ordinate, the second has receded to infinity. The diameter formalism still applies — the "midpoint of a chord at infinity" makes sense projectively — but Euler postpones the parabolic case. Only when $\zeta \neq 0$ does the formula $\frac{PM+PN}{2} = -(\epsilon x + \gamma)/(2\zeta)$ give a finite line of midpoints.

## Figures

<!-- figures: auto-embedded -->

![Figures 19–22](figures/figures19-22.png)
*Figures 19–22*

## Related pages

- [[chapter-5-on-second-order-lines]]
- [[chord-rectangle-property]] — the *product* of roots gives the next strand of conic geometry
- [[center-of-conic]] — all diameters of a conic meet in one point
- [[conjugate-diameters]] — every diameter has a partner that bisects chords parallel to itself
- [[oblique-coordinates]]
- [[general-equation-of-order-n]]
