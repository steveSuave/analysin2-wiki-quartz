# Three Rectilinear Asymptotes of a Third Order Line

**Summary**: When a cubic has three rectilinear asymptotes (case 2 of [[cubic-species-classification]]), the asymptotes share the principal cubic member with the curve, so the same sum-of-roots formula applies to both. For any chord cutting curve at $L, M, N$ and asymptotes at $F, G, H$, the curve-to-asymptote intervals satisfy $FL + GM = HN$ (§§248–249, figure 46) — two branches converge from one side, the third from the other; figure 47 (with all three on the same side) is therefore impossible (§250). The species $u = A/t^k$ rates of convergence interact with this rule: a single $u = A/t$ asymptote cannot coexist with two faster $u = A/t^2$ asymptotes (§§251–252), and similar exclusions extend to higher-order curves.

**Sources**: `raw/chapter10.pdf` (§§248–252); figures 46, 47 in `raw/figures44-46.pdf` and `raw/figures47-50.pdf`.

**Last updated**: 2026-05-02.

---

## Curve and asymptotes share the principal member (§248)

A cubic with three rectilinear asymptotes $FBf$, $GDg$, $HCh$ would coincide with those three lines if its equation factored into three linear forms $py + qx + r$ — i.e., if all of its non-principal members vanished. Since the asymptotes encode the *direction* at infinity, and direction is governed by the principal member alone, the equation of the three asymptotes regarded as a (reducible) cubic has the *same principal member* as the curve.

Writing the curve referred to the axis $AP$ as
$$y^3 + (\beta x + \epsilon) y^2 + (\gamma x^2 + \zeta x + \theta) y + \delta x^3 + \eta x^2 + \iota x + \kappa = 0,$$
the three asymptotes regarded as a single cubic have equation
$$z^3 + (\beta x + \epsilon) z^2 + (\gamma x^2 + \zeta x + B) z + \delta x^3 + \eta x^2 + Cx + D = 0,$$
where $B, C, D$ are determined to make the cubic factor as a product of three linear forms. The principal members agree (the $y^3, y^2 x, y x^2, x^3$ coefficients) and so do the next-highest "second members" ($y^2, yx, x^2$ coefficients via $\beta, \epsilon$ — the coefficients $\zeta$ and $\eta$ on the $yx$ and $x^2$ terms also appear in both equations). The lower-order coefficients differ.

## The sum-of-ordinates rule (§249)

For an ordinate at abscissa $x$ cutting the curve in $L, M, N$ and the asymptotes in $F, G, H$, the sum-of-roots formula applied to each cubic gives
$$PL + PM + PN = -(\beta x + \epsilon),\qquad PF + PG + PH = -(\beta x + \epsilon),$$
since the two cubics share their highest two terms. Therefore
$$PL + PM + PN = PF + PG + PH,$$
which Euler rewrites as
$$FL + GM - HN = 0 \qquad \text{(or, on a parallel chord, } fl - gm - hl = 0\text{),}$$
the signs depending on which side of the asymptote each curve branch lies. The takeaway:

> If any straight line intersects both the asymptotes and the curve in three points, then the sum of two of the intervals between the curve and the asymptotes it approaches on one side is equal to the third such interval in which the curve is approaching from the other side. (source: chapter10.pdf, §249)

## Sign distribution: figure 47 ruled out (§250)

If all three branches converged to their asymptotes from the same side, then $FL$, $GM$, $HN$ would all carry the same sign and their signed sum could never vanish. Hence figure 47, in which the three intervals $fn$, $gm$, $hl$ are all positive, is impossible: in any cubic with three rectilinear asymptotes,

> the three branches which approach the asymptotes cannot all approach from the same side, but if two converge from one side, then the third necessarily converges from the other side. (source: chapter10.pdf, §250)

## Species rates of convergence (§§251–252)

The interval $|FL|$ between curve and asymptote at abscissa $t$ behaves like $A/t^k$ for some species $u = A/t^k$ (see [[hyperbolic-and-parabolic-branches]]). The §249 sum rule must hold even as $t \to \infty$, which constrains the species combinations:

- A cubic cannot have two asymptotes of species $u = A/t^2$ together with one of species $u = A/t$. The two faster ($t^{-2}$) intervals would shrink to zero infinitely faster than the slower ($t^{-1}$) one; on a chord pushed to infinity, $fn$ and $gm$ would become infinitely smaller than $hl$, so $hl \neq fn + gm$.

> If two of the branches, $nx$ and $my$, were of the species $u = A/t^2$, and the third branch $lz$ of the species $u = A/t$, then the intervals $fn$ and $gm$ would be infinitely smaller than the interval $hl$, so that $gm \neq fn + hl$. (source: chapter10.pdf, §251)

This is the §227 / Case-2 impossibility of signature $(1, 2)$ (one $A/t$ + two $A/t^2$) re-derived geometrically.

The same reasoning extends (§252):

> In lines of higher order which have the same number of asymptotes as their order, it is impossible for there to be a single asymptote of the species $u = A/t$, while the others are of higher species, such as $u = A/t^2$, $u = A/t^3$, etc. If there is one asymptote of the species $u = A/t$, then there are necessarily others of the same species. For the same reason, if there is no asymptote of the species $u = A/t$, then there cannot be a single asymptote of the species $u = A/t^2$, but there must be at least two of such asymptotes. (source: chapter10.pdf, §252)

> Therefore in the classification of the species of any higher order, the impossible cases can easily be excluded and in this way some significantly difficult calculations can be avoided. (source: chapter10.pdf, §252)

This is one of the few moments where Euler explicitly tells the reader how the cubic theory generalizes to higher orders.

## Figures

<!-- figures: auto-embedded -->

![Figures 44–46](figures/figures44-46.png)
*Figures 44–46*

![Figures 47–50](figures/figures47-50.png)
*Figures 47–50*

## Related pages

- [[chapter-10-on-the-principal-properties-of-third-order-lines]]
- [[cubic-species-classification]] — Case 2 (§§225–227) is the species III/IV/V family with three rectilinear asymptotes.
- [[hyperbolic-and-parabolic-branches]] — the $u^j = A/t^k$ catalogue whose rates appear in §§251–252.
- [[diameter-and-center-of-cubic]] — uses the same sum-of-roots argument applied to the curve alone.
- [[asymptotes-of-hyperbola]] — second-order analogue: the hyperbola's two asymptotes share the principal member with the curve.
