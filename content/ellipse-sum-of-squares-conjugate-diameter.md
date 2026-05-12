# Ellipse Sum-of-Squares Conjugate-Diameter Property

**Summary**: §368 of [[chapter-16-on-finding-curves-from-properties-of-the-ordinate]]. An elegant ellipse theorem: for any pair of conjugate diameters $AB, EF$ with circumscribed tangent parallelogram $GHIK$, the sum of squares of the two distances from the parallelogram's diagonals to the ellipse, measured along any chord parallel to one of the conjugate diameters, is constant — equal to twice the squared semi-conjugate-diameter. Geometrically a refinement of [[conjugate-diameters]]; algebraically the $n = 2$ instance of [[sum-of-ordinate-powers-curves]].

**Sources**: `raw/chapter16.pdf` (§368). Figure 79 (in `figures76-80.pdf`).

**Last updated**: 2026-05-11.

---

## Setup (figure 79)

Take an ellipse with conjugate diameters $AB$ and $EF$ (see [[conjugate-diameters]] for the definition: each one bisects all chords parallel to the other). Draw the parallelogram $GHIK$ whose four sides are the tangent lines at $A, B, E, F$. By the tangent-parallelogram theorem of §111, $GHIK$ is a parallelogram whose sides are parallel to $EF$ (sides $GH, IK$) and $AB$ (sides $HK, GI$).

Now draw any chord $MN$ of the ellipse parallel to the conjugate diameter $EF$. The chord meets the two diagonals $GK$ and $HI$ at points $P$ and $p$. Similarly, draw any chord $RS$ parallel to $AB$ meeting the diagonals at $\pi$ and $\rho$ (figure 79).

## The theorem

$$PM^2 + PN^2 \;=\; pM^2 + pN^2 \;=\; 2 \cdot CE^2.$$

Equivalently: for any chord parallel to one conjugate diameter, measured from either diagonal of the tangent parallelogram, the sum of squared distances to the two intersections with the ellipse is constant, equal to twice the squared *other* semi-conjugate-diameter. Symmetrically, for chords parallel to $AB$:

$$\pi R^2 + \pi S^2 \;=\; \rho R^2 + \rho S^2 \;=\; 2 \cdot CA^2.$$

## Proof sketch (§368)

Work in conjugate-axis coordinates. Set $CA = CB = a$, $CE = CF = b$ along the conjugate directions; let $CQ = t$ along the $AB$-direction and $QM = u$ along the $EF$-direction. The ellipse equation in conjugate-axis coordinates is

$$a^2 u^2 + b^2 t^2 = a^2 b^2,$$

i.e., the canonical ellipse in $(t, u)$ scaled coordinates ([[ellipse]]).

Let $P$ on diagonal $GK$ have rectangular abscissa $CP = x$, and let $MN$ parallel to $EF$ meet the diagonal at $P$ with ordinate $PM = y$ measured along $EF$. The slope of the diagonal $GK$ in conjugate-axis coordinates is some ratio $m / 1$, so $x = m t$. Set $b / (m a) = n$ (a single ratio). The chord parallel to $EF$ has $y = u + b t / a$, equivalently $t = x / m$ and $u = y - b x / (m a)$.

Substituting into the ellipse equation:

$$a^2 \left(y - \frac{b x}{m a}\right)^2 + b^2 \cdot \frac{x^2}{m^2} = a^2 b^2$$

expanding,

$$a^2 y^2 - \frac{2 a b x y}{m} + \frac{2 b^2 x^2}{m^2} = a^2 b^2.$$

Substituting $n = b / (m a)$, this becomes

$$y^2 - 2 n x y + 2 n^2 x^2 = b^2.$$

This is exactly the curve equation of [[sum-of-ordinate-powers-curves]] for $n = 2$ with $a^2$ replaced by $b^2$ — and so by Vieta, $PM^2 + PN^2 = y_1^2 + y_2^2 = P^2 - 2 Q = (2nx)^2 - 2 \cdot 2n^2 x^2 - (-2 b^2)$. Working it out:

$$PM^2 + PN^2 = P^2 - 2 Q = 4 n^2 x^2 - 2 (2 n^2 x^2 - b^2) = 2 b^2 = 2 CE^2.$$

Constant, as claimed.

## Why "conjugate diameter" matters

The result fails for arbitrary diameter pairs — the constancy depends on $AB$ and $EF$ being a *conjugate* pair, which is what makes the chord-parallel-to-one bisected by the other, and what gives the parallelogram its tangent property at $A, B, E, F$. The proof above used the conjugate-axis coordinate system, in which the ellipse takes its canonical form $a^2 u^2 + b^2 t^2 = a^2 b^2$.

This is the algebraic reason: only in conjugate-axis coordinates is the ellipse equation symmetric enough that the Newton identity $y_1^2 + y_2^2 = P^2 - 2Q$ collapses to a constant.

## Connection to the chapter

Inverse and forward directions:

- **Forward (chapter 5):** Given the ellipse, derive $PM^2 + PN^2 = 2 CE^2$ as a property of its conjugate-diameter chord pairs.
- **Inverse (chapter 16, §368):** Specify $PM^2 + PN^2 = a^2$ as the required property; the curve equation $y^2 - 2nxy + 2n^2 x^2 - a^2/2 = 0$ falls out as an ellipse with origin at center. §368 is presented in §368 explicitly as the forward direction "we obtain a rather elegant property of an ellipse" — Euler is showing that the inverse-problem result *also* explains a known elegant ellipse theorem.

## Figures

<!-- figures: auto-embedded -->

![Figures 76–80](figures/figures76-80.png)
*Figures 76–80*

## Related pages

- [[chapter-16-on-finding-curves-from-properties-of-the-ordinate]] — chapter summary.
- [[sum-of-ordinate-powers-curves]] — the general $n$-th power family; §368 is the $n = 2$ case.
- [[conjugate-diameters]] — chapter 5 definition and the tangent-parallelogram theorem.
- [[ellipse]] — canonical form $a^2 y^2 + b^2 x^2 = a^2 b^2$ used in the derivation.
- [[two-ordinate-sum-and-product]] — Vieta foundation used in the proof.
