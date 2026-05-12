# Sine Line

**Summary**: §520. The curve $y/a = \arcsin(x/c)$ — the simplest transcendental curve of the circular-arc genus. Multi-valued: any vertical line cuts it in infinitely many points $s, \pi-s, 2\pi+s, 3\pi-s, \ldots$ Leibniz's name. Also the *cosine line* up to a $\pi a/2$ shift. Drawn as figure 104.

**Sources**: chapter21.pdf §520, figures103-105.pdf (figure 104).

**Last updated**: 2026-05-12

---

## The equation (§520)

Working in a *unit* circle (so arcs are dimensionless angles), the **sine line** has

$$\frac{y}{a} = \arcsin\frac{x}{c},$$

i.e. $y$ is proportional to the arc whose sine is $x/c$. Since for any sine value $\sin\phi = x/c$ there are infinitely many arcs (differing by $2\pi$ or by $\pi - 2\phi$), the ordinate $y$ is an **infinite-valued function**:

$$\frac{y}{a} \in \{s, \pi-s, 2\pi+s, 3\pi-s, 4\pi+s, 5\pi-s, \ldots\} \cup \{-\pi-s, -2\pi+s, -3\pi-s, \ldots\}$$

where $s$ is the *shortest* arc with sine $x/c$. This is the defining feature: not only does the ordinate take infinitely many values, but *every* line through the curve cuts it in infinitely many points. Algebraic curves can never do this, because line-curve intersection is bounded by the curve's order ([[line-curve-intersection-bound]]).

## The figure (§520, figure 104)

Take $CAB$ as the axis with $A$ as origin (figure 104 has it vertical, but it could be either). At $x = 0$:

$$y \in \{0, \pi a, 2\pi a, 3\pi a, \ldots\} \cup \{-\pi a, -2\pi a, -3\pi a, \ldots\}.$$

These are the labeled points $A, A^1, A^2, A^{-1}, A^{-2}, \ldots$ on the axis. At $x = AP$:

$$PM^1 = as, \quad PM^2 = a(\pi - s), \quad PM^3 = a(2\pi + s), \quad \ldots$$

— the labeled points $M^1, M^2, M^3, \ldots$ on the vertical through $P$.

The curve consists of infinitely many **identical pieces** $AE^1A^1, A^1F^1A^2, A^2E^2A^3, \ldots$, each spanning a height of $\pi a$. Two distinguished parallel lines $BC$ and a mirror, passing through $E$ and $F$ at distances $AC = AB = c$, are **diameters** (the curve is symmetric across each). The intervals $E^1E^2, E^2E^3, E^1E^{-1}, \ldots$ all equal $2a\pi$, as do the intervals $F^1F^2, F^1F^{-1}, \ldots$

> Leibniz called this curve the **sine line**, because it can be easily used to find the sine of any arc. (source: chapter21.pdf, §520)

## Sine vs cosine

Setting $y/a = \pi/2 - z/a$ in $y/a = \arcsin(x/c)$ gives $z/a = \arccos(x/c)$, so the *same* curve, with axis shifted by $\pi a/2$, is the **cosine line**. The two are coordinate translates of each other.

## Place in the chapter

The sine line is the simplest case of "transcendental requires circular arcs". The later §521 [[tangent-and-secant-lines]] ($y = \arctan x$ and $y = \arcsec x$) and §§521–522 [[cycloid]] are richer examples, and §525 [[arccos-log-curve]] mixes logarithms and arcs.

## Figures

<!-- figures: auto-embedded -->

![Figures 103–105](figures/figures103-105.png)
*Figures 103–105*

## Related pages

- [[chapter-21-on-transcendental-curves]]
- [[transcendental-curves]]
- [[tangent-and-secant-lines]] — same genus, different inverse trig function.
- [[cycloid]] — distinguished member of the circular-arc genus.
- [[logarithmic-curve]] — analogous "simplest" curve of the logarithmic genus.
- [[line-curve-intersection-bound]] — the algebraic bound that this curve definitively violates.
