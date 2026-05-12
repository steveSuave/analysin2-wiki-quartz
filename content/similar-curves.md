# Similar Curves

**Summary**: Two curves are **similar** when their equations have the same form up to a common scaling of variables and parameter. Algebraically: $y$ is a first-degree homogeneous function of $x$ and the parameter $a$. Geometrically: homologous abscissas and ordinates scale by the same ratio, tangent angles are preserved, arcs scale linearly, areas quadratically, osculating radii linearly. The chapter-18 generalization of "all circles are similar" or "all parabolas are similar".

**Sources**: `raw/chapter18.pdf` §§436–441, §§447–448; figures 88–89 in `raw/figures86-89.pdf`.

**Last updated**: 2026-05-12.

---

## Definition by one varying constant (§§436–437)

Take an equation with one thread constant $a$ and variables $x, y$, with each term of the same thread degree (see [[thread-constants]]). Different values of $a$ give different curves; Euler says these curves are **similar to each other**, and there is no more difference between them than between two circles of different radius (§436).

The chapter's working example (§437, figure 88):
$$y^3 - 2x^3 + ay^2 - a^2 x + 2a^2 y = 0.$$
Every term has thread degree 3. Setting $AC = a$, $AP = x$, $PM = y$ gives curve $AMB$. Setting $ac = AC/n = a/n$, $ap = x/n$, $pm = y/n$ gives curve $amb$ (figure 89). Substituting in the equation yields each term divided by $n^3$, so the equation is unchanged: $amb$ satisfies the same equation as $AMB$.

## Geometric properties (§438)

If $AP/ap = AC/ac$ (homologous abscissas), then $PM/pm = AC/ac$ (homologous ordinates), so $AP/PM = ap/pm$ — the right triangles $APM$ and $apm$ are similar in the geometric sense.

Beyond corresponding coordinates, all "similarly drawn" lines preserve the ratio:

- arc lengths $AM, am$ scale as $AC : ac$;
- areas $APM, apm$ scale as $AC^2 : ac^2$;
- for any two homologous points $O, o$ with $AO/ao = AC/ac$ and angle $\angle AOM = \angle aom$, the chords $OM/om = AC/ac$;
- tangents at homologous points make equal angles with the axis;
- osculating radii (from chapter 14, [[osculating-circle]]) scale as $AC : ac$.

## Algebraic criterion: first-degree homogeneity (§§439, 441)

§439 states the criterion compactly: the equations whose curves are similar are exactly those for which $y$ is a **first-degree homogeneous function of $x$ and $a$**. Conversely, given any equation $y = P(x, a)$ with $P$ first-degree homogeneous in its arguments, assigning successive values to $a$ generates an infinite family of similar curves.

§441 packages this as a substitution test: in the original equation in $(x, y)$, substitute $x = X/n, y = Y/n$ to get an equation in $(X, Y, n)$; multiply through to clear the $n$ denominators. The resulting equation has each term of equal thread degree in $X, Y, n$, recovering the §435 form. **The criterion is: variables and varying constant appear in the same degree everywhere**.

## Examples

- **Circles** (§439): $y^2 = 2ax - x^2$. Substituting $x = X/n, y = Y/n$: $Y^2/n^2 = 2aX/n - X^2/n^2$, so $Y^2 = 2anX - X^2$ — a circle of diameter $2an$. All circles are similar.
- **Parabolas** (§439): $y^2 = ax$. Each parabola similar to every other.
- **Ellipse vs circle** (§445): $y^2 = 2cx - x^2$ (circle) becomes $Y^2 = 2ncX - X^2$ under similarity scaling — still a circle, larger by factor $n$. To produce an ellipse we need an *independent* scaling of $x$ and $y$: see [[affine-curves]].

## Construction (§440)

Given $AMB$ with rectangular coordinates $AP, PM$ and a chosen ratio $1/n$, the similar curve $amb$ can be built in two ways:

- **Coordinate method**: on a parallel axis $ab$, mark $ap = AP/n$ and erect $pm = PM/n$. The locus of $m$ as $M$ traces $AMB$ is $amb$.
- **Polar/pantograph method**: pick any fixed point $O$, find the corresponding homologous point $o$, and for each $M$ on $AMB$ produce $m$ with $\angle aom = \angle AOM$ and $om = OM/n$.

The second method is the principle behind mechanical instruments for drawing similar figures of any prescribed size.

## Infinitely many similar curves (§§447–448)

With one thread constant varying, the family is one-parameter; with two thread constants $a, b$ each varying, the family is two-parameter ("infinity of infinities"); and so on.

§448 makes a topological observation: the one-parameter family of similar curves *fills the plane* — through every point of the plane passes one curve of the family. The infinity is "the right size" for a single point to pin down a member.

A similar curve family can also be a family of **equal** (congruent) curves differing only in position: e.g. $y = a + \sqrt{2cx - x^2}$ is an infinite family of circles with equal radius $c$ whose centers slide along the perpendicular to the axis. This sits between similarity and the directrix construction of [[infinite-copies-of-curve]].

## Figures

<!-- figures: auto-embedded -->

![Figures 86–89](figures/figures86-89.png)
*Figures 86–89*

## Related pages

- [[thread-constants]] — the algebraic prerequisite.
- [[affine-curves]] — the looser relation when $x$ and $y$ scale independently.
- [[infinite-copies-of-curve]] — same-shape, different-position constructions.
- [[chapter-18-on-the-similarities-and-affinities-of-curves]]
- [[osculating-circle]] — the curvature radius that scales linearly with the parameter ratio.
