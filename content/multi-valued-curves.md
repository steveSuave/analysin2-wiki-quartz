# Multi-valued Curves

**Summary**: When $y$ is defined implicitly by a polynomial equation of degree $n$ in $y$ with single-valued coefficients in $x$, each abscissa gives up to $n$ ordinates. Euler works through the two-, three-, and four-valued cases (figures 3–6) and derives a parity principle: the number of real ordinates per abscissa is either $n$, $n-2$, $n-4$, … — so the parity of intersections is the same for every ordinate.

**Sources**: chapter1.pdf

**Last updated**: 2026-04-24

---

## Set-up (§16)

A *single-valued* case: $y = P$ with $P$ a single-valued function of $x$. Each abscissa gives one ordinate, so every vertical line $PM$ cuts the curve in one point $M$. Figure 2 illustrates: the curve $mEBMDM$ extends without interruption alongside the axis.

## Two-valued curves (§§17–18)

Let $y$ satisfy $y^2 = 2Py - Q$, i.e.

$$
y = P \pm \sqrt{P^2 - Q}.
$$

For each abscissa $x$:

- If $P^2 > Q$: two real ordinates $PM$, $PM$ on either side of $y = P$.
- If $P^2 < Q$: no real ordinate; no point on the curve at this abscissa (see the region near $P$ in figure 3).
- If $P^2 = Q$: the two ordinates coalesce; $y = P \pm 0$. Geometrically the curve "bends back" — points $C$, $E$, $D$, $F$, $G$, $H$, $I$ in figures 3 are the boundary locations between real-ordinate regions and complex-ordinate regions.

The two-valued curve may consist of visibly separated pieces (e.g., $MBDBM$ and $FmHm$ in figure 3) but is one curve: "these parts taken together are to be considered as one continuous or regular curve, since all the different parts come from a single function" (source: chapter1.pdf, §18). Every ordinate cuts the whole curve in 0 or 2 points, except at the coalescence locations $D$, $F$, $H$, $I$ where it meets the curve in a single point (tangent from above).

## Three- and four-valued curves (§§19–20)

If $y$ satisfies $y^3 - Py^2 + Qy - R = 0$ (single-valued $P, Q, R$), each abscissa gives 3 real ordinates or 1 (the complex roots come in pairs). Since the count is always at least 1, the curve necessarily extends indefinitely in both directions with the axis. It may be one connected branch (figure 4) or split into multiple pieces (figure 5).

If $y$ satisfies $y^4 - Py^3 + Qy^2 - Ry + S = 0$, each abscissa gives 4, 2, or 0 real ordinates (figure 6). The 0-case is possible, so the curve need not extend to infinity on both sides — a purely closed component is possible, enclosing a finite area (source: chapter1.pdf, §20).

## The parity principle (§21)

Let $n$ be the largest power of $y$ in the defining equation (with single-valued coefficients in $x$). For any given abscissa, the number of real ordinates is

$$
n, \; n - 2, \; n - 4, \; n - 6, \; \dots
$$

never $n \pm 1$ or $n \pm 3$. In particular, the parity of the intersection count $m(x)$ of a vertical line with the curve is *independent of $x$*: if one ordinate meets the curve in an even number of points, every ordinate does; if one meets it in an odd number, every ordinate does (source: chapter1.pdf, §21).

## Consequence for branches at infinity (§22)

If some ordinate cuts the curve in an odd number of points, then no ordinate can miss the curve. Hence the curve has at least one branch extending indefinitely in each direction of the axis, and the number of branches going to $+\infty$ (respectively $-\infty$) must itself be odd. If one ordinate cuts the curve evenly, then on each side the branch count is even (possibly zero). In every case the total number of branches extending indefinitely, summed over both directions, is even (source: chapter1.pdf, §22).

## Relation to Book I

This is the geometric face of Book I, chapter 1's *single-valued-and-multi-valued functions*. The algebraic content — the degree-$n$ polynomial equation in $y$ with single-valued coefficients — is the same; Book II adds the picture (intersections of vertical lines with the curve) and extracts the parity theorem from the algebraic fact that complex roots of a real polynomial come in conjugate pairs.

## Figures

<!-- figures: auto-embedded -->

![Figures 1–5](figures/figures1-5.png)
*Figures 1–5*

![Figures 6–10](figures/figures6-10.png)
*Figures 6–10*

## Related pages

- [[chapter-1-on-curves-in-general]]
- [[abscissa-and-ordinate]]
- [[algebraic-and-transcendental-curves]]
- [[continuous-and-discontinuous-curves]]
