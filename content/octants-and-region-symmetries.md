# Octants and Region Symmetries

**Summary**: §§15–25 of the Appendix on Surfaces. Three perpendicular coordinate planes divide space into eight octants $PQR, PQr, PqR, pQR, Pqr, pQr, pqR, pqr$ (figure 120, §§15–16). Two octants are **conjugate** if they share a tangent plane (one coordinate sign flipped), **disjoint** if they share only a tangent line (two flipped), **opposite** if they share only the point $A$ (all three flipped). Parity-of-exponent conditions on the surface equation determine which octants contain congruent parts — the higher-dimensional generalization of [[diameter-and-center-from-equation]] for plane curves.

**Sources**: `raw/appendix1.pdf`, §§15–25. Figure 120 in `raw/figures119-120.pdf`.

**Last updated**: 2026-05-12.

---

## §§15–16 — The eight octants

Three planes meeting at $A$ partition space into eight regions, identified by which side of each plane they lie on. Letters $P, Q, R$ (uppercase) mark the positive sides, $p, q, r$ (lowercase) the negative. The eight octants and their coordinate sign tables (source: appendix1.pdf, §16):

| # | Region | $x$ | $y$ | $z$ |
| --- | --- | --- | --- | --- |
| I | $PQR$ | $+$ | $+$ | $+$ |
| II | $PQr$ | $+$ | $+$ | $-$ |
| III | $PqR$ | $+$ | $-$ | $+$ |
| IV | $pQR$ | $-$ | $+$ | $+$ |
| V | $Pqr$ | $+$ | $-$ | $-$ |
| VI | $pQr$ | $-$ | $+$ | $-$ |
| VII | $pqR$ | $-$ | $-$ | $+$ |
| VIII | $pqr$ | $-$ | $-$ | $-$ |

## §§17–18 — Conjugate, disjoint, opposite

Two octants are:
- **Conjugate** if they share a face — one coordinate sign flipped (3 conjugates per octant);
- **Disjoint** if they share only an edge — two coordinate signs flipped (3 disjuncts per octant);
- **Opposite** if they share only the point $A$ — all three signs flipped (1 opposite per octant).

Each octant has 3 conjugates, 3 disjuncts, and 1 opposite. Euler tabulates the relationship explicitly (source: appendix1.pdf, §17–18); the symbolic table is the symmetric group $S_3$ acting by sign flips.

## §19 — Single-variable parity (mirror across one plane)

If a single variable has only even exponents in the surface equation, the surface has matching parts on either side of the plane perpendicular to that variable. This gives **four pairs** of congruent octants.

| Variable with all-even exponents | Octant pairings |
| --- | --- |
| $z$ even | $\{1,2\}, \{3,5\}, \{4,6\}, \{7,8\}$ |
| $y$ even | $\{1,3\}, \{2,5\}, \{4,7\}, \{6,8\}$ |
| $x$ even | $\{1,4\}, \{2,6\}, \{3,7\}, \{5,8\}$ |

(Source: appendix1.pdf, §19.) The "$z$ even" row recovers the [[diametral-plane]] criterion of §13.

## §§20–21 — Joint-degree parity (rotation about an axis)

If two variables taken together have **joint total degree** everywhere even or everywhere odd in each term of the equation, the surface is invariant under simultaneous sign flip of those two variables — i.e. under a 180° rotation about the third coordinate axis. This gives another four pairs of congruent octants:

| Variable pair with parity-fixed joint degree | Octant pairings |
| --- | --- |
| $y, z$ | $\{1,5\}, \{2,3\}, \{4,8\}, \{6,7\}$ |
| $x, z$ | $\{1,6\}, \{2,4\}, \{3,8\}, \{5,7\}$ |
| $x, y$ | $\{1,7\}, \{2,8\}, \{3,6\}, \{4,5\}$ |

(Source: appendix1.pdf, §20.) These are the disjoint pairings — the surface analogue of [[concurrence-of-diameters]] for plane curves with $\pi/n$ rotational symmetries.

## §§21–23 — Combined parity (multiple-fold congruences)

If two of these conditions hold simultaneously, four octants contain congruent parts — partial $\mathbb{Z}/2 \times \mathbb{Z}/2$ symmetry. Several combinations and their octant 4-tuples are tabulated in §§21–23.

If all three single-variable parity conditions hold (each of $x, y, z$ has only even exponents in every term), then **all eight octants are congruent** (source: appendix1.pdf, §24) — full $\mathbb{Z}/2^3$ central symmetry. The sphere $x^2 + y^2 + z^2 = a^2$ is the canonical example.

## §25 — The substitution test

It is easy to check whether each variable has even exponents (look term by term) and whether all three taken together have constant-parity joint degree. The middle case — only two variables taken together have constant-parity joint degree — is harder to read off. Euler's test: substitute $x \mapsto nz$, $y \mapsto mz$, or $z \mapsto ny$ and ask whether the resulting equation has $z$ (resp. $y$) with even exponents only (source: appendix1.pdf, §25). Affirmative answers detect the joint-degree symmetry.

## Cross-references

- The single-variable mirror condition (§19) is exactly the [[diametral-plane]] criterion of §13.
- The joint-degree rotation conditions (§§20–21) generalize the §§337–343 parity calculus in [[diameter-and-center-from-equation]] to the third dimension.
- The full 8-fold symmetry condition (§24) is the surface analogue of a plane curve having both reflective diameter and central symmetry, e.g. an ellipse $x^2/a^2 + y^2/b^2 = 1$ has all four quadrants congruent.

## Figures

<!-- figures: auto-embedded -->

![Figures 119–120](figures/figures119-120.png)
*Figures 119–120*

## Related pages

- [[appendix-1-on-the-surfaces-of-solids]]
- [[surface-coordinates-and-equation]]
- [[diametral-plane]]
- [[diameter-and-center-from-equation]]
- [[concurrence-of-diameters]]
