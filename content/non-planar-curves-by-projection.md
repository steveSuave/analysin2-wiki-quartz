# Non-Planar Curves by Projection

**Summary**: §§131–136 of the Appendix on Surfaces. A **non-planar (skew) curve** in space requires three coordinates and cannot be captured by a single equation — it needs **two equations in $(x, y, z)$**, each defining a surface and the curve being their intersection. The standard analytic tool is the **projection** onto a coordinate plane: eliminate one variable to get a 2D equation in the remaining two, which describes the foot of the perpendicular dropped from each curve point. Two projections suffice to reconstruct the curve.

**Sources**: `raw/appendix6.pdf`, §§131–136. Figure 148 in `raw/figures148-149.pdf`.

**Last updated**: 2026-05-12.

---

## §131–132 — Why one equation is not enough

A single equation in $(x, y, z)$ gives a surface (a 2D locus). To pin down a curve (a 1D locus), one needs **two equations**: each fixes a surface, and the curve is where they meet.

> One equation in the three coordinates is not sufficient... For this reason, two equations are required, so that if some value is assigned to one of the variables, the other two will be determined. (source: appendix6.pdf, §132)

## §§133–134 — Projecting a curve $GMH$ (figure 148)

Setup (figure 148): three perpendicular axes $AB, AC, AD$ define three coordinate planes. Curve $GMH$ in space. From each point $M$ on the curve, drop $MQ \perp$ plane $BAC$. The foot $Q$ has 2D coordinates $AP, PQ$ in the plane $BAC$ — call them $x, y$.

If the curve is given by two equations $F_1(x, y, z) = 0, F_2(x, y, z) = 0$, eliminating $z$ between them gives an equation $E(x, y) = 0$ — the **equation of the projection** $EQF$ in plane $BAC$.

## §135 — Reconstructing the curve from two projections

> The single projection $EQF$ is not sufficient to know the curve $GMH$. However, if we also know, for each point $Q$, the perpendicular $QM = z$, then from the projection $EQF$ we can easily construct the curve $GMH$. (source: appendix6.pdf, §135)

To recover the space curve we need:

- The projection equation $E(x, y) = 0$ (where the curve sits in the $xy$-plane),
- **One additional piece of information**: either the equation in $(x, z)$ (projection onto $BAD$), or in $(y, z)$ (projection onto $CAD$), or a single relation involving $z$ in addition to $(x, y)$.

Two of the three coordinate-plane projections together determine the curve completely.

## §136 — Each pair of equations expresses different things

> The equation in $z$ and $x$ expresses the projection of the curve $GMH$ onto the plane $BAD$, the equation in $z$ and $y$ expresses the projection onto the plane $CAD$, and the equation in the three variables $x, y, z$ expresses the surface on which the curve $GMH$ lies. (source: appendix6.pdf, §136)

So the original two equations of the curve each define a surface containing it; eliminating one variable at a time gives the three projections. Algebraically: from two equations in 3 variables, eliminate any single variable → equation in the other two. Three choices of variable to eliminate, three projections.

## Modern reading: implicit space curves

In modern terms, a non-planar curve is the **transverse intersection of two surfaces**. The projection $E(x, y) = 0$ is the result of the **elimination ideal** $\langle F_1, F_2 \rangle \cap k[x, y]$. Two projections (onto distinct coordinate planes) generically suffice because the space curve is locally a graph $z = f(x, y)$ over its projection plus discrete branch points.

## Cross-references

- Generalizes [[intersection-of-two-curves]] (Book II Chapter 19) from plane intersections to space intersections.
- The projection is computed by the same elimination procedure as in [[elimination-of-ordinate]] §§474–482 — but applied to 3-variable systems.
- The pair $(E(x,y), \text{lift to } z)$ is a precursor to modern parametric/implicit duality for space curves.

## Figures

<!-- figures: auto-embedded -->

![Figures 148–149](figures/figures148-149.png)
*Figures 148–149*

## Related pages

- [[appendix-6-on-the-intersection-of-two-surfaces]]
- [[intersection-of-two-surfaces]]
- [[intersection-of-two-curves]]
- [[elimination-of-ordinate]]
- [[oblique-plane-section-method]]
