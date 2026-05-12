# Chapter 22 — On the Solution to Several Problems Pertaining to the Circle

**Summary**: The closing chapter of Book II. Nine numerical problems in which an arc must be found that equals some line, area, or trigonometric function attached to the circle. Each is reduced to a transcendental equation $f(s) = 0$ and solved by the **method of false position** (Problem IX uses a series instead). The chapter closes (§540) with a striking remark connecting these computations to the still-open question of the quadrature of the circle.

**Sources**: `raw/chapter22.pdf`, §§529–540. Figures 112–118 in `raw/figures111-114.pdf` and `raw/figures115-118.pdf`.

**Last updated**: 2026-05-12.

---

## Setup (§§529–530)

§529–530 give a practical calculus for moving between arc length, degrees, minutes, seconds, and their (base-10) logarithms. With radius 1, an arc of $n$ degrees has length $z = \pi n/180$, and $\log z = \log n - 1.7581226\ldots$; for an arc in minutes the subtracted constant is $3.5362739\ldots$, for seconds $5.3144251\ldots$. The "golden rule" $\pi : 180^\circ :: 1 : (180^\circ/\pi)$ gives the value of one radian as
$$
57^\circ\ 17'\ 44''\ 48'''\ 22''''\ 29'''''\ 21''''''\ ,
$$
with $\sin = 0.84147098480514$, $\cos = 0.54030230584341$. These constants and tables of $\log\sin, \log\tan, \log\sec$ are the apparatus the rest of the chapter rides on.

§531 contains the chapter's only general observation: every arc exceeds its sine (except at zero), but the cosine begins at 1 (above) and reaches 0 at a right angle (below). By the intermediate-value-style argument that Euler uses without naming, some arc between $0$ and $\pi/2$ equals its cosine. Problem I is to find it.

## The method (§§531, every problem after)

Every problem after the first follows the same algorithm: [[false-position-method]]. Given $f(s) = 0$ — typically $f$ involves $s$ together with $\sin s$, $\cos s$, or $\tan s$ — try two values $s_1, s_2$, compute the **errors** $e_1 = f(s_1), e_2 = f(s_2)$ from log tables, and linearly interpolate $s$ so that $e = 0$. Iterate, narrowing the gap by an order of magnitude with each pass (degree → minute → second → third → fourth → fifth → sixth). Each problem ends with six- or seven-decimal coordinates of the point and chord lengths.

The chapter rotates through nine such problems, several of which collapse onto a single transcendental constant once their equations are rewritten.

## The nine problems

| § | Figure | Problem | Equation | Reduces to |
| --- | --- | --- | --- | --- |
| **I** (§531) | — | arc equal to its cosine | $s = \cos s$ | — (master) |
| **II** (§532) | 112 | chord bisects sector (triangle = segment) | $s = \sin 2s$ | new |
| **III** (§533) | 113 | ordinate bisects quadrant | $s - \pi/4 = \tfrac12\sin 2s$ | $u = \cos u$ (I), $u = s - \pi/4$ |
| **IV** (§534) | 114 | chord bisects semicircle | $s - \sin s = \pi/2$ | $u = \cos u$ (I), $u = s - \pi/2$ |
| **V** (§535) | 115 | two chords split circle into three equal parts | $u = \sin(60^\circ - u)$ | new |
| **VI** (§536) | 116 | arc equals versine + sine | $180^\circ - s = 2\sqrt 2 \cos\tfrac{s}{2}\cos\bigl(45^\circ - \tfrac{s}{2}\bigr)$ | new |
| **VII** (§537) | 117 | sector = half of tangent-triangle | $2s = \tan s$ | new |
| **VIII** (§538) | 118 | arc equals chord-extension | $s\sin\tfrac{s}{2} = 1$ | new |
| **IX** (§539) | — | all arcs equal to their tangents | $\cot s = (2n+1)q - s$ | series |

[[arc-equals-cosine]] is the **master problem**: Problems III and IV reduce to it by linear translations of the unknown ($u = s - 45^\circ$ in III, $u = s - 90^\circ$ in IV), so once $s_0 = 42^\circ\ 20'\ 47''\ 14'''$ has been computed once it serves three of the nine. Problems II, V, VI, VII, VIII each demand a fresh false-position computation. Problem IX (the only one with infinitely many solutions) is solved differently — by inverting the arctangent series.

### Problem clusters

The pages develop the problems in groups:

- [[arc-equals-cosine]] — Problem I + reduction map for III, IV.
- [[equal-area-bisection-problems]] — Problems II, III, IV: bisecting a sector, a quadrant, and a semicircle by a straight line; figures 112, 113, 114.
- [[circle-trisection-by-chords]] — Problem V; figure 115.
- [[arc-equals-versine-plus-sine]] — Problem VI with its half-angle reduction; figure 116.
- [[arc-equals-half-tangent]] — Problem VII; figure 117.
- [[chord-extension-equal-arc]] — Problem VIII; figure 118.
- [[arcs-equal-to-tangents-series]] — Problem IX, the doubly-infinite family, with the explicit series.

## §540 — closing remark

After Problem IX Euler stops: the method is clear enough, and he flatly concedes that the **point** of the chapter was the deeper one. These problems were "made up in order that the nature of the circle might be penetrated more deeply, since attempts at these quadrature problems have been unsuccessful by all previous methods." If by chance the sine $DE$ in Problem VI had come out as exactly $\tfrac23$ instead of the irrational $0.6665578\ldots$, then $AE = 1 + \tfrac23 + \sqrt{5/9}$ would have been an algebraic quantity, and the quadrature of (the relevant arc of) the circle would have been settled. The chapter — and Book II — closes with: "if there should be such a reason [for impossibility], there does not seem to be a better method for solving the problems than that which we have given in this chapter." See [[quadrature-commensurability-remark]].

## Position in Book II

Chapter 22 is the **final** chapter (the source ends "END OF THE SECOND BOOK"). It closes the algebraic-curves arc of the book (chapters 1–20) plus the transcendental-curves coda (chapter 21, [[chapter-21-on-transcendental-curves]]) with a numerical-applications coda of its own. Compare:

- Chapters 7–11 (algebraic curves at infinity): existence and species of solutions, no numerics.
- Chapter 21: catalogue of transcendental curves, mostly qualitative.
- Chapter 22: transcendental **equations** at concrete points on those curves, solved to six-decimal precision by log-table arithmetic.

The chapter is also the only one in Book II whose primary content is *numerical*. It anticipates the role that later analysis textbooks (and Euler's own *Institutiones calculi differentialis*) give to Newton's method and series inversion for transcendental equations.

## Figures

<!-- figures: auto-embedded -->

![Figures 111–114](figures/figures111-114.png)
*Figures 111–114*

![Figures 115–118](figures/figures115-118.png)
*Figures 115–118*

## Related pages

- [[false-position-method]] — the core numerical technique used in eight of the nine problems.
- [[arc-equals-cosine]] — Problem I, the master.
- [[equal-area-bisection-problems]], [[circle-trisection-by-chords]], [[arc-equals-versine-plus-sine]], [[arc-equals-half-tangent]], [[chord-extension-equal-arc]], [[arcs-equal-to-tangents-series]] — Problems II–IX.
- [[quadrature-commensurability-remark]] — §540.
- [[chapter-21-on-transcendental-curves]] — the curves on which the chapter 22 problems live.
- [[transcendental-curves]] — Euler's §506 definition of the class.
