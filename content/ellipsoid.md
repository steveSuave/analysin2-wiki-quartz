# Ellipsoid

**Summary**: §§116–118 of the Appendix on Surfaces. **Genus 1** of second-order surfaces — the only bounded genus. Canonical equation $Ap^2 + Bq^2 + Cr^2 = a^2$ with all three coefficients positive (figure 143). Three principal sections are ellipses with semiaxes $CA = a/\sqrt{A}, CB = a/\sqrt{B}, CD = a/\sqrt{C}$; once these three are known the surface is determined. Three species: **sphere** ($A = B = C$, all sections circles), **spheroid** prolate or oblate ($A = B$ or two coefficients equal, one principal section a circle), and the general **triaxial ellipsoid** (all three coefficients distinct).

**Sources**: `raw/appendix5.pdf`, §§116–118. Figure 143 in `raw/figures142-144.pdf`.

**Last updated**: 2026-05-12.

---

## §116 — Canonical equation and three principal sections

$$
Ap^2 + Bq^2 + Cr^2 = a^2, \qquad A, B, C > 0.
$$
The center $C$ sits at the origin of $(p, q, r)$; $CA, CB, CD$ are the three principal axes along which $p, q, r$ are measured.

Setting one variable to zero gives the three principal sections (in figure 143):

- $r = 0$: section $ABab$ is an ellipse $Ap^2 + Bq^2 = a^2$ with semiaxes $a/\sqrt{A}, a/\sqrt{B}$.
- $q = 0$: section $ADa$ is an ellipse $Ap^2 + Cr^2 = a^2$ with semiaxes $a/\sqrt{A}, a/\sqrt{C}$.
- $p = 0$: section $BDb$ is an ellipse $Bq^2 + Cr^2 = a^2$ with semiaxes $a/\sqrt{B}, a/\sqrt{C}$.

> When we know these three principal sections, or even their semiaxes ..., the nature of this solid is determined and known. This first genus of surfaces of the second order is usually called an ellipsoid, since the three principal sections are ellipses. (source: appendix5.pdf, §117)

## §117 — Three pairwise-perpendicular diametral planes

The three coordinate planes — that is, the planes $ABab$, $ADa$, $BDb$ — are **mutually perpendicular diametral planes** through the center. Each bisects the solid into two congruent halves: replacing $p \to -p$, $q \to -q$, or $r \to -r$ leaves the equation invariant. Compare [[diametral-plane]] for the parity calculus and [[quadric-canonical-form]] for the general statement.

## §118 — Three species

Three sub-cases of genus 1, classified by which axes coincide:

| Species | Condition | Equation | Sections |
|---|---|---|---|
| **Sphere** | $A = B = C$ | $p^2 + q^2 + r^2 = a^2$ | all three are circles |
| **Spheroid** | two coefficients equal | $Ap^2 + B(q^2 + r^2) = a^2$ | one section is a circle |
| **Triaxial ellipsoid** | all coefficients distinct | as in §116 | all three sections are ellipses, no two congruent |

Within the spheroid species, **prolate** means the unique axis is longer than the other two ($A < B$, i.e., football-shaped); **oblate** means it is shorter ($A > B$, i.e., M&M-shaped).

> The third species consists of those solids in which the three coefficients are all unequal, and so these retain the general name of *ellipsoids*. (source: appendix5.pdf, §118)

## Cross-references

- The **only** bounded genus of second-order surfaces. See [[bounded-quadric-criterion]] for the necessary-and-sufficient conditions.
- 3D analogue of the [[ellipse]] from Book II Chapter 6. Where the ellipse has two principal axes, the ellipsoid has three; where the ellipse has the sum-of-squares law $p^2 + q^2 = a^2 + b^2$ for conjugate diameters, the ellipsoid extends this to a sum-of-squares law in three conjugate directions.
- The spheroid species are the [[surfaces-of-revolution]] obtained by rotating an ellipse about its major (prolate) or minor (oblate) axis.
- The sphere is the limit of the spheroid as the eccentricity vanishes. It is also the limit of the ellipsoid as $a$ and $b$ approach $c$ — and the only second-order surface where every plane section is the simplest conic (a circle).

## Figures

<!-- figures: auto-embedded -->

![Figures 142–144](figures/figures142-144.png)
*Figures 142–144*

## Related pages

- [[appendix-5-on-second-order-surfaces]]
- [[quadric-canonical-form]]
- [[bounded-quadric-criterion]]
- [[ellipse]]
- [[surfaces-of-revolution]]
- [[sphere-sections]]
- [[diametral-plane]]
- [[elliptic-and-hyperbolic-hyperboloids]]
