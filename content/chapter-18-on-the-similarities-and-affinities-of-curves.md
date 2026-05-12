# Chapter 18 — On the Similarities and Affinities of Curves

**Summary**: After fifteen chapters of *classifying* curves, Euler turns to the *relations between curves*: when do two equations describe the same shape up to scale (**similarity**), up to independent horizontal and vertical scalings (**affinity**), or up to rigid motion (**equal curves in different positions**)? The answer hinges on what Euler calls *thread constants* — the dimensional bookkeeping of an equation. A single equation with a varying constant always describes either an infinite family of similar curves, or an infinite family of congruent copies positioned along a directrix.

**Sources**: `raw/chapter18.pdf` (§§435–456); figures 88–89 in `raw/figures86-89.pdf`; figures 90–93 in `raw/figures90-93.pdf`.

**Last updated**: 2026-05-12.

---

## The chapter at a glance

Chapter 18 is short — twenty-two sections — and structurally simple. It is built around a single algebraic device, **thread-degree homogeneity**, applied in three increasingly elaborate situations:

1. one varying constant, equation homogeneous in $(a, x, y)$ → similar curves;
2. two independent scaling ratios for $x$ and $y$ → affine curves;
3. one varying constant *not* appearing homogeneously → infinitely many congruent copies of the same curve in different positions.

The first two are classification statements (when do two curves stand in a given relation). The third is a construction statement: given a "directrix" along which the vertex of a curve travels, write *one* equation that captures *all* positions of the curve simultaneously.

## 1. Thread constants and homogeneity (§435)

In any equation $F(x, y; a, b, c, \ldots) = 0$, the variables $x, y$ and the constants $a, b, c$ are all "threads"; in every term the total **thread degree** (variables + constants) must be the same, on pain of comparing heterogeneous magnitudes. If no constants appear, $x$ and $y$ alone must be equidegreed in every term — but such an equation is homogeneous and represents a bundle of straight lines through the origin, not a proper curve.

See [[thread-constants]].

## 2. Similar curves (§§436–441, 447–448)

A single varying thread constant $a$ plus variables $x, y$ traces out an infinite family of curves differing only in size. They are **similar**:

- Geometric criterion (§§437–438): $AP/ap = AC/ac \Rightarrow PM/pm = AC/ac$; tangents make equal angles with their axes; arcs scale by the parameter ratio, areas by its square, osculating radii by the ratio itself.
- Algebraic criterion (§§439, 441): $y$ is a first-degree homogeneous function of $x$ and $a$; equivalently, after $x \mapsto X/n, y \mapsto Y/n$ and clearing $n$, the equation is unchanged.
- Examples: circles $y^2 = 2ax - x^2$, parabolas $y^2 = ax$.
- Construction (§440): pantograph-style — either point-by-point with $AP/ap = 1/n$ and $PM/pm = 1/n$, or via a fixed point $O$ with $OM/om = 1/n$ and $\angle AOM = \angle aom$.

See [[similar-curves]].

## 3. Affine curves (§§442–446)

If the abscissa ratio $1/m$ and ordinate ratio $1/n$ are allowed to be *different*, similarity is lost but a weaker relation survives: **affinity**. Affinity contains similarity as the special case $m = n$.

- Algebraic recipe (§443): substitute $x = X/m, y = Y/n$ in the original $y = P(x)$ to get $Y/n$ as a zero-degree function of $X$ and $m$.
- Important asymmetry (§444): similarity is intrinsic to the curve (one similar pair is similar with respect to *any* axis or homologous point), but **affinity is only with respect to the chosen axis**. Affine curves do share order and genus.
- Headline example (§445): every ellipse is affine to a circle; every ellipse is affine to every other ellipse; equal-axis-ratio ellipses are similar.
- Degenerate case (§446): for two-term equations $y^2 = cz$, $y^3 = c^2 z$, $y^2 = cz^2$, $y^3 z = c^3$, etc., affinity collapses back to similarity — all affine images of a parabola are still parabolas.

See [[affine-curves]].

## 4. Infinite copies of one curve (§§448–456)

If a single equation contains a varying constant *and* the equation is **not** homogeneous in $(a, x, y)$, the curves it describes are no longer similar — they may even be all congruent. The same shape, drawn many times in different positions, can be packaged in one equation.

Euler builds this in three stages:

- §449 — translation along a straight axis, illustrated by circles of radius $c$ with vertices sliding along a directrix curve $AaL$, axis $ab$ kept parallel to $AB$: $(y - A)^2 = 2c(x - a) - (x - a)^2$, where $A = Ka$ is the directrix ordinate at abscissa $a$. (figure 90)
- §§450 — same construction for an *arbitrary* curve with vertex-equation $u^2 = ct$ replaced by any $f(t, u) = 0$: substitute $t = z - a, u = y - A$.
- §§451–452 — rotation: vertex on a fixed circle of radius $c$, axis $ab$ kept directed through the center $O$. Substitute $t = z\cos\alpha + y\sin\alpha - c$, $u = y\cos\alpha - z\sin\alpha$. (figure 91)
- §§453–454 — most general: vertex on directrix *and* axis rotating, both governed by $a$. With $AK = a, Ka = A(a), \angle AOa = \alpha(a)$,

  $$t = (z - a)\cos\alpha - (y - A)\sin\alpha, \qquad u = (z - a)\sin\alpha + (y - A)\cos\alpha.$$

  (figure 92)
- §456 — closing example: infinite circles through fixed point $B$ with centers on line $AE$ (the meridian-circles of geographical maps), $y^2 = c^2 - 2az - z^2$. (figure 93)

§455 records the criterion: if the equation in $(t, u)$ has no constants, the curves are all *equal* (congruent); if it has a constant depending on $a$ such that $u$ is first-degree homogeneous in $t$ and that constant, the curves are *similar*; otherwise *dissimilar*.

See [[infinite-copies-of-curve]].

## Connections to earlier chapters

- The "circle as parabola with infinite axis / ellipse with $b^2 \to -b^2$" passages in chapter 6 ([[classification-of-conics]]) are special cases of the affinity recipe of §445.
- The diameter / center analyses in chapter 15 ([[diameter-and-center-from-equation]]) read parity of exponents in $Z(x, y) = 0$; chapter 18 reads parity of *thread* exponents in the joint variables and constants.
- The substitution $x = X/n, y = Y/n$ used here is the scaling subcase of the general coordinate transformation from chapter 2 ([[coordinate-transformations]]); the §453–454 substitution combines that scaling with translation and rotation.

## Figures

<!-- figures: auto-embedded -->

![Figures 86–89](figures/figures86-89.png)
*Figures 86–89*

![Figures 90–93](figures/figures90-93.png)
*Figures 90–93*

## Related pages

- [[thread-constants]]
- [[similar-curves]]
- [[affine-curves]]
- [[infinite-copies-of-curve]]
- [[coordinate-transformations]]
- [[classification-of-conics]]
