# Chapter 6: On the Subdivision of Second Order Lines into Genera

**Summary**: Having established in [[chapter-5-on-second-order-lines]] every property that all conics share, Euler now splits them into three genera by the sign of the leading coefficient $\gamma$ in the orthogonal-diameter form $y^2 = \alpha + \beta x + \gamma x^2$: **hyperbola** ($\gamma > 0$, four infinite branches), **ellipse** ($\gamma < 0$, bounded), **parabola** ($\gamma = 0$, two infinite branches). Each genus is then developed in turn — ellipse around the central form $y^2 = (b^2/a^2)(a^2 - x^2)$, parabola as the limit case $y^2 = 2cx$, hyperbola as the ellipse with $b^2 \to -b^2$, and the asymptotes of the hyperbola as tangents at infinity, leading to the asymptote-coordinate equation $xy = h^2$. Throughout, every property of one species is read off as the analogue or limit of properties of another, making the chapter a unified treatment rather than three independent treatises.

**Sources**: chapter6.pdf, figures30-32.pdf, figures33-34.pdf

**Last updated**: 2026-04-26

---

## Why this chapter

[[chapter-5-on-second-order-lines]] derived from the general equation $\alpha + \beta x + \gamma y + \delta x^2 + \epsilon xy + \zeta y^2 = 0$ everything that is *common* to second-order lines: diameter, centre, conjugate diameters, tangent rectangles, principal axes, foci, focal polar equation. But conics nevertheless differ in shape — bounded vs. unbounded, one piece vs. two, with or without asymptotes. Chapter 6 takes the next step: classify them into species and study what is *proper* to each.

The classification rests on a single invariant: **the number of branches that escape to infinity**. From the orthogonal-diameter form $y^2 = \alpha + \beta x + \gamma x^2$, the dominant term as $|x| \to \infty$ is $\gamma x^2$, so the sign of $\gamma$ controls the count:

| Sign of $\gamma$ | Genus | Branches at $\infty$ |
|---|---|---|
| $\gamma > 0$ | Hyperbola | 4 |
| $\gamma = 0$ | Parabola | 2 |
| $\gamma < 0$ | Ellipse | 0 |

[[classification-of-conics]] develops this in detail.

## Structure of the chapter

**§§131-137** — the trichotomy. [[classification-of-conics]].
- §131-132: the orthogonal-diameter form $y^2 = \alpha + \beta x + \gamma x^2$.
- §133: not every change in $\alpha, \beta, \gamma$ produces a change in genus or species — translation and magnification leave shape invariant.
- §134: $\gamma > 0$ → four infinite branches → **hyperbola**.
- §135: $\gamma < 0$ → curve fully bounded → **ellipse**.
- §136: $\gamma = 0$ → two infinite branches → **parabola** (the boundary case).
- §137: summary; rest of chapter studies each genus in turn.

**§§138-147** — the ellipse. [[ellipse]].
- §138 (figure 31): centre as origin, canonical equation $y^2 = (b^2/a^2)(a^2 - x^2)$ with $a > b$ for the major axis.
- §139: $a = b$ gives the circle; foci at $\sqrt{a^2 - b^2}$; semilatus rectum $b^2/a$.
- §140: $FM + GM = 2a$ (sum of focal distances = principal axis); pin-and-string drawing method.
- §141: tangent line, $CT = a^2/x$, $Ct = b^2/y$.
- §142: tangent makes equal angles with focal radii.
- §143: $CS = a$ where $CS \parallel GM$ meets the tangent.
- §144: $FS \cdot Gs = b^2$ on the focal perpendiculars to the tangent.
- §145: conjugate-diameter laws $p^2 + q^2 = a^2 + b^2$ and $pq\sin s = ab$.
- §146: orthogonal pair (principal axes) is the unique pair maximising $|p - q|$; equal-conjugate pair $p = q$ found explicitly.
- §147: vertex-origin form $y^2 = 2cx - \frac{c(2d - c)}{d^2}x^2$ with $c$ semilatus rectum and $d$ vertex-focus distance.

**§§148-152** — the parabola. [[parabola]].
- §148 (figure 32): set $2d = c$ in vertex form to get $y^2 = 2cx$. Focus at $AF = c/2$, semiparameter $c$.
- §149: parabola = ellipse with infinite semiaxis; all ellipse properties continue with $a = \infty$. Focal property $FM = AP + AF$.
- §150: tangent meets axis at $T$ with $AT = AP$; $a - x \to a$ as $a \to \infty$.
- §151: $MC \parallel $ axis, so every diameter of a parabola is parallel to the principal axis. Diameter form $pm^2 = 4FM \cdot Mp$ — each diameter has its own latus rectum $4FM$.
- §152: triangle $MFT$ isosceles ($FM = FT$); $FS = \sqrt{AF \cdot FM}$ (focal perpendicular = geometric mean); subnormal $PW$ constant.

**§§153-157** — the hyperbola. [[hyperbola]].
- §153 (figure 33): equation $y^2 = (b^2/a^2)(x^2 - a^2)$ with four branches $AI, Ai, BK, Bk$.
- §154: no real conjugate axis (centre off curve); imaginary semiaxis $bi$. Equation = ellipse equation with $b^2 \to -b^2$. Foci at $\sqrt{a^2 + b^2}$.
- §154-155: $GM - FM = 2a$ (difference of focal distances = principal axis).
- §155: tangent bisects $\angle FMG$ between focal radii.
- §156: $FS \cdot Gs = b^2$ on focal perpendiculars to tangent (same as ellipse).
- §157: $AV \cdot Bv = b^2$ on perpendiculars at vertices to tangent.

**§§158-165** — asymptotes of the hyperbola. [[asymptotes-of-hyperbola]].
- §158: tangent at infinity passes through centre with slope $\pm b/a$ — the asymptotes; defined as lines never meeting the curve but coinciding with it at infinity.
- §159: angle between asymptotes $\angle DCd = \arctan(2ab/(a^2 - b^2))$; right angle for **equilateral hyperbola** $a = b$.
- §160: chord parallel to conjugate axis: $Mm \cdot Mn = b^2$ — Apollonius's principal asymptotic property.
- §161 (figure 34): asymptote-coordinate equation $xy = h^2$ where $h^2 = (a^2 + b^2)/4$.
- §162: tangent bisected at the point of contact in asymptote coordinates; gives quick tangent construction $VY = CV$.
- §163: rectangle $QM \cdot QN$ on the curve-intercepts of any chord parallel to a fixed direction is constant.
- §164-165: same constant rectangle property holds for chords crossing both branches.

## Notable points

- **One algebraic invariant, three genera.** The trichotomy of conic sections — known since Apollonius — falls out of *one* algebraic fact: the sign of $\gamma$ in the principal-axis equation. Euler shows that nothing about cones, planes, or projection is needed to read off the genus from the equation. This is the analytic-geometric reduction of the classical synthetic classification.
- **Each species is derived from the others.** The chapter is structured so that the three genera are not three separate developments. The parabola (§§148-152) is the ellipse with $a = \infty$ — every parabola property is read off from the corresponding ellipse property by sending the major axis to infinity. The hyperbola (§§153-157) is the ellipse with $b^2 \to -b^2$ — every hyperbola property is read off from the corresponding ellipse property by this single sign change. The ellipse is the master.
- **Asymptotes are tangents at infinity.** §158 makes precise what an asymptote is: the limit of the tangent line as the point of contact recedes to infinity. This is the projective definition implicit in Euler's calculation $CT = a^2/x \to 0$ as $x \to \infty$. Modern projective geometry will eventually make this a theorem about the line at infinity.
- **Asymptote coordinates collapse two parameters to one.** In the principal-axis form the hyperbola needs $a$ and $b$. In the asymptote frame, $xy = h^2$ needs only $h^2 = (a^2 + b^2)/4$. This is the **simplest possible equation** for a hyperbola, paralleling $y^2 = 2cx$ for the parabola and the circle's $y^2 + x^2 = a^2$.
- **Apollonius in three lines.** The principal asymptotic property of the hyperbola — that the rectangle on the intercepts between curve and asymptote is constant — was the lengthy centerpiece of Apollonius's *Conics*. Euler derives it (§160) from the asymptote slope $b/a$ and the curve equation $y = b\sqrt{x^2 - a^2}/a$ in three lines of algebra. This is the chapter's most striking demonstration that analytic geometry has superseded the synthetic tradition.
- **The equilateral hyperbola pairs with the circle.** Both are the "round" species of their respective genera ($a = b$ in both cases); both have the simplest equations within their species ($y^2 + x^2 = a^2$, $xy = h^2$); and both have unique symmetries (rotational invariance for the circle, hyperbolic-rotation invariance $x \mapsto kx, y \mapsto y/k$ for the equilateral hyperbola).

## What this buys for the rest of Book II

- **Chapters 7-9** investigate parabolas, ellipses, and hyperbolas individually in much greater depth. The classification, vertex equation, and asymptote machinery established here are the starting points for those treatments.
- **Chapter 10 onwards** moves to higher-order curves; the methods used in chapter 6 — case-split by leading coefficient, derivation of one species as a limit of another, recognition of behavior at infinity as the classifying invariant — are the templates for the analogous treatments of cubic and higher curves.
- **The asymptote concept** introduced for the hyperbola in §158 will reappear for higher-order curves (especially in chapter 10's classification of cubic curves), where curves can have multiple asymptotes (parallel, oblique, or curved) and the asymptotic structure is one of the principal classifying tools.

## Figures

<!-- figures: auto-embedded -->

![Figures 30–32](figures/figures30-32.png)
*Figures 30–32*

![Figures 33–34](figures/figures33-34.png)
*Figures 33–34*

## Related pages

- [[classification-of-conics]]
- [[ellipse]]
- [[parabola]]
- [[hyperbola]]
- [[asymptotes-of-hyperbola]]
- [[chapter-5-on-second-order-lines]]
- [[principal-axes-and-foci]]
- [[conjugate-diameters]]
- [[diameter-of-conic]]
- [[chord-rectangle-property]]
- [[tangent-properties-conic]]
