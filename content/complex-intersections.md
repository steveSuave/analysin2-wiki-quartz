# Complex Intersections

**Summary**: When the ordinate $y$, eliminated from two simultaneous curve equations, is an *irrational* function of the abscissa $z$, real roots of the resulting eliminant in $z$ need not correspond to real geometric intersections — the matching ordinate may be complex. Euler calls these *complex intersections*: algebraic phantoms of the elimination that vanish geometrically. The number of real roots of the eliminant therefore gives only an *upper bound* on the number of real intersections, with equality iff $y$ is expressible as a single-valued (non-irrational) function of $z$.

**Sources**: `raw/chapter19.pdf` (§§466–473), `raw/figures94-98.pdf` (figure 96).

**Last updated**: 2026-05-12.

---

## The phenomenon (§§466–468)

After eliminating $y$ between two equations $F(z,y) = G(z,y) = 0$, one obtains a polynomial $R(z) = 0$ in the abscissa alone. Two situations differ sharply:

- **$y$ rational in $z$.** Each real root of $R(z) = 0$ yields a real ordinate via $y = \phi(z)$ with $\phi$ rational, so every real root corresponds to a true intersection.
- **$y$ irrational in $z$.** The two ordinate values from each curve at a given $z$ may both be complex *and equal to each other*. Algebraically, $z$ then satisfies both equations; geometrically, no real point is created.

> If it happens that the two complex values are equal, then there will be no true intersection. (source: chapter19.pdf, §466)

Consequence (§468):

> The number of real roots of the final equation in $z$ is not always the number of intersections. It can happen that there may be more roots than there are intersections, and there may be no intersections at all, even though there are two or more real roots $z$. Nevertheless, each intersection always provides a real root of $z$ in the final equation, and for this reason, there are always at least as many real roots as there are intersections. (source: chapter19.pdf, §468)

Test: a real root $z_0$ gives a real intersection iff the corresponding $y$ is real; if $y$ is complex at $z_0$ the intersection is *complex* (i.e., nonexistent geometrically).

## Worked example: disjoint parabola and circle (§§467–468, figure 96)

Place a parabola $EM$ with parameter $2a$ and a circle $AmB$ of radius $c$ on the same axis $BAE$ so they do *not* intersect (figure 96). Let $AE = b$. With $A$ as origin and positive $z$ toward $E$,

$$\text{parabola: } y^2 = -2az - 2ab, \qquad \text{circle: } y^2 = -2cz - z^2.$$

Eliminating $y$,

$$z^2 + 2(a + c)z - 2ab = 0 \implies z = -a - c \pm \sqrt{(a+c)^2 + 2ab}.$$

Two *real* roots in $z$, one positive and one negative — yet geometrically no intersection exists. Substituting back, $y$ is in both cases

$$y = \pm\bigl(-2a^2 - 2ac - 2ab \pm 2a\sqrt{a^2 + 2ac + c^2 + 2ab}\bigr)^{1/2},$$

and the radicand is negative: the ordinates are complex. The two real $z$-roots are the abscissas of *complex* intersections — algebraic shadows of the elimination.

## Sufficient conditions for no complex intersections (§§469–470, 473)

Complex intersections arise *only* when (after elimination) $y$ cannot be expressed as a single-valued function of $z$. Two diagnostic situations:

1. **Both equations have only even powers of $y$ with the principal axis a [[diameter-and-center-from-equation|diameter]] of both curves.** Then $y$ survives elimination only as $y^2$, hence as an irrational function $y = \pm\sqrt{\cdot}$ of $z$ (§469). Example: $y^2 - zy = a^2$ and $y^4 - 2zy^3 + z^3 y = b^2 z^2$ combine to $z = \pm a^2/(a^2 + b^2)^{1/2}$, which seems to give only two intersections; but $y^2 = \pm a^2 y/(a^2+b^2)^{1/2} + a^2$ admits two real $y$ for each root, yielding *four* genuine intersections.
2. **$y$ expressible as a single-valued function of $z$.** Then no abscissa corresponds to a complex ordinate, and every real root of the eliminant is a true intersection (§470).

Euler emphasizes (§473) that elimination producing an equation in which $y$ appears only to the first power is *not* automatically enough: division by a polynomial factor during elimination can mask complex intersections inside one factor.

## A subtler example: cubic vs. parabola via spurious factor (§§471–472)

Take the cubic $y^3 - 3ay^2 + 2a^2 y - 6az^2 = 0$ and the parabola $y^2 - 2az = 0$. The cubic has real ordinates for every abscissa (three values for $z < (a/3)(1/3)^{1/4}$); the parabola has no real ordinate for $z < 0$. Hence no intersection can occur at any negative abscissa.

Eliminate $y$: from the parabola $y^2 = 2az$, the cubic becomes $2azy - 6a^2 z + 2a^2 y - 6az^2 = 0$, so

$$y = \frac{6a^2 z + 6az^2}{2a^2 + 2az} = 3z.$$

But the previous equation is *divisible* by $y - 3z$; performing the division gives $2a^2 + 2az = 0$, that is $z = -a$. This suggests an intersection at $z = -a$ — but the parabola has no real ordinate at $z = -a$, so it is a *complex* intersection. The genuine intersections come from the factor $y - 3z = 0$: combined with $y^2 = 2az$ this gives $9z^2 - 2az = 0$, so $z = 0$ (origin) or $z = 2a/9$ (with $y = 2a/3$).

This shows that even when the eliminant in $y$ is linear in $y$ (no irrationality on the face of it), a *factored* eliminant can hide complex intersections inside one factor.

## Why "complex" rather than "imaginary"?

Euler does not use *imaginary* in the modern sense. His phrase is *complex intersection* (intersecti­onum imaginariarum), denoting that the algebraic apparatus produces a candidate but the ordinate, once recovered, is non-real. The phenomenon foreshadows the modern statement that two curves of orders $m$ and $n$ meet in exactly $mn$ points *counted in projective space, with multiplicity, including complex points* (Bézout's theorem). Euler's chapter 19 already accounts for the gap between the count in the real affine plane and the algebraic-elimination count.

## Figures

<!-- figures: auto-embedded -->

![Figures 94–98](figures/figures94-98.png)
*Figures 94–98*

## Related pages

- [[intersection-of-two-curves]]
- [[line-curve-intersection-bound]]
- [[elimination-of-ordinate]]
- [[chapter-19-on-the-intersection-of-curves]]
- [[diameter-and-center-from-equation]]
- [[multiple-points-on-curves]]
