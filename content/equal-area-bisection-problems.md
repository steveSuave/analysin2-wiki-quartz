# Equal-Area Bisection Problems

**Summary**: Three chapter-22 problems (II, III, IV) that all ask for a straight cut bisecting a curved region into two equal areas: a chord that bisects its sector (figure 112), an ordinate that bisects a quadrant (figure 113), and a chord through one end of a semicircle that bisects it (figure 114). Problems III and IV reduce to [[arc-equals-cosine]]; Problem II yields a fresh constant $s = 54^\circ\ 18'\ 6''\ 52'''\ 43''''\ 33'''''$.

**Sources**: `raw/chapter22.pdf`, §§532–534. Figures 112 (`raw/figures111-114.pdf` p. 492), 113 (same), 114 (same).

**Last updated**: 2026-05-12.

---

## Problem II — chord bisects sector (§532, figure 112)

**Setup.** Sector $ACB$ of a unit circle is split by chord $AB$ into the triangle $ACB$ and the segment $AEB$. If $\angle ACB$ is small the triangle dominates; if it is obtuse the segment does. Continuity gives an intermediate angle where the two pieces are equal.

Let $AC = 1$, arc $AEB = 2s$, so half-arc $AE = BE = s$. Drop the perpendicular $CE$ to the chord. With $F$ on the chord,
$$
AF = \sin s\,,\quad CF = \cos s\,,\quad \text{triangle } ACB = \sin s \cos s = \tfrac12\sin 2s\,,
$$
while the sector $ACB$ has area $s$ (because radius = 1). Setting sector = $2 \times$ triangle:
$$
\boxed{s = \sin 2s\,.}
$$

**Existence.** $\sin 2s$ rises above $s$ near $s = 45^\circ$ (where $\sin 2s = 1 > s$) and falls below it as $s \to 90^\circ$ (where $\sin 2s = 0 < s$). Euler notes $s > 45^\circ$ immediately.

**False position.** Three passes:

- Degrees: $s \in \{50^\circ, 55^\circ, 54^\circ\}$ → between $54^\circ$ and $55^\circ$; proportion $617584 : 525041 = 5' : 4'\ 15'$, suggesting $s \approx 54^\circ\ 15'$.
- Minutes: $s \in \{3257', 3258', 3259'\}$ (i.e., $54^\circ 17', 54^\circ 18', 54^\circ 19'$) refines to $s = 54^\circ\ 18'\ 6''\ 52'''$.
- Seconds with high-precision logs ($s = 54^\circ\ 18'\ 0''$ vs $54^\circ\ 18'\ 10''$): $s = 54^\circ\ 18'\ 6''\ 52'''\ 43''''\ 33'''''$.

**Final.**
$$
s = 54^\circ\ 18'\ 6''\ 52'''\ 43''''\ 33'''''\,,\qquad 2s = 108^\circ\ 36'\ 13''\ 45'''\ 27''''\ 6'''''\,,
$$
with $\sin s = AF = BF = 0.8121029$, chord $AB = 1.6242058$, $\cos s = CF = 0.5335143$.

This is the *most precise* numerical answer in the chapter — six sexagesimal digits past the degree. Modern readers can recognize $108^\circ\ 36'$ as roughly the chord-of-the-equal-bisecting-cut angle that appears in problems on "lunes" since antiquity.

## Problem III — ordinate bisects quadrant (§533, figure 113)

**Setup.** Quadrant $ACB$ of radius 1. An ordinate $DE \perp AC$ from inside divides it into a region $ADE$ (under arc and below ordinate) and the rest. Find $DE$ that makes the two regions equal.

With arc $AE = s$ and $D = (\cos s, 0)$, $E = (\cos s, \sin s)$:
$$
\text{area } ADE = \underbrace{\tfrac12 s}_{\text{sector } ACE} - \underbrace{\tfrac12 \sin s \cos s}_{\text{triangle } CDE}\,.
$$
Doubled, set equal to the quadrant $\pi/4$:
$$
s - \tfrac{\pi}{4} = \tfrac12\sin 2s\,.
$$

**Reduction to Problem I.** Substitute $u = s - 45^\circ$, then $2s = 90^\circ + 2u$ and $\sin 2s = \cos 2u$:
$$
2u = \cos 2u\,.
$$
This is exactly [[arc-equals-cosine]] in the doubled variable $2u$, so $2u = s_0 = 42^\circ\ 20'\ 47''\ 14'''$, giving
$$
u = 21^\circ\ 10'\ 23''\ 37''''\,,\qquad AE = s = 66^\circ\ 10'\ 23''\ 37''''\,,
$$
with arc $BE = 23^\circ\ 49'\ 36''\ 23'''$ and $CD = 0.4039718$, $AD = 0.5960281$, $DE = 0.9147711$. The half-radius ordinate that bisects a quadrant is $DE \approx 0.915$.

**Aside.** Repeating the construction on each half quadrant divides the whole circle into eight pieces of equal area (§533 closing).

## Problem IV — chord bisects semicircle (§534, figure 114)

**Setup.** Semicircle $AEDB$ of radius 1; from $A$, draw a chord $AD$ that cuts the semicircle into two equal regions.

With arc $AD = s$ and the radius $CD$ drawn,
$$
\text{sector } ACD = \tfrac12 s\,,\qquad \text{triangle } ACD = \tfrac12 \sin s\,,
$$
so the segment between chord and arc is $AD$-region $= \tfrac12 s - \tfrac12\sin s$, equated to half the semicircle $\pi/4$:
$$
s - \sin s = \tfrac{\pi}{2}\,.
$$

**Reduction to Problem I.** Substitute $u = s - 90^\circ$, then $\sin s = \cos u$:
$$
u = \cos u\,.
$$
So $u = s_0 = 42^\circ\ 20'\ 47''\ 14'''$ and $s = 132^\circ\ 20'\ 47''\ 14'''$. The angle $ACD = 132^\circ\ 20'\ 47''$, complement $BCD = 47^\circ\ 39'\ 12''\ 46'''$, chord $AD = 2\sin(s/2) = 1.8295422$.

## Geometric remark

In all three problems the unknown is an *arc*, but the *equation* is a transcendental balance between an arc (linear in $s$, contributed by sector area $s/2$) and a trigonometric quantity (contributed by triangle area $\sin\theta\cos\theta$). This is exactly the kind of equation Euler hopes might collapse into algebraic form if the trig value were lucky — see [[quadrature-commensurability-remark]].

Across the three problems the reduction map is:

| Problem | Equation | Substitution | Reduces to |
| --- | --- | --- | --- |
| II | $s = \sin 2s$ | none (new constant) | — |
| III | $s - \pi/4 = \tfrac12\sin 2s$ | $u = s - 45^\circ$, then double | $2u = \cos 2u$ |
| IV | $s - \sin s = \pi/2$ | $u = s - 90^\circ$ | $u = \cos u$ |

Two of three become Problem I; Problem II requires fresh false-position work because the linear and trigonometric parts don't separate as cleanly.

## Figures

<!-- figures: auto-embedded -->

![Figures 111–114](figures/figures111-114.png)
*Figures 111–114*

## Related pages

- [[chapter-22-on-the-solution-to-several-problems-pertaining-to-the-circle]] — context.
- [[arc-equals-cosine]] — the master Problem I that III and IV reduce to.
- [[false-position-method]] — the technique used in Problem II.
- [[quadrature-commensurability-remark]] — why Euler cares.
