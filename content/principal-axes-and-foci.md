# Principal Axes, Foci, and the Latus Rectum

**Summary**: Among the infinitely many [[conjugate-diameters|conjugate-diameter]] pairs of a conic, exactly one is *orthogonal* — the **principal diameters** or **principal axes** (§§125–126). With them as coordinate axes the equation reduces to $y^2 = b^2 - \frac{b^2}{a^2}x^2$, equivalently $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$, where $a, b$ are the principal semidiameters; when $a = b$ the curve is a **circle** (§127). On the principal (transverse) axis there exist two distinguished points $D$ at distance $\sqrt{a^2 - b^2}$ from the center such that the distance $DM$ from $D$ to any point $M$ on the curve is rationally expressible in $x$ — the **foci** or **navels** (§§128–129). The ordinate at the focus, $DG = b^2/a$, is the **semilatus rectum**, doubled to give the **latus rectum** (parameter). The focal-polar equation
$$DM = \frac{cd}{d - (d - c)\cos v}$$
(with $d$ = focus-to-vertex distance, $c$ = semilatus rectum, $v$ = angle from the transverse axis) is the form Newton uses for orbital mechanics (§130).

**Sources**: chapter5.pdf §§125–130, figures26-29.pdf (figure 29)

**Last updated**: 2026-04-25

---

## Existence of an orthogonal conjugate pair (§125, figure 27)

Take any conjugate pair $CG, CE$ at angle $\angle GCE = q$. We seek a conjugate pair $CM, CK$ that meets at a *right angle* — i.e., $\angle MCK = 90°$. Setting $\angle GCM = p$, $\angle ECK = \pi$ (Euler's notation), the orthogonality condition $q + \pi - p = 90°$ gives $\sin\pi = \cos(q - p)$ and $\sin(q + \pi) = \cos p$.

From [[conjugate-diameters]] §119:
$$\frac{CE^2}{CG^2} = \frac{\sin p\,\sin(q + \pi)}{\sin\pi\,\sin(q - p)} = \frac{\sin p\,\cos p}{\cos(q-p)\,\sin(q - p)} = \frac{\sin 2p}{\sin 2(q - p)}.$$

Using $\sin 2(q - p) = \sin 2q \cos 2p - \cos 2q \sin 2p$, and rearranging:
$$\cot 2p = \cot 2q + \frac{CG^2}{CE^2 \sin 2q}.$$

This is one equation in one unknown $p$; for any conjugate pair $(CG, CE)$ at any angle $q$, it has a solution. So the orthogonal conjugate pair exists.

Furthermore the formula
$$\tan p = \tan q - \frac{CG^2}{CM^2}\tan q$$
combined with $CM^2 + CK^2 = CG^2 + CE^2$ (from §119) and $CK \cdot CM = CG \cdot CE \sin q$ (the equal-parallelogram theorem of §117), gives explicit lengths:
$$CM + CK = \sqrt{CG^2 + 2\,CG \cdot CE \sin q + CE^2},\qquad CM - CK = \sqrt{CG^2 - 2\,CG\cdot CE \sin q + CE^2}.$$

> It follows that the two conjugate diameters are indeed orthogonal. (source: chapter5.pdf, §125)

That is, given any conjugate pair, one can compute the unique pair that is also orthogonal.

## Naming and the equation $y^2 = b^2 - (b^2/a^2)x^2$ (§126, figure 29)

> Let $CA$ and $CE$ be two orthogonal semidiameters of a conic section, as in figure 29. These are usually called the **PRINCIPAL DIAMETERS**, and they meet at the center in a right angle. (source: chapter5.pdf, §126)

Take them as the coordinate axes, with $CP = x$, $PM = y$. The center-form equation $y^2 = \alpha - \beta x^2$ (from [[center-of-conic]] §110) specializes to: at $x = 0$, $y = \pm\sqrt{\alpha}$, so $\sqrt{\alpha} = CE = b$, giving $\alpha = b^2$; and at $y = 0$, $\beta x^2 = b^2$ gives $x = \pm\sqrt{b^2/\beta}$, so $\sqrt{b^2/\beta} = CA = a$, giving $\beta = b^2/a^2$.

$$\boxed{y^2 = b^2 - \frac{b^2}{a^2}\,x^2}\quad\Longleftrightarrow\quad \frac{x^2}{a^2} + \frac{y^2}{b^2} = 1\;\;(\text{ellipse case, }\beta > 0).$$

Symmetry: the equation is unchanged under $x \to -x$ and $y \to -y$, so the conic has four congruent quadrants — symmetric across each principal axis.

## Circle as a special case (§127)

> If $b = a$, or $CE = Ca$, then $CM = \sqrt{b^2} = b = a$. In this case all straight lines which join the center to the curve are equal to each other. This is the property of a circle. (source: chapter5.pdf, §127)

When the two principal semidiameters are equal, every diameter is its own conjugate, every diameter is principal, and every radius equals $a$. The equation collapses to $x^2 + y^2 = a^2$ — the circle.

So a circle is a conic for which **the center-form equation in any coordinate frame has $\alpha = \beta \cdot a^2$ with the same constant**, i.e., its conjugate pairs are all equal-length and orthogonal — collapsed.

## Foci (navels) and the rationality miracle (§128)

For $b \neq a$, the distance from the center to a point $M$ on the curve, $CM = \sqrt{x^2 + y^2} = \sqrt{x^2 + b^2 - (b^2/a^2)x^2}$, is *not* rational in $x$ in general — the radical does not simplify.

But there is a translation that makes it work. Pick a point $D$ on the principal axis at distance $f$ from the center (with sign). The distance from $D$ to $M$ is
$$DM^2 = (CD - CP)^2 + PM^2 = (f - x)^2 + b^2 - \frac{b^2}{a^2}x^2 = f^2 + b^2 - 2fx + \frac{a^2 - b^2}{a^2}x^2.$$

For this to be a perfect square in $x$ (to make $DM$ rational), we need
$$\left(\frac{\sqrt{a^2 - b^2}}{a}\,x - f\right)^2 = \frac{a^2 - b^2}{a^2}x^2 - \frac{2f\sqrt{a^2 - b^2}}{a}\,x + f^2,$$
which matches if $f^2 = (a^2 - b^2)(b^2 + f^2)/a^2$, simplifying to $f^2(a^2 - (a^2 - b^2)) = (a^2 - b^2)b^2$, i.e., $f^2 b^2 = (a^2 - b^2)b^2$, so
$$f = \pm\sqrt{a^2 - b^2}.$$

Two such points exist on the principal axis, at distance $\sqrt{a^2 - b^2}$ from the center. From either of them, $DM$ is rational in $x$:
$$DM = a - \frac{x\sqrt{a^2 - b^2}}{a} = AC - \frac{CD \cdot CP}{AC}.$$

## The vertices, latus rectum, semiparameter (§129)

> Due to the special properties which these points $D$ possess, these points on the principal diameter are worthy of the most careful attention. They have many other outstanding properties and for this reason they have been given particular names. They are called either the **FOCI** or the **NAVELS** of the conic section. (source: chapter5.pdf, §129)

Names introduced in §129:
- The principal diameter $a$ on which the foci lie is the **principal** or **transverse axis**.
- The orthogonal principal diameter $b$ is the **conjugate axis**.
- The chord through a focus perpendicular to the transverse axis has length $2 \cdot DG = 2 b^2/a$. This is called the **parameter** or **latus rectum**.
- $DG = b^2/a$ — half this chord — is the **semilatus rectum** or **semiparameter**.
- The conjugate semiaxis $b$ is the *geometric mean* of the semiparameter $DG = b^2/a$ and the transverse semiaxis $a$:
$$b = \sqrt{a \cdot (b^2/a)} = \sqrt{a \cdot DG}.$$
- The endpoints of the transverse axis on the curve are the **vertices**. The tangent at a vertex is perpendicular to the principal axis (a corollary of the §111 tangent-at-diameter-endpoint rule, applied to orthogonal conjugates).

When $CP = CD = \sqrt{a^2 - b^2}$, the formula $DM = a - CD \cdot CP / AC$ gives
$$DG = a - \frac{(a^2 - b^2)}{a} = \frac{b^2}{a}.$$

## The focal polar equation (§130)

Take the focus $D$ as origin and the principal axis as the polar axis. With $AD = d$ = focus-to-nearest-vertex distance, $DG = c$ = semilatus rectum, then $a = d^2/(2d - c)$ and $b = d\sqrt{c/(2d-c)}$ — the conic is determined by $(d, c)$.

Setting $DP = t$, the formula from §128 in terms of $t$ becomes
$$DM = c + \frac{(c-d)\,t}{d}.$$

If now $\angle ADM = v$ (angle from the principal axis to the focal radius), then $t/DM = -\cos v$, so
$$d \cdot DM = cd + (d - c)\,DM\,\cos v,$$
$$\boxed{DM = \frac{cd}{d - (d - c)\cos v}.}$$

This is the conic in **focal polar form**. Expanding:
- Ellipse ($d > c$, equivalently $a > b$ → bounded curve): $d - c > 0$ and $\cos v$ varies in $[-1, 1]$ — denominator always positive — $DM$ bounded.
- Parabola ($d = c$, the focus-to-vertex distance equals the semilatus rectum): denominator becomes $d$ — $DM = c$ — a circle? No, the limiting case where the constant term $cd$ swamps, but actually here the formula degenerates and one returns to a different parametrization. (Chapter 7 will address the parabolic case separately.)
- Hyperbola ($d < c$): $d - c < 0$ — the denominator can vanish at $\cos v = d/(d-c)$, which is where the curve recedes to infinity along the asymptote.

> $\cos v = \frac{d(DM - DG)}{(d - c)DM}$. (source: chapter5.pdf, §130)

This is the equation that — almost word-for-word — appears in Newton's *Principia* as the description of an orbit. With $D$ as the gravitating body's location, $v$ as the *true anomaly*, and the ratio $(d-c)/d$ acting as the *eccentricity*, this is the orbit equation of Keplerian dynamics.

## Why exactly two foci

The condition $f^2 = a^2 - b^2$ has two solutions $f = \pm\sqrt{a^2 - b^2}$, one on each side of the center along the transverse axis. Both produce rational $DM$ in $x$. The conic is symmetric about the conjugate axis (because the equation is even in $x$), so the two foci play symmetric roles — geometric reflections of each other.

When $a = b$ (circle), $\sqrt{a^2 - b^2} = 0$ — both foci coincide with the center. This is consistent: in the circle, $CM$ itself is rational in $x$ (in fact constant), so the center *is* the focus.

When $a < b$ (ellipse oriented differently — but Euler defines $a$ as the *transverse* semiaxis, by convention the longer one for ellipses), the formula does not produce real foci on this axis; the foci lie on the *other* axis instead, with $\sqrt{b^2 - a^2}$.

## Summary of intrinsic invariants

By the end of chapter 5, Euler has assembled the full invariant data of a (centered) conic, all derivable from the equation alone:

- **Center** ([[center-of-conic]]) — a single point through which all diameters pass.
- **Conjugate pairs** ([[conjugate-diameters]]) — infinitely many; each generates a parallelogram of fixed area $fg \sin q = ab$ and conjugate-sum-of-squares $f^2 + g^2 = a^2 + b^2$.
- **Principal axes** — the unique orthogonal conjugate pair; lengths $2a$ and $2b$.
- **Foci** — two distinguished points on the principal axis at distance $\sqrt{a^2 - b^2}$ from the center.
- **Semiparameter / latus rectum** — $b^2/a$ at each focus.
- **Eccentricity** (implicit in §130) — $(d - c)/d = \sqrt{a^2 - b^2}/a$.
- **Focal polar equation** — $DM = cd/(d - (d-c)\cos v)$, the form Newton uses.

## What chapter 6 will do with these

Chapter 6 splits the case-analysis by the discriminant $\epsilon^2 - 4\delta\zeta$ of the original general equation, which (after going to center coordinates) reduces to the sign of $\beta$ in $y^2 = b^2 - \beta x^2$:
- $\beta > 0$: ellipse (closed; both real principal semidiameters; foci on the longer principal axis).
- $\beta = 0$: parabola (no center; the analysis above degenerates; chapter 7 will rebuild).
- $\beta < 0$: hyperbola (axis-semidiameter imaginary; two branches; foci between the branches).

The principal-axes / focus / latus-rectum framework of §§125–130 carries over to ellipse and hyperbola unchanged; the parabola is the limiting case where the center recedes to infinity.

## Figures

<!-- figures: auto-embedded -->

![Figures 26–29](figures/figures26-29.png)
*Figures 26–29*

## Related pages

- [[chapter-5-on-second-order-lines]]
- [[conjugate-diameters]] — the orthogonal pair is one conjugate pair among many; existence in §125 follows from the conjugate-pair calculus
- [[center-of-conic]] — the center is the origin of the principal-axis frame
- [[chord-rectangle-property]] — the rectangle ratio at the principal axes becomes $b^2/a^2$
- [[tangent-properties-conic]] — Newton uses these focal/principal properties together with $AK \cdot BL = CE^2$ for the *Principia*
- [[diameter-of-conic]]
