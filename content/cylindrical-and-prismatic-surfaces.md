# Cylindrical and Prismatic Surfaces

**Summary**: §§32–33 of the Appendix on Surfaces. The first surface genus produced by missing a variable. If $z$ is absent from the surface equation $F(x, y) = 0$, the equation describes a curve $BMD$ in the plane $APQ$ (figure 122) and the surface is swept out by translating a vertical line indefinitely along that curve. Circle base → right cylinder, ellipse base → scalene cylinder, polygon base → prism. Either of $x, y, z$ can be the missing variable; the genus name is **cylindrical** when $BMD$ is a curve, **prismatic** when it is a polygon.

**Sources**: `raw/appendix2.pdf`, §§32–33. Figure 122 in `raw/figures121-123.pdf`.

**Last updated**: 2026-05-12.

---

## §32 — Construction (figure 122)

If the surface equation contains no $z$, every plane $z = h$ cuts it in the same curve — by [[sections-by-coordinate-planes]] §31. So pick that constant base curve $BMD$ in the $APQ$ plane (figure 122). Now imagine the straight line perpendicular to $APQ$ at any point of $BMD$, extended indefinitely above and below; **slide that line along the curve**. The trace is the surface (source: appendix2.pdf, §32).

Special bases give familiar solids:
- $BMD$ a circle → right cylinder;
- $BMD$ an ellipse → (right) scalene cylinder;
- $BMD$ a finite straight-line broken-curve (polygon) → prism;
- $BMD$ a single straight line $\perp$ axis $AD$ → plane $\perp APQ$ (degenerate case).

## §33 — The genus and its name

The surfaces produced by this construction form a **single genus**. Euler calls them *cylindrical* (curve base) or *prismatic* (polygonal base). The base curve $BMD$ is called the **base** of the surface (source: appendix2.pdf, §33).

**Algebraic test** for membership: any one of $x, y, z$ is missing from the surface equation. The missing variable picks out which of the three coordinate axes plays the role of "axis of the cylinder."

The §31 condition that all sections by planes parallel to one principal plane be congruent characterizes precisely this genus — there is no broader genus with the same property.

## Worked instance: the elliptical cylinder

The §53 example in the next chapter uses an ellipse base $a^2 c^2 = a^2 y^2 + c^2 x^2$ in the $APQ$ plane and erects perpendiculars (axis along $z$). The resulting surface equation is
$$
a^2 c^2 = a^2 y^2 + c^2 x^2 ,
$$
with $z$ absent — an instance of the §32 construction. Sections parallel to the base are all congruent ellipses; sections parallel to the axis are pairs of parallel straight lines (or empty); sections oblique to the axis are larger ellipses with semiaxes $a/\cos\phi$ and $c$. See [[cylinder-sections]].

## Higher genus: variable scaling

Replacing the constant cross-section by one that **scales** with $z$ instead of staying fixed lifts cylinders to cones (§§34–38). The intermediate generalization $Z(z)^2 = $ (something in $x, y$) gives [[surfaces-of-revolution]] when the cross-section is forced to be a circle. So:

| Constraint on cross-sections | Genus |
| --- | --- |
| All congruent | Cylindrical / prismatic (§§32–33) |
| All similar, scaling linearly | Conical / pyramidal (§§34–36) |
| All similar, scaling by $Z(z)$ | Generalized $Z(z)$ family (§§37–38) |
| All circles, centers on one axis | Turned solids (§39, [[surfaces-of-revolution]]) |

## Cross-references

- §31 single-variable absence → congruent parallel sections: [[sections-by-coordinate-planes]].
- Worked elliptical-cylinder section analysis: [[cylinder-sections]] (§§52–67).
- Conical generalization: [[conical-and-pyramidal-surfaces]] (§§34–38).
- Plane-curve analogue: a translate-along-a-line cylinder is the surface counterpart of a chord-translation [[infinite-copies-of-curve]] (Book II Chapter 18) — both produce one equation for an infinite family of congruent shapes.

## Figures

<!-- figures: auto-embedded -->

![Figures 121–123](figures/figures121-123.png)
*Figures 121–123*

## Related pages

- [[appendix-2-on-the-intersection-of-a-surface-and-an-arbitrary-plane]]
- [[sections-by-coordinate-planes]]
- [[conical-and-pyramidal-surfaces]]
- [[surfaces-of-revolution]]
- [[cylinder-sections]]
