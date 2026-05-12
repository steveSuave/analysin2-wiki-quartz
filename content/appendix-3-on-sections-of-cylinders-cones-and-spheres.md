# Appendix Chapter 3 — On Sections of Cylinders, Cones, and Spheres

**Summary**: Algebraic confirmation, surface by surface, of the classical Apollonian theorem that every plane section of a cone is a conic. Worked through for the three elementary quadric solids — cylinder, cone, sphere — using the [[oblique-plane-section-method]] of chapter 2 §§47–50. Climax is the §64 *Theorem*: for any plane $\phi$-inclined to the base of a cylinder, the product of the conjugate semiaxes of the elliptical section equals the product of the base semiaxes divided by $\cos\phi$. The cone gets the parabola/ellipse/hyperbola trichotomy by sign of $\cos^2\phi - m^2\sin^2\phi$, with the §74 subcontrary-circle condition. The sphere gives a circle in every section, radius $\sqrt{a^2 - f^2\sin^2\phi}$.

**Sources**: `raw/appendix3.pdf`, §§52–85. Figures 130–139 in `raw/figures128-130.pdf` and `raw/figures131-132.pdf`, `raw/figures133-134.pdf`, `raw/figures135-137.pdf`, `raw/figures138-141.pdf`.

**Last updated**: 2026-05-12.

---

## §§52–67 — The cylinder

Right vs scalene cylinders (§52, Euclid's distinction). Equation of an elliptical-base cylinder with axis $CD$ perpendicular to the base $AEBF$ (figure 130):
$$
a^2 c^2 = a^2 y^2 + c^2 x^2.
$$
The variable $z$ is absent — confirming the chapter 2 §31 / §33 cylindrical-surface property.

Sections by planes parallel to base = base ellipse (or circle); sections parallel to the axis = pair of parallel lines or empty (§54); section by a plane $\phi$-inclined whose base intersection is parallel to one conjugate axis = ellipse with semiaxes $a/\cos\phi$ and $c$ (§§55–56). **Subcontrary-section circle** when $\cos\phi = a/c$ — the deeper reason for "scalene cylinder" (§57).

The §§58–63 derivation handles a general oblique section; the calculation is heavy but the climax is one beautiful identity.

### §64 — Theorem

> If any cylinder is cut by any plane, then the product of the principal axes of the section is to the product of the principal axes of the base of the cylinder as $1$ is to the cosine of the angle made by the plane of the section with the plane of the base.

In symbols, $aD \cdot eD = ac/\cos\phi$. All inscribed parallelograms on conjugate axes therefore preserve area to the base ellipse in the same ratio. See [[cylinder-sections]].

## §§68–80 — The cone

Cone with vertex at origin, axis perpendicular to base $aebf$ in the table top (figure 134):
$$
m^2 n^2 z^2 = m^2 y^2 + n^2 x^2.
$$
The equation is **homogeneous in $x, y, z$** — confirming the chapter 2 §34 conical-surface property.

Sections perpendicular to the axis are ellipses (§69) — base for the trichotomy of all other sections. Sections perpendicular to one of the base axes are **hyperbolas** (§§69–71); the asymptote angle is computable. The general oblique section (§§72–80, figures 134–137) is the heart of the chapter:
- $(\cos\phi)^2 - m^2(\sin\phi)^2 > 0$ → **ellipse** (§74), with subcontrary-circle when $\sin\phi = \sqrt{n^2 - m^2}/(n\sqrt{1 + m^2})$;
- $(\cos\phi)^2 - m^2(\sin\phi)^2 = 0$, i.e. $\tan\phi = 1/m$ → **parabola** (§73);
- $(\cos\phi)^2 - m^2(\sin\phi)^2 < 0$ → **hyperbola** (§75), with equilateral case computed.

This is the algebraic Apollonius. See [[cone-sections]].

## §§81–85 — The sphere and the general method

Sphere $x^2 + y^2 + z^2 = a^2$ has all three principal-plane sections as great circles (§28 already). For an arbitrary cutting plane at perpendicular distance $f$ from the center and inclination $\phi$ (figure 138), the section equation is
$$
(u - f\cos\phi)^2 + t^2 = a^2 - f^2(\sin\phi)^2 ,
$$
a circle of radius $\sqrt{a^2 - f^2(\sin\phi)^2}$ centered at the foot of the perpendicular from $C$ (§§82–83). Every plane section of a sphere is a circle.

§§84–85 close the appendix by re-deriving the general oblique-section method of §§47–50 with explicit attention to figure 139 — the universal algorithm: given any solid $F(x, y, z) = 0$ and any plane $(f, \theta, \phi)$, substitute
$$
x = f + t\cos\theta - u\sin\theta\cos\phi,\quad y = t\sin\theta + u\cos\theta\cos\phi,\quad z = u\sin\phi
$$
(rephrased in this chapter's conventions) to obtain the section equation $G(t, u) = 0$. See [[sphere-sections]].

## Cross-references

- All three sections relate back to Book II's plane-conic chapters [[chapter-5-on-second-order-lines]], [[chapter-6-on-the-subdivision-of-second-order-lines-into-genera]] — chapter 6's $\gamma$-sign trichotomy and the §74 subcontrary-circle condition here are two faces of the same Apollonian classification.
- The §51 universal-quadric-section theorem of [[appendix-2-on-the-intersection-of-a-surface-and-an-arbitrary-plane]] is verified case by case here.
- The general algorithm (§§84–85) repeats [[oblique-plane-section-method]].

## Figures

<!-- figures: auto-embedded -->

![Figures 128–130](figures/figures128-130.png)
*Figures 128–130*

![Figures 131–132](figures/figures131-132.png)
*Figures 131–132*

![Figures 133–134](figures/figures133-134.png)
*Figures 133–134*

![Figures 135–137](figures/figures135-137.png)
*Figures 135–137*

![Figures 138–141](figures/figures138-141.png)
*Figures 138–141*

## Related pages

- [[cylinder-sections]]
- [[cone-sections]]
- [[sphere-sections]]
- [[appendix-2-on-the-intersection-of-a-surface-and-an-arbitrary-plane]]
- [[general-quadric-surface]]
- [[appendix-1-on-the-surfaces-of-solids]]
