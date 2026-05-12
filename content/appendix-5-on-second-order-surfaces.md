# Appendix Chapter 5 — On Second Order Surfaces

**Summary**: Classification of the surfaces $\alpha z^2 + \beta yz + \gamma xz + \delta y^2 + \epsilon xy + \zeta x^2 + \eta z + \theta y + \iota x + \kappa = 0$. The principal tool is the **asymptotic cone** — the homogeneous degree-2 part — whose factorization or non-factorization controls whether the surface is bounded, hyperbolic, or parabolic. Reduction by rotation + translation gives the canonical form $Ap^2 + Bq^2 + Cr^2 + K = 0$ (§§113–115). Six genera, each with figure: **ellipsoid** (genus 1, figure 143), **elliptic hyperboloid** circumscribing its cone (genus 2, figure 144), **hyperbolic hyperboloid** inscribed in its cone (genus 3, figure 145), **elliptic paraboloid** (genus 4, figure 146), **parabolic hyperboloid** with two asymptotic planes (genus 5, figure 147), **parabolic cylinder** (genus 6, with parallel-planes quasi-species). Closing §§127–130: read the genus directly off the original equation's six second-degree terms; brief preview of third-order surfaces.

**Sources**: `raw/appendix5.pdf`, §§101–130. Figures 143, 144 in `raw/figures142-144.pdf`. Figures 145, 146, 147 in `raw/figures145-147.pdf`.

**Last updated**: 2026-05-12.

---

## §§101–104 — The general equation, two main classes, and the part going to infinity

> No matter what three coordinates may be chosen, the equation always has this form. (source: appendix5.pdf, §102)

Surfaces split into **bounded** and **going-to-infinity** classes (§103) — no odd-order surface is bounded, since any plane section of an odd-order surface is odd-order and hence unbounded. To capture the infinite part, set $z = \infty$: the linear and constant terms $\eta z, \theta y, \iota x, \kappa$ are negligible relative to the degree-2 terms, leaving (§104) the **homogeneous part**
$$
\alpha z^2 + \beta yz + \gamma xz + \delta y^2 + \epsilon xy + \zeta x^2 = 0.
$$

## §§105–107 — The asymptotic cone

Solving §105's homogeneous equation for $z$:
$$
z = \frac{-\beta y - \gamma x \pm \sqrt{(\beta^2 - 4\alpha\delta) y^2 + (2\beta\gamma - 4\alpha\epsilon) xy + (\gamma^2 - 4\alpha\zeta) x^2}}{\alpha}.
$$
This is a **cone with vertex at the origin** — the surface's behaviour at infinity is congruent with this cone's. Whether the cone is real or complex distinguishes the bounded class from the unbounded one. See [[asymptotic-cone]].

## §§108–110 — Bounded criterion

For the asymptotic cone to be reduced to a single point (real solutions only at the vertex):
$$
4\alpha\zeta > \gamma^2, \quad 4\alpha\delta > \beta^2, \quad 4\delta\zeta > \epsilon^2,
$$
and additionally
$$
\alpha\epsilon^2 + \delta\gamma^2 + \zeta\beta^2 < \beta\gamma\epsilon + 4\alpha\delta\zeta.
$$
A surface satisfying all four is **bounded** — Genus 1, the ellipsoid family (the sphere $x^2 + y^2 + z^2 = a^2$ trivially satisfies them with $\beta = \gamma = \epsilon = 0$). See [[bounded-quadric-criterion]].

## §§111–112 — Three genera going to infinity

When the asymptotic cone is real, it factors as the product of two real lines through the origin (the "linear-factor" case §112) iff
$$
\alpha\epsilon^2 + \delta\gamma^2 + \zeta\beta^2 = \beta\gamma\epsilon + 4\alpha\delta\zeta.
$$
This is the **intermediate case** — between bounded and inscribed-in-cone. The two linear factors can be real (genus 5), complex (genus 4), or coincident (genus 6). So altogether: bounded (1), inscribed in real cone (3), circumscribing real cone (2), two real asymptotic planes (5), two complex asymptotic planes (4), one double asymptotic plane (6). Five-plus-one = six genera.

## §§113–115 — Canonical reduction

Apply [[change-of-coordinates-3d]] (§92) with three angles to kill the three cross-terms $pq, pr, qr$, giving $Ap^2 + Bq^2 + Cr^2 + Gp + Hq + Ir + K = 0$. A translation then kills the linear terms (if all of $A, B, C$ are nonzero), leaving the **canonical form**
$$
Ap^2 + Bq^2 + Cr^2 + K = 0,
$$
with **three mutually perpendicular diametral planes** through the center $C$ (§115). The center can lie at infinity in degenerate cases (paraboloids and cylinders). See [[quadric-canonical-form]].

## §§116–118 — Genus 1: ellipsoid (figure 143)

$Ap^2 + Bq^2 + Cr^2 = a^2$, all three coefficients positive. Three principal sections are ellipses with semiaxes $a/\sqrt{A}, a/\sqrt{B}, a/\sqrt{C}$ — call them $CA, CB, CD$. Three species:

- **Sphere** ($A = B = C$, sections are circles): $p^2 + q^2 + r^2 = a^2$
- **Spheroid** (two coefficients equal): **prolate** ($AC > BC$) or **oblate** ($AC < BC$)
- **Triaxial ellipsoid** (all coefficients distinct): the general member

See [[ellipsoid]].

## §§119–122 — Genera 2 and 3: hyperboloids (figures 144, 145)

**Genus 2** — one negative coefficient: $Ap^2 + Bq^2 - Cr^2 = a^2$ (figure 144). One principal section ($r = 0$) is an ellipse $ABab$; the other two are hyperbolas with conjugate semiaxis $a/\sqrt{C}$. Surface is unbounded along both branches of the hyperbola, **circumscribes its asymptotic cone** $Ap^2 + Bq^2 - Cr^2 = 0$. Species: cone ($a = 0$, both genera collapse together); round ($A = B$); general.

**Genus 3** — two negative coefficients: $Ap^2 - Bq^2 - Cr^2 = a^2$ (figure 145). Two principal sections are hyperbolas with transverse semiaxis $a/\sqrt{A}$; third section is complex (i.e., empty in real coordinates). Surface lies **inscribed inside its asymptotic cone**.

See [[elliptic-and-hyperbolic-hyperboloids]].

## §§123–125 — Genera 4 and 5: paraboloids (figures 146, 147)

When $C = 0$ in the canonical form, the translation kills $G, H, K$ but leaves $Ir$, giving $Ap^2 + Bq^2 = ar$.

**Genus 4** — both $A, B > 0$ (figure 146): elliptic paraboloid $Ap^2 + Bq^2 = ar$. Sections perpendicular to the axis $AD$ are ellipses; sections containing it are parabolas. Species: parabolic cone ($A = B$, round); elliptic cylinder ($a = 0$, $Ap^2 + Bq^2 = b^2$).

**Genus 5** — opposite signs (figure 147): parabolic hyperboloid $Ap^2 - Bq^2 = ar$. Principal section $r = 0$ is two straight lines $Ee, Ff$; the two perpendicular planes through these lines are **asymptotic planes**. Other principal sections are parabolas. Species: hyperbolic cylinder ($a = 0$); two asymptotic planes ($a = b = 0$).

See [[paraboloids-and-parabolic-hyperboloid]].

## §126 — Genus 6: parabolic cylinder (figure 147)

When two coefficients vanish: $Ap^2 = aq$ — a parabolic cylinder whose perpendicular sections are congruent parabolas. Special quasi-species $Ap^2 = b^2$ gives **two parallel planes**, analogous to how two parallel lines are a degenerate parabola in the conic classification. See [[parabolic-cylinder-quadric]].

## §§127–128 — Algorithm: read genus from the original equation

> We make our decision from the second degree terms. (source: appendix5.pdf, §127)

Given the full equation in $x, y, z$, look only at $\alpha z^2 + \beta yz + \gamma xz + \delta y^2 + \epsilon xy + \zeta x^2$:

| Test | Genus |
|---|---|
| $4\alpha\zeta > \gamma^2$, $4\alpha\delta > \beta^2$, $4\delta\zeta > \epsilon^2$, and $\alpha\epsilon^2 + \delta\gamma^2 + \zeta\beta^2 < \beta\gamma\epsilon + 4\alpha\delta\zeta$ | 1 (ellipsoid) |
| Some inequality fails, $\alpha\epsilon^2 + \delta\gamma^2 + \zeta\beta^2 \ne \beta\gamma\epsilon + 4\alpha\delta\zeta$ | 2 or 3 (hyperboloid: circumscribing or inscribed in cone) |
| $\alpha\epsilon^2 + \delta\gamma^2 + \zeta\beta^2 = \beta\gamma\epsilon + 4\alpha\delta\zeta$, two **complex** linear factors of the homogeneous part | 4 (elliptic paraboloid) |
| Same equality, two **real** linear factors | 5 (parabolic hyperboloid) |
| Same equality, **double** linear factor | 6 (parabolic cylinder) |

The §128 caveat: distinguishing genera 2 and 3 from a generic equation is harder, since either can morph into the other by perspective rearrangement; the canonical reduction (§§113–115) settles it. See [[quadric-classification-algorithm]].

## §§129–130 — Higher-order outlook

For a third-order surface, look at the third-degree terms $\alpha z^3 + \beta yz^2 + \gamma y^2 z + \delta z^2 z + \epsilon xz^2 + \zeta xyz + \cdots$. Either the expression factors into linear pieces (giving asymptotic planes) or it doesn't (giving a third-order asymptotic cone). Among third-order cones there is **much greater variety** than among second-order ones — there are right and scalene cones but the third-order family has many distinct types. **No third-order surface lies in a bounded region** — any odd-order surface has odd-order sections, which are themselves unbounded. See [[higher-order-surface-cones]].

## Cross-references

- The Genus-1 ↔ Genus-2 ↔ Genus-3 ↔ Genus-4/5 split is the 3D analogue of the [[classification-of-conics]] $\gamma \gtrless 0$ trichotomy (ellipse / parabola / hyperbola). Six genera correspond to the conic four (ellipse, parabola, hyperbola, two parallel lines as a quasi-parabola, two intersecting lines as a quasi-hyperbola) lifted to surfaces.
- Canonical reduction by rotation depends on [[change-of-coordinates-3d]] §92.
- Each genus's principal sections are conics — Genus 1 has three ellipses, Genus 4 has one ellipse + two parabolas, etc. — concretely realizing §51's [[general-quadric-surface]] theorem.

## Figures

<!-- figures: auto-embedded -->

![Figures 142–144](figures/figures142-144.png)
*Figures 142–144*

![Figures 145–147](figures/figures145-147.png)
*Figures 145–147*

## Related pages

- [[asymptotic-cone]]
- [[bounded-quadric-criterion]]
- [[quadric-canonical-form]]
- [[ellipsoid]]
- [[elliptic-and-hyperbolic-hyperboloids]]
- [[paraboloids-and-parabolic-hyperboloid]]
- [[parabolic-cylinder-quadric]]
- [[quadric-classification-algorithm]]
- [[higher-order-surface-cones]]
- [[appendix-4-on-the-change-of-coordinates]]
- [[appendix-6-on-the-intersection-of-two-surfaces]]
- [[general-quadric-surface]]
- [[classification-of-conics]]
