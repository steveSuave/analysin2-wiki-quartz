# Chord Rectangle Property of a Conic

**Summary**: The **product** of the two ordinate roots of a conic's equation, $PM \cdot PN = (\delta x^2 + \beta x + \alpha)/\zeta$, factors as $\frac{\delta}{\zeta}(x - AE)(x - AF) = \frac{\delta}{\zeta}\, PE \cdot PF$, where $AE, AF$ are the abscissas at which the axis cuts the curve. Hence for *any* two transverse-chord systems on the same conic, $\frac{PM\cdot PN}{PE\cdot PF}$ is a fixed constant — the conic's "rectangle ratio" (§§92–93). When the chord becomes a tangent, $PM \cdot PN \to PC^2$, giving the tangent rectangle property $\frac{PC^2}{PM\cdot PN} = \frac{pC^2}{pm\cdot pn}$ (§94). Iterating with inscribed quadrilaterals and trapezia (§§96–99) produces the classical projective property that $\frac{MP\cdot MQ}{MR\cdot MS}$ is constant for any point $M$ on the curve — **the property Newton calls upon throughout the *Principia***.

**Sources**: chapter5.pdf §§92–100, figures19-22.pdf (figures 19, 20, 21, 22), figures23-25.pdf (figures 23, 24)

**Last updated**: 2026-04-25

---

## Product of roots and its factorization (§92)

From the conic's quadratic-in-$y$ form
$$y^2 + \frac{\epsilon x + \gamma}{\zeta} y + \frac{\delta x^2 + \beta x + \alpha}{\zeta} = 0,$$
the product of the two ordinate roots at abscissa $x$ is
$$PM \cdot PN = \frac{\delta x^2 + \beta x + \alpha}{\zeta}.$$

The numerator $\delta x^2 + \beta x + \alpha$ is a quadratic in $x$. If the axis crosses the curve at two points $E, F$ (figure 19), then setting $y = 0$ gives $\delta x^2 + \beta x + \alpha = 0$ with roots $AE, AF$, so
$$\delta x^2 + \beta x + \alpha = \delta(x - AE)(x - AF).$$
Substituting $x = AP$, since $AP - AE = PE$ and $AP - AF = -PF$ (with sign convention),
$$PM \cdot PN = \frac{\delta}{\zeta}\,PE \cdot PF.$$

The rectangle on the two halves of *any* chord is in the constant ratio $\delta/\zeta$ to the rectangle $PE \cdot PF$ on the corresponding piece of the axis.

## The fundamental ratio is universal (§93, figure 21)

The choice of axis was arbitrary in §92, so the same ratio $\delta/\zeta$ governs the relation between *any* chord-of-the-curve and the chord drawn parallel to it through any other point.

Pick any straight line $PEF$ that intersects the conic at $E, F$ and any two ordinates $NMP, npm$ parallel to a fixed direction (figure 21):
$$\frac{PM \cdot PN}{PE \cdot PF} = \frac{pm \cdot pn}{pe \cdot pf} = \frac{\delta}{\zeta}.$$
By symmetry of the role "axis vs. ordinate," taking a different chord direction as axis:
$$\frac{PM\cdot PN}{PE\cdot PF} = \frac{pm\cdot pn}{pe\cdot pf} = \frac{qM\cdot qN}{qe\cdot qf} = \frac{rm\cdot rn}{re\cdot rf}.$$

> This is our second general property of a second order line. (source: chapter5.pdf, §93)

The first general property is the diameter property (sum of roots → bisection locus, see [[diameter-of-conic]]); this is the second.

## The tangent-rectangle property (§94, figure 24)

When the two points $M, N$ on the curve coincide, the chord becomes the tangent through that point, and $PM \cdot PN$ becomes a square: the square of the segment from $P$ to the point of contact $C$.

Apply §93 with the chord through $C$ tangent and another transverse chord:
$$\frac{PC^2}{PM\cdot PN} = \frac{pC^2}{pm\cdot pn}.$$

> If $MN$ is any ordinate which is extended to the tangent and meets it with a given angle, then the ratio of the square of the straight line $CP$ to the rectangle $PM \cdot PN$ is always constant. (source: chapter5.pdf, §94)

## Equation along a diameter (§95)

When the diameter $CD$ is taken as axis (figure 20), with $C$ the contact point of the tangent and $D$ the second intersection, half the chord $LM$ becomes the new ordinate $y$, and $CL = x$, $LD = a - x$ where $a = CD$. The product law $LM^2 / (CL \cdot LD)$ is constant:
$$\frac{y^2}{x(a-x)} = \frac{h}{k} \implies y^2 = \frac{h}{k}(ax - x^2).$$

This is the **diameter-form equation** of any second-order line. It will be the workhorse for chapters 6–8: parabola when $h/k$ scales appropriately, ellipse when the right side is positive over a finite range, hyperbola when negative.

## Inscribed quadrilateral with parallel sides (§§96–98, figure 22)

Take any two parallel chords $AB, CD$ — call the resulting figure $ACDB$ a *quadrilateral inscribed* in the conic. From any other point $M$ of the curve, draw $MN$ parallel to $AB$ (and $CD$); this chord meets $AC$ at $P$ and $BD$ at $Q$. **Claim:** $MP = NQ$ and $MQ = NP$.

The reason: the diameter through the midpoints of $AB$ and $CD$ also passes through the midpoint of $MN$ (because all three chords are parallel). By elementary geometry, the same line through the midpoints of opposite sides of the trapezium $ABDC$ also bisects the segment $PQ$. Two segments $MN$ and $PQ$ that share a midpoint must satisfy $MP = NQ$ and $MQ = NP$.

So in addition to the four points $A, B, C, D$ on the conic, **a fifth point $M$ on the conic determines a sixth point $N$ on the conic**, with $NQ = MP$.

Now combine with the tangent-rectangle property: extending the inscribed-quadrilateral construction (§§96–98) yields
$$\frac{MP \cdot MQ}{MR \cdot MS}\;=\;\text{constant}$$
for *any* point $M$ of the curve, where $MP, MQ, MR, MS$ are the segments from $M$ to the four sides of an inscribed parallelogram (or, more generally, the four sides of an inscribed trapezium — see §99).

## The general projective form (§99, figure 23)

> Let $A, B, C, D$ be any four points on a second order line, and let the points be joined by straight lines to form the inscribed trapezium $ABDC$. We will deduce from what has gone before the property of conic sections. That is, if from any point $M$ of the curve, the straight lines $MP, MQ, MR$, and $MS$ are drawn so as to meet the four sides of the trapezium with the same angle, then the products of the lengths of the two lines to opposite sides are always in a constant ratio. (source: chapter5.pdf, §99)

Concretely: pick any four points $A, B, C, D$ on the conic; their joining lines form an inscribed trapezium with four sides. From any other point $M$ on the conic, drop four lines to the four sides — all at the same fixed angle to those sides. Call the foot-of-perpendicular distances $MP, MQ, MR, MS$. Then
$$\frac{MP \cdot MQ}{MR \cdot MS} = \text{const}$$
where the products pair *opposite sides* against each other. The constant depends on the trapezium and the angle, not on $M$.

This is the **anharmonic / projective-cross-ratio** statement of "the locus is a conic." Any locus of points $M$ for which this rectangle ratio against four fixed lines is constant *is* a conic — Euler will use this in subsequent chapters.

## Geometric mean construction (§100, figure 24)

A consequence of $\frac{PM\cdot PN}{PC^2} = \frac{pm \cdot pn}{pC^2}$: if $L$ is the point on chord $MN$ such that $PL = \sqrt{PM \cdot PN}$ (geometric mean), then
$$\frac{PL^2}{PC^2} = \frac{p\ell^2}{pC^2}\quad\Longleftrightarrow\quad \frac{PL}{PC} = \frac{p\ell}{pC},$$
which means **$L$, $\ell$, and $C$ are collinear**.

In other words: pick two parallel chords; on each, mark the point that is the geometric mean of its two halves; the line through those geometric-mean points passes through the contact point $C$ of the tangent parallel to the chords. Equivalently, every line drawn from $C$ parallel to a fixed direction cuts each chord parallel to that direction in its geometric mean — this line is the "tangent diameter" in modified form.

## Why the rectangle ratio is the right invariant

The diameter property (§§87–91) tells us where the *midpoint* of a chord lies; the rectangle property tells us how big the *product* of half-chords is. Together, sum and product determine the chord completely (one is $S$, the other is $P$, and the chord lengths are roots of $z^2 - Sz + P = 0$). So the two strands are not independent geometric facts — they are the two coefficients of the conic's quadratic-in-$y$ equation, in geometric guise.

This is also why the projective form (§99) is unavoidable: any algebraic locus whose points satisfy a fixed bilinear ratio in distances to four fixed lines must satisfy a degree-2 equation in the coordinates — i.e., must be a conic.

## Connection to Newton's *Principia*

The rectangle-ratio property is the hinge on which Newton hangs his geometric proofs of Kepler's laws. Euler will say so explicitly when he reaches the tangent-construction theorem $AK\cdot BL = CE^2$ (§122; see [[tangent-properties-conic]]): "These are the main properties of conic sections from which NEWTON found the solution to many important problems in his *Principia*" (source: chapter5.pdf, §122). The §99 form is the most general statement; the §94, §122 forms are the specializations Newton actually applies.

## Figures

<!-- figures: auto-embedded -->

![Figures 19–22](figures/figures19-22.png)
*Figures 19–22*

![Figures 23–25](figures/figures23-25.png)
*Figures 23–25*

## Related pages

- [[chapter-5-on-second-order-lines]]
- [[diameter-of-conic]] — companion property: the *sum* of roots gives the diameter locus
- [[tangent-properties-conic]] — $AK \cdot BL = CE^2$, the tangent-rectangle property used by Newton
- [[conjugate-diameters]] — diameter-form $y^2 = \frac{h}{k}(ax - x^2)$ specializes to $y^2 = \alpha - \beta x^2$ at the center
- [[curve-through-given-points]] — five points fix a conic; here we see how four points + projective ratio fixes a fifth
- [[oblique-coordinates]]
