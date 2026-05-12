# Log

Append-only record of wiki operations.

---

## 2026-04-24 — Bootstrapped Book II wiki; ingested chapter1.pdf

Source: `raw/chapter1.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 1: "On Curves in General", §1–§22).

Created:

- `wiki/index.md` — table of contents.
- `wiki/log.md` — this file.
- `wiki/chapter-1-on-curves-in-general.md` — chapter summary.
- `wiki/abscissa-and-ordinate.md` — §1–§14: coordinate apparatus, axis/directrix, orthogonal coordinates.
- `wiki/continuous-and-discontinuous-curves.md` — §9–§10: Euler's single-expression sense vs. the modern notion.
- `wiki/algebraic-and-transcendental-curves.md` — §15: principal division of continuous curves.
- `wiki/multi-valued-curves.md` — §16–§22: n-valued curves; parity principle for ordinate intersections.

## 2026-04-24 — Ingested chapter2.pdf

Source: `raw/chapter2.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 2: "On the Change of Coordinates", §§23–46).

Created:

- `wiki/chapter-2-on-the-change-of-coordinates.md` — chapter summary.
- `wiki/coordinate-transformations.md` — §§25–34: translation, axis-swap, rotation, general rigid motion.
- `wiki/general-equation-of-a-curve.md` — §35 (general equation) and §36 (equivalence test + worked example).
- `wiki/degree-invariance.md` — §§37–38, §46: degree preserved under every change of coordinates.
- `wiki/straight-line-equation.md` — §§39–41: first-degree equation ↔ straight line.
- `wiki/oblique-coordinates.md` — §§42–46: non-perpendicular ordinates; most general equation.

Updated:

- `wiki/index.md` — added chapter 2 summary and concept entries.

## 2026-04-24 — Ingested chapter3.pdf

Source: `raw/chapter3.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 3: "On the Classification of Algebraic Curves by Orders", §§47–65). Also referenced `raw/figures.pdf` (figure 16) for the §63–64 worked example.

Created:

- `wiki/chapter-3-on-the-classification-of-algebraic-curves-by-orders.md` — chapter summary.
- `wiki/order-of-an-algebraic-curve.md` — §§48–60: order = degree; rejection of genus and term-count; §59 procedure for reading off the order.
- `wiki/general-equation-of-order-n.md` — §§52–57: the triangular-number formula $\frac{(n+1)(n+2)}{2}$; the general equations for orders 1–4; the species-counting caveats.
- `wiki/complex-curves.md` — §§61–65: reducible equations as bundled curves; the figure-16 circle + line example; the sum-of-orders lemma.

Updated:

- `wiki/index.md` — added chapter 3 summary entry and a "From Chapter 3" concept block.

## 2026-04-24 — Ingested chapter4.pdf

Source: `raw/chapter4.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 4: "On the Special Properties of Lines of Any Order", §§66–84). Also referenced `raw/figures.pdf` (figures 17, 18) for the point-fitting construction in §§76, 83.

Created:

- `wiki/chapter-4-on-the-special-properties-of-lines-of-any-order.md` — chapter summary.
- `wiki/line-curve-intersection-bound.md` — §§66–73: an order-$n$ curve meets a straight line in at most $n$ points; the converse fails.
- `wiki/determinations-of-a-general-equation.md` — §§74–75: $\frac{(n+1)(n+2)}{2}$ constants reduce to $\frac{n(n+3)}{2}$ independent determinations via projective scaling.
- `wiki/curve-through-given-points.md` — §§76–84: $\frac{n(n+3)}{2}$ points fix an order-$n$ curve; existence/uniqueness from linearity; three-collinear-points exception for conics; worked 5-point conic in oblique coordinates; plotting algorithm.

Updated:

- `wiki/index.md` — added chapter 4 summary entry and a "From Chapter 4" concept block.

## 2026-04-25 — Ingested chapter5.pdf

Source: `raw/chapter5.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 5: "On Second Order Lines", §§85–130). References to figures 19–30 (in `figures19-22.pdf`, `figures23-25.pdf`, `figures26-29.pdf`, `figures30-32.pdf`) cited in the relevant pages.

Created:

- `wiki/chapter-5-on-second-order-lines.md` — chapter summary; algebraic-only treatment of conic sections, motivated by sum-of-roots and product-of-roots of the general equation rewritten as a quadratic in $y$.
- `wiki/diameter-of-conic.md` — §§87–91: straight line bisecting all chords parallel to a fixed direction; both the tangent-point construction (§89) and the dual midpoint-of-two-parallel-chords construction (§91).
- `wiki/chord-rectangle-property.md` — §§92–100: product of roots gives $PM\cdot PN/PE\cdot PF$ = const; tangent-rectangle limit $PC^2/PM\cdot PN$ = const; inscribed quadrilateral and trapezium projective form $MP\cdot MQ/MR\cdot MS$ = const; geometric-mean tangent construction.
- `wiki/center-of-conic.md` — §§101–110: diameter equation in rectangular and oblique coordinates; intersection of two diameters cancels obliquity, yielding center $C = ((2\beta\zeta - \gamma\epsilon)/(\epsilon^2 - 4\delta\zeta), (2\gamma\delta - \beta\epsilon)/(\epsilon^2 - 4\delta\zeta))$; reduction to $y^2 = \alpha - \beta x^2$.
- `wiki/conjugate-diameters.md` — §§111–120: each conjugate diameter bisects chords parallel to the other; oblique-transformation formulas for conjugate semidiameters; equal circumscribed parallelograms; constant sum of squares $CE^2 + CG^2 = CK^2 + CM^2$.
- `wiki/tangent-properties-conic.md` — §§121–124: $AK\cdot BL = CE^2$ for any third tangent; four-tangent ratio invariance; Euler's note that Newton uses these properties throughout the *Principia*.
- `wiki/principal-axes-and-foci.md` — §§125–130: existence of the unique orthogonal conjugate pair; principal-axis equation $y^2 = b^2 - (b^2/a^2)x^2$; circle as $a = b$ case; foci/navels at $\sqrt{a^2 - b^2}$ from center; semilatus rectum / latus rectum; focal polar equation $DM = cd/(d - (d-c)\cos v)$.

Updated:

- `wiki/index.md` — added chapter 5 summary entry and a "From Chapter 5" concept block.

## 2026-04-26 — Ingested chapter6.pdf

Source: `raw/chapter6.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 6: "On the Subdivision of Second Order Lines into Genera", §§131-165). Referenced figures 31, 32 (in `figures30-32.pdf`) and figures 33, 34 (in `figures33-34.pdf`).

Created:

- `wiki/chapter-6-on-the-subdivision-of-second-order-lines-into-genera.md` — chapter summary; the trichotomy by sign of $\gamma$, then ellipse → parabola (limit) → hyperbola (substitution $b^2 \to -b^2$) → asymptotes.
- `wiki/classification-of-conics.md` — §§131-137: sign of $\gamma$ in $y^2 = \alpha + \beta x + \gamma x^2$ partitions conics by behavior at infinity (hyperbola: 4 branches; ellipse: 0; parabola: 2).
- `wiki/ellipse.md` — §§138-147: canonical form $y^2 = (b^2/a^2)(a^2 - x^2)$; foci at $\sqrt{a^2 - b^2}$, $FM + GM = 2a$; equal-angle tangent; $FS \cdot Gs = b^2$; conjugate-diameter laws $p^2 + q^2 = a^2 + b^2$ and $pq\sin s = ab$; vertex form $y^2 = 2cx - \frac{c(2d - c)}{d^2}x^2$.
- `wiki/parabola.md` — §§148-152: $y^2 = 2cx$ as ellipse with $a = \infty$; focal property $FM = AP + AF$; subtangent $PT = 2x$; every diameter parallel to the axis with own latus rectum $4FM$; isosceles tangent triangle $FM = FT$; constant subnormal.
- `wiki/hyperbola.md` — §§153-157: $y^2 = (b^2/a^2)(x^2 - a^2)$ as ellipse with $b^2 \to -b^2$; four branches; no real conjugate axis; $CF = \sqrt{a^2 + b^2}$, $GM - FM = 2a$; tangent bisects internal focal angle; $FS \cdot Gs = b^2$ and $AV \cdot Bv = b^2$.
- `wiki/asymptotes-of-hyperbola.md` — §§158-165: asymptotes as tangents at infinity, slope $\pm b/a$; equilateral hyperbola when $a = b$; Apollonius's $Mm \cdot Mn = b^2$ in three lines of algebra; asymptote-coordinate equation $xy = h^2 = (a^2 + b^2)/4$; tangent bisected at point of contact (giving the $VY = CV$ tangent construction); constant rectangle $QM \cdot QN$ for any chord direction, persisting across both branches.

Updated:

- `wiki/index.md` — added chapter 6 summary entry and a "From Chapter 6" concept block.

## 2026-04-28 — Ingested chapter7.pdf

Source: `raw/chapter7.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 7: "On the Investigation of Branches Which Go to Infinity", §§166-197). No figure references — chapter is purely algebraic.

Created:

- `wiki/chapter-7-on-the-investigation-of-branches-which-go-to-infinity.md` — chapter summary; member decomposition $P + Q + R + \cdots = 0$, behavior at infinity governed by $P$, multiplicity hierarchy of asymptote types.
- `wiki/branches-at-infinity.md` — §§166-169: criterion. A curve has infinite branches iff $P$ has a real linear factor; complex factors pair into real quadratic factors $A^2 y^2 - 2ABxy\cos\phi + B^2 x^2$ that grow as $\infty^2$ at infinity and cannot license escape.
- `wiki/rectilinear-asymptote-from-equation.md` — §§170-177: simple real linear factor $P = (ay - bx)M$ gives straight-line asymptote $ay - bx = p$ with $p = -Q/M$ evaluated at $y/x = b/a$; two distinct factors → hyperbola.
- `wiki/parabolic-asymptote.md` — §§178-184: double real linear factor $P = (ay - bx)^2 M$ gives parabolic asymptote $u^2 + At/g + B/g^2 = 0$ in rotated coordinates $t = (ax+by)/g$, $u = (ay-bx)/g$, $g = \sqrt{a^2+b^2}$; degenerations to parallel lines, bounded direction, or hyperbolic curvilinear $u^2 = -C/(g^3 t)$.
- `wiki/curvilinear-asymptote.md` — §§185-197: triple/quadruple/general repeated factors give cubic ($u^3 + At^2/g = 0$), quartic, and higher asymptotic curves; Euler's normal form $(u - \alpha)^k = K/t^\mu$; shape analysis deferred to chapter 8.

Updated:

- `wiki/index.md` — added chapter 7 summary entry and a "From Chapter 7" concept block.

## 2026-04-28 — Removed mistaken YAML frontmatter from chapter 7 pages

Source: maintenance cleanup (no new raw source).

Updated:

- `wiki/branches-at-infinity.md` — removed top-of-file YAML frontmatter and kept the standard wiki page structure.
- `wiki/rectilinear-asymptote-from-equation.md` — removed top-of-file YAML frontmatter and kept the standard wiki page structure.
- `wiki/parabolic-asymptote.md` — removed top-of-file YAML frontmatter and kept the standard wiki page structure.
- `wiki/curvilinear-asymptote.md` — removed top-of-file YAML frontmatter and kept the standard wiki page structure.
- `wiki/chapter-7-on-the-investigation-of-branches-which-go-to-infinity.md` — removed top-of-file YAML frontmatter and kept the standard wiki page structure.

## 2026-04-28 — Ingested chapter8.pdf

Source: `raw/chapter8.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 8: "Concerning Asymptotes", §§198–218). Referenced figures 35–39 (in `figures35-39.pdf`) and figures 40–43 (in `figures40-43.pdf`).

Created:

- `wiki/chapter-8-concerning-asymptotes.md` — chapter summary; refinement of straight-line asymptotes to curvilinear ones, multiplicity-by-multiplicity sub-classifications, §218 dichotomy.
- `wiki/curvilinear-asymptote-refinement.md` — §§200–203: the master refinement procedure for a simple linear factor; rotation onto asymptote direction, member expansion in $(t, u)$, substitute-everywhere-but-leading-term move, $(u - c) + A/t^k = 0$ chain, $z = C/t^k$ shape catalogue (figures 36, 37) by parity of $k$.
- `wiki/double-factor-asymptote-cases.md` — §§204–209: $P = (ay-bx)^2 M$ analysis; equation I parabolic asymptote (figure 38); equation II distinct-/complex-/double-root sub-cases; general form $z^2 - Az/t^p + B/t^q = 0$ with three sub-cases on $q$ vs $2p$; $z^2 = C/t^k$ shape catalogue (figures 39, 40) by parity of $k$ and sign of $C$.
- `wiki/triple-factor-asymptote-cases.md` — §§210–214: four leading-equation types for $(ay-bx)^3 M$; cubic asymptote shapes (figures 41, 42); equation IV parallel-line family with equal-root sub-cases (double → [[double-factor-asymptote-cases]] family; triple → $(u-c)^3 + A(u-c)^2/t^p + B(u-c)/t^q + C/t^r = 0$); $(u-c)^3 = K/t^k$ parity rule (figures 36, 37 reused).
- `wiki/example-curve-eight-branches.md` — §§215–217: worked sextic $y^3 x^2 (y - x) - xy(y^2 + x^2) + 1 = 0$ with single $y - x$ (one curvilinear refinement, 2 branches), double $x^2$ (two-rate refinement, 4 branches), triple $y^3$ (slow refinement, 2 branches); 8 branches total drawn as figure 43.
- `wiki/hyperbolic-and-parabolic-branches.md` — §218: dichotomy of infinite branches; hyperbolic species $u^j = A/t^k$ (converges to a line) and parabolic species $u^j = A t^k$ (recedes), each indexed by $(j, k)$ in a doubly-infinite array; parity caveat for both-even exponents (0 or 4 branches per species instead of 2).

Updated:

- `wiki/index.md` — added chapter 8 summary entry and a "From Chapter 8" concept block.

## 2026-04-30 — Ingested chapter9.pdf

Source: `raw/chapter9.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 9: "On the Species of Third Order Lines", §§219–238). No figure references — chapter is purely algebraic.

Created:

- `wiki/chapter-9-on-the-species-of-third-order-lines.md` — chapter summary; the four-case enumeration ($\beta^2 \lessgtr 4\alpha\gamma$, double factor, triple factor) yielding the sixteen species, plus the §§220–222 second-order warm-up and the Newton mapping in §§236–238.
- `wiki/cubic-species-classification.md` — §§223–235: detailed derivation of all sixteen species by case, including the §227 elimination of the (1, 2) signature and the §234 simultaneous parabolic + parallel-rectilinear pair; signature summary table.
- `wiki/simplest-cubic-equations.md` — §237: the simplest representative equation for each species, with the 72 → 16 Newton-to-Euler mapping table. Flagged the §237 TENTH-species form ($-b^2 y$ vs $-b^2 x$) as a possible printing/OCR discrepancy with the parallel structure of EIGHTH/ELEVENTH.
- `wiki/euler-vs-newton-cubic-species.md` — §§236, 238: why Euler's 16 vs Newton's 72; the genus/species/variety nomenclature proposal.

Updated:

- `wiki/index.md` — added chapter 9 summary entry and a "From Chapter 9" concept block.

## 2026-05-02 — Ingested chapter10.pdf

Source: `raw/chapter10.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 10: "On the Principal Properties of Third Order Lines", §§239–259). Referenced figures 44, 45, 46 (in `figures44-46.pdf`) and 47, 48 (in `figures47-50.pdf`).

Created:

- `wiki/chapter-10-on-the-principal-properties-of-third-order-lines.md` — chapter summary; cubic analogues of chapter 5 conic theorems organized in five strands.
- `wiki/diameter-and-center-of-cubic.md` — §§240–246: sum-of-roots gives the lo+mo=no diameter $z = -(\beta x + \epsilon)/3$; different ordinate angles yield distinct diameters via the §242 substitution; condition $\eta = (\beta\gamma\zeta - 9\alpha\delta\zeta + 6\beta\delta\epsilon - 2\gamma^2\epsilon)/(2\beta^2 - 6\alpha\gamma)$ for all to concur; center coordinates from §245; species inventory (I–V centered when $\alpha = 0$, VI–VII none, VIII–XIII at origin, XIV–XVI parallel triameters). Flagged the printed §245 numerator as missing the small numerals "9" and "2" present in the §244 derivation.
- `wiki/chord-product-cubic.md` — §247: product-of-roots gives $PL\cdot PM\cdot PN = \delta\, PB\cdot PC\cdot PD$ where $B, C, D$ are axis intersections; ratio constant across parallel chords; analogue of the conic chord-rectangle property.
- `wiki/three-asymptotes-cubic.md` — §§248–252: curve and three rectilinear asymptotes share the highest two members of the cubic, so $PL + PM + PN = PF + PG + PH$; therefore $FL + GM = HN$ (two intervals on one side, one on the other), making figure 47 (all three on the same side) impossible; species-rate constraints exclude single $u = A/t$ with two $u = A/t^2$ and analogous higher-order combinations.
- `wiki/bisecting-diameter-cubic.md` — §§253–257: genuine bisecting diameter requires the cubic to be cut by parallel lines in two points, i.e., a doubled real factor in the principal member; midpoint locus is a hyperbola in general, a line iff $\gamma\epsilon^2 - \beta\epsilon\zeta + \beta^2\theta = 0$; general criterion via $y = nu, x = t - mu$ killing the $u^3$ coefficient and requiring divisibility of $u$- by $u^2$-coefficient; per-species table (I/III/VI/XV/XVI none, II/VIII/X/XII/XIV one parallel to axis, IV/VII one parallel to an asymptote, IX/XI/XIII two, V three); closing Newton homage.
- `wiki/simplest-oblique-cubic-forms.md` — §§258–259: species are coordinate-invariant; simplest equation in oblique coordinates ($y = \nu u, x = t - \mu u, \mu^2+\nu^2=1$) for each of the 16 species. Flagged the printed SECOND species (degree 2 as written, suggesting a dropped leading $u$) and the THIRD species sign of the $n^2 u^2$ term ("$+$" as printed; the principal cubic for Case 2 should factor over the reals, suggesting "$-$").

Updated:

- `wiki/index.md` — added chapter 10 summary entry and a "From Chapter 10" concept block.

## 2026-05-02 — Ingested chapter11.pdf

Source: `raw/chapter11.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 11: "On Fourth Order Lines", §§260–271). No figure references — chapter is entirely algebraic.

Created:

- `wiki/chapter-11-on-fourth-order-lines.md` — chapter summary; the eight cases on the quartic principal member, the 146-genus total, the explicit-vs-sketched divide between cases I–IV / VIII and cases V–VII, the §271 closing remark on higher orders.
- `wiki/fourth-order-genera-enumeration.md` — full per-case derivation: 1 genus in case I, 6 in case II, 7 in case III, 10 in case IV, 40 in case V, 47 in case VI, 24 in case VII, 11 in case VIII. Per-case condition tables for all enumerated genera. Flagged that case IV lists only 10 of the 15 multisets of size 4 from $\{A/t, A/t^2, A/t^3\}$ — the missing five $((1,3,0), (1,2,1), (1,1,2), (1,0,3), (0,1,3))$ are exactly the cases where the count of the least-refined species is positive but not maximal, and Euler gives no impossibility argument; flagged for verification against the source.

Updated:

- `wiki/index.md` — added chapter 11 summary entry and a "From Chapter 11" concept block.

## 2026-05-04 — Ingested chapter12.pdf

Source: `raw/chapter12.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 12: "On the Investigation of the Configuration of Curves", §§272–284). Referenced figures 49, 50 (in `figures47-50.pdf`) and figures 51, 52, 53, 54 (in `figures51-54.pdf`).

Created:

- `wiki/chapter-12-on-the-investigation-of-the-configuration-of-curves.md` — chapter summary; the bounded-region counterpart to chapters 7–11; discriminant-of-quadratic-in-$y$ method, the five varieties of the first cubic species, the singular-point classification, and the §284 worked octic.
- `wiki/configuration-from-discriminant.md` — §§273–274, §§278–283: the general method. Resolved form $y = (P \pm \sqrt{P^2 - QR})/Q$; sign of $P^2 - QR$ as a polynomial in $x$ partitions the axis into alternating real and complex intervals (source of conjugate ovals); table of root-coincidence collapses (node, cusp, conjugate point, joined ovals); rational $y = P/Q$ asymptote-species reading; §283 reduction of higher-degree cases.
- `wiki/first-species-cubic-configurations.md` — §§273–277: the §258 first-species cubic $y = (b \pm \sqrt{b^2 + dx + cx^2 + ax^3 - n^2x^4})/x$ unpacked into its five varieties (asymptotic curl with finite axial point $-d/(2b)$; conjugate oval; conjugate point; node; cusp), with figure references 50–53 and the §277 closing note that Newton counted these as separate species.
- `wiki/multiple-points-on-curves.md` — §§281–282: collision-of-roots dictionary; double point = node = transversal-arc-crossing; cusp = tangential-arc-meeting (= conjugate point joined to rest of curve); triple/multiple point = stack of doubles; consistency with chapter 4's intersection bound when multiplicities are counted.
- `wiki/example-bounded-curve-eight-ordinates.md` — §284: $2y = \pm\sqrt{6x-x^2} \pm \sqrt{6x+x^2} \pm \sqrt{36-x^2}$; intersection-of-radicand-domains gives bounded interval $[0, 6]$; full sample-value table $x = 0, 1, \ldots, 6$ with the four sign-pattern rows; reading off the two cusps at $A, a$ and the four nodes $D, E, C, c$ in figure 54; positioned as bounded-region dual of the [[example-curve-eight-branches]] sextic.

Updated:

- `wiki/index.md` — added chapter 12 summary entry and a "From Chapter 12" concept block.

## 2026-05-07 — Ingested chapter13.pdf

Source: `raw/chapter13.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 13: "On the Dispositions of Curves", §§285–302). Referenced figures 55–60 (in `figures55-60.pdf`).

Created:

- `wiki/chapter-13-on-the-dispositions-of-curves.md` — chapter summary; the local counterpart to chapter 12 organized in four strands (tangent, subtangent/subnormal, singular-point jets, multiple-point equations); §290 connection to differential calculus.
- `wiki/tangent-by-translation.md` — §§286–291: the substitution $x = p + t$, $y = q + u$; constants cancel; linear truncation $At + Bu = 0$ is the tangent; inclination $u/t = -A/B$; special cases $A = 0$ (figure 58) and $B = 0$ (figure 57); algorithm summary; §290 prototype-of-differential-calculus framing.
- `wiki/subtangent-and-subnormal.md` — §§289, 292: derivation of $PT = -Bq/A$ from similar triangles $Mq\mu \sim MPT$; rule statement; three worked examples (parabola $PT = 2p$, ellipse $PT = -(a^2 - p^2)/p$, seventh-species cubic $PT = 2p^2q^2/(ap^2 - c)$); subnormal $PN = -Aq/B$ and the geometric-mean relation $PN = PM^2/PT$; tangent and normal lengths.
- `wiki/singular-points-by-jet.md` — §§293–298: when $A = B = 0$ the second jet $Ct^2 + Dtu + Eu^2 = 0$ takes over; trichotomy on $D^2 - 4CE$ (conjugate point / node / tangent contact); modern note that the $D^2 = 4CE$ case decomposes further (cusp vs tacnode); higher jets for triple, quadruple, $k$-fold points; explicit duality with [[multiple-points-on-curves]].
- `wiki/general-equation-multiple-point.md` — §§299–302: synthetic forms for simple, double, triple, quadruple points; order consequences derived via the line-intersection bound; flagged Euler's "$r \leq n - 2$ doubles on order-$n$" claim as wrong for $n \geq 4$ relative to the modern Plücker bound $r \leq \binom{n-1}{2}$, with a precise statement of which configurations Euler's argument actually refutes (collinear ones).

Updated:

- `wiki/index.md` — added chapter 13 summary entry and a "From Chapter 13" concept block.

## 2026-05-11 — Ingested chapter14.pdf

Source: `raw/chapter14.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 14: "On the Curvature of a Curve", §§304–335). Referenced figures 55–60 (in `figures55-60.pdf`) and figures 61–67 (in `figures61-67.pdf`).

Created:

- `wiki/chapter-14-on-the-curvature-of-a-curve.md` — chapter summary; seven strands (osculating parabola → osculating circle → convexity → ellipse example → inflection by vanishing curvature → curvature at multiple points → three-genus master classification) with the closing L'Hospital's-cusps discussion.
- `wiki/osculating-curves.md` — §304: introduction; the *kiss* refinement of tangency, parallel to chapter 7's hierarchy of asymptotes.
- `wiki/osculating-parabola.md` — §§305–307: rotation $(t, u) \to (r, s)$ to normal/tangent coordinates, $r$ infinitely smaller than $s$; reduction to $s^2 = (A^2+B^2)^{3/2} r / (A^2 E - ABD + B^2 C)$; circle worked-back check $s^2 = -2 a r$.
- `wiki/osculating-circle.md` — §§308–310, §318: parabola → circle conversion via the circle $y^2 = 2ax - x^2$; the radius-of-curvature formula $R = (A^2+B^2)^{3/2}/(2(A^2 E - ABD + B^2 C))$; the "chain of circular arcs" picture; absence-of-corners corollary.
- `wiki/convexity-from-osculating-circle.md` — §§311–315: $w = m\mu$ deviation argument; the sign rule $\operatorname{sgn}((A^2 E - ABD + B^2 C)/B)$; collapsed forms in figures 57 ($B = 0$, $R = A/(2E)$), 58 ($A = 0$, $R = B/(2C)$), 59 (tangent inclined other way).
- `wiki/osculating-radius-of-ellipse.md` — §§316–317: full computation of $R = a^2 b^2 / MO^3$ for the ellipse, including the similar-triangles step that recasts the formula in terms of the central perpendicular $MO$ (figure 60); endpoint $R = b^2/a$ at the major-axis vertex.
- `wiki/inflection-by-vanishing-curvature.md` — §§319–322: when $A^2 E - ABD + B^2 C = 0$, expansion $r\sqrt{A^2+B^2} = \alpha s^2 + \beta s^3 + \cdots$; odd-leading-exponent → inflection (figure 61), even → both branches on same side (figure 62); summary table.
- `wiki/curvature-at-multiple-points.md` — §§323–331: branch-by-branch reduction $r = \alpha s^2 + \beta s^3 + \cdots$ at multiple points (figure 56); shared-tangent case I cusp $r^2 = \beta s^3$ (figure 63, infinitesimal radius); case II tangent arcs $r = f s^2, r = g s^2$ (figures 64 internal, 65 external); higher-order branches $r^j = \alpha s^n$ with parity rules and small/large radius criteria $n \lessgtr 2j$.
- `wiki/three-genera-of-local-curvature.md` — §§332–335: master trichotomy (continuous curvature / inflection / cusp); ruled-out configurations (figure 66 finite-angle corner, figure 67 smooth-cusp); L'Hospital's "cusps of the second species" with the algebraic example $y^4 - 2y^2 x - 4yx^2 - x^3 = 0$ from $y = \sqrt{x} \pm x^{3/4}$, and the §§334–335 continuation discussion.

Updated:

- `wiki/index.md` — added chapter 14 summary entry and a "From Chapter 14" concept block.

## 2026-05-11 — Ingested chapter15.pdf

Source: `raw/chapter15.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 15: "Concerning Curves with One or Several Diameters", §§336–363). Referenced figures 68–71 (in `figures68-71.pdf`), 72–75 (in `figures72-75.pdf`), and 76 (in `figures76-80.pdf`).

Created:

- `wiki/chapter-15-on-curves-with-one-or-several-diameters.md` — chapter summary in five strands (parity conditions → concurrence and angle quantization → polar Chebyshev derivation → equal parts without diameter → completeness); table of "simplest" $n$-diameter curves bounded by regular $n$-gons; framing as an implicit $C_n$ / $D_n$ symmetry classification.
- `wiki/diameter-and-center-from-equation.md` — §§337–343: reading reflective and point symmetry off the parity of exponents; the diametrically-equal vs alternately-equal distinction; the §342 two-perpendicular-diameter case (function of $x^2$ and $y^2$, even orders only).
- `wiki/concurrence-of-diameters.md` — §§344–346: bootstrap argument that any second diameter forces angle $\pi/n$ between adjacent diameters; alternating "two kinds"; no algebraic curve has two parallel diameters; the circle as the unique infinite-diameter case.
- `wiki/n-diameters-by-cos-ns.md` — §§347–354: polar derivation; $z = f(\cos ns)$ in polar form translates to a non-irrational function of $x^2 + y^2$ and $\mathrm{Re}(x+iy)^n$; explicit cases $n = 2, 3, 4, 5$; the simplest order-$n$ curves $T_n(x,y) = a(x^2+y^2)^{(n-2)/2} + \cdots + c$; regular-polygon-of-asymptotes.
- `wiki/equal-parts-without-diameter.md` — §§355–360: the imaginary-part companion using $\sin ns$ together with $\cos ns$; concrete two-, three-, four-, and $n$-equal-part forms ($xy$ for $n=2$, $3x^2 y - y^3$ for $n=3$, etc.); dropping $\sin ns$ recovers diameters.
- `wiki/classification-of-equal-parts.md` — §§361–363: completeness theorem; equilateral-triangle (figure 75) bootstrap and parallel-line (figure 76) handling of oblique cases; law-of-continuity plus the [[line-curve-intersection-bound]] forces the $\pi/n$ quantization; dichotomy table.

Updated:

- `wiki/index.md` — added chapter 15 summary entry and a "From Chapter 15" concept block.

## 2026-05-11 — Ingested chapter16.pdf

Source: `raw/chapter16.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 16: "On Finding Curves from the Properties of the Ordinate", §§364–390). Referenced figure 19 (in `figures19-22.pdf`) and figures 77–80 (in `figures76-80.pdf`).

Created:

- `wiki/chapter-16-on-finding-curves-from-properties-of-the-ordinate.md` — chapter summary; the inverse-problem perspective; five strands (Vieta basics, $n$th-power sums, conjugate-diameter ellipse property, three-ordinate Newton machinery, symmetric-abscissa invariance) with cross-references to chapters 5, 10, 15.
- `wiki/two-ordinate-sum-and-product.md` — §§364–366: the master Vieta setup; the four base cases (constant $P$ gives orthogonal diameter, linear $P$ gives oblique diameter, constant $Q$ keeps the axis off the curve, factorable $Q$ recovers the chord-rectangle property); §365 unified conic family $y^2 - nxy + x^2 = ax + by$ with $n^2$ trichotomy matching the §131 discriminant; §366 Pierre Variot's prize-winning $\pi/4$-chord rectangle equality.
- `wiki/sum-of-ordinate-powers-curves.md` — §§367–373: Newton-identity table for $PM^n + PN^n = a^n$; the master equation $(P - y)^n + y^n = a^n$ derived from "$y$ is one root, $P - y$ is the other"; alternate $y^n + (Q/y)^n = a^n$; $n = 2$ ellipse / $n = 3$ second-species cubic / $n = 4$ irrationality resolution by positive-sign choice; tables for negative integers and $n = 1/2, 1/3$.
- `wiki/ellipse-sum-of-squares-conjugate-diameter.md` — §368: $PM^2 + PN^2 = 2 CE^2$ for ellipse chords parallel to a conjugate diameter (figure 79); proof via conjugate-axis coordinates and direct identification with the $n = 2$ family; framed as forward/inverse duality between chapters 5 and 16.
- `wiki/three-ordinate-curves.md` — §§374–379: three-ordinate curves $y^3 - Py^2 + Qy - R = 0$; full Newton power-sum table for $n = 1, \ldots, 5$ and reciprocals; §376 root-sum and §377 cube-root-sum cases; §378 general quadratic-resolvent solution covering all $n$; §379 constant-perimeter / constant-area triangle from three ordinates yielding the explicit cubic.
- `wiki/relations-at-symmetric-abscissas.md` — §§380–390: $PM$ at $z$ vs $QN$ at $-z$ (figure 80); parity decomposition $y = (P+Q)/(R+S)$; equal-sum, equal-$n$th-power, equal-product families; §388 invariance principle "equation unchanged under $z \mapsto -z$ and $y \mapsto a^2/y$" as a foreshadowing of group-invariant curve classification; §389 fractional-exponent simplification; §390 order-1, 2, 3 explicit solutions.

Updated:

- `wiki/index.md` — added chapter 16 summary entry and a "From Chapter 16" concept block.

## 2026-05-11 — Ingested chapter17.pdf

Source: `raw/chapter17.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 17: "On Finding Curves from Other Properties", §§391–434). Referenced figures 81–85 (in `figures81-85.pdf`) and figures 86–87 (in `figures86-89.pdf`).

Created:

- `wiki/chapter-17-on-finding-curves-from-other-properties.md` — chapter summary; polar reformulation of chapter 16 with $z = CM, \phi = \angle ACM$; five-strand structure (one-point / two-point / sum-and-product / squared-sum-plus-conchoid / higher-symmetric-functions-plus-three-point); the headline conchoid-of-Nicomedes derivation.
- `wiki/curves-from-polar-coordinates.md` — §§391–398: setup $y/z = \sin\phi, x/z = \cos\phi$; one-intersection parity rule ($P$ odd in $\sin\phi, \cos\phi$ ↔ $P$ odd in $x/z, y/z$); order-$n$ general form $\alpha x^{n+1} + \cdots = c(Ax^n + \cdots)$; multiplicity-$(n-1)$ point at $C$; order I–IV table (line, conic-through-$C$, double-point-cubic, triple-point-quartic).
- `wiki/two-point-equation-from-fixed-point.md` — §§399–404: $z^2 - Pz + Q = 0$ with $P$ odd, $Q$ even; the master decomposition $P = Mz/L, Q = Nz^2/L$ yielding $L - M + N = 0$ ($L, M, N$ homogeneous of degrees $n+2, n+1, n$); §401–402 conic with asymptote-direction one-intersection exceptions; the multiplicity-$(n-2)$ rule at $C$.
- `wiki/sum-and-product-of-chords-from-point.md` — §§405–409: parity-driven asymmetry between sum and product; $CM + CN = a$ has no genuine solution due to $\sqrt{x^2 + y^2}$ irrationality; relaxed-intersection solutions are concentric-circle pairs; $CM \cdot CN = a^2$ gives the circle and the general family $M/N = (x^2+y^2+a^2)/a^2$.
- `wiki/constant-chord-interval-conchoid.md` — §§410–418: $CM^2 + CN^2 = 2a^2$ master equation; §§412–413 unified family $CM^2 + n\,CM\cdot CN + CN^2 = a^2$ confirming $n = 2$ impossibility and $n = -2$ as constant-interval $MN = 2c$; polar forms $z = b\cos\phi \pm c$ (three figures 83/84/85 for $b \lessgtr c$) and $z = b/\cos\phi \pm c$ = conchoid of Nicomedes (figure 86); §§417–418 conchoidal-genus generalization to arbitrary single-intersection directrix (figure 87).
- `wiki/ordinate-powers-from-fixed-point.md` — §§419–425: $CM^n + CN^n = a^n$ via the §372 trick from chapter 16; closed form $z^n = a^n L^n/(L^n + (L-M)^n)$; even-$n$ vs odd-$n$ dichotomy; §425 generalization to mixed symmetric functions; §419–420 worked $CM^2 + CM\cdot CN + CN^2 = a^2$ example.
- `wiki/three-point-equation-from-fixed-point.md` — §§426–434: $z^3 - Pz^2 + Qz - R = 0$ with $P, R$ odd and $Q$ even; rectangular form $K - L + M - N = 0$ ($K, L, M, N$ degrees $n+3, n+2, n+1, n$); multiplicity-$n$ point at $C$ on order-$(n+3)$ curve; symmetric-function constraints (§428 $pq+pr+qr = a^2$ with simplest cubic and quartic; §429 $p^2+q^2+r^2$; §§431–432 $p^4+q^4+r^4$ and simultaneous-condition seventh-order example); §434 closing note on the four-intersection generalization.

Updated:

- `wiki/index.md` — added chapter 17 summary entry and a "From Chapter 17" concept block.

## 2026-05-12 — Ingested chapter18.pdf

Source: `raw/chapter18.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 18: "On the Similarities and Affinities of Curves", §§435–456). Referenced figures 88–89 (in `figures86-89.pdf`) and figures 90–93 (in `figures90-93.pdf`).

Created:

- `wiki/chapter-18-on-the-similarities-and-affinities-of-curves.md` — chapter summary; three-part structure of thread-degree homogeneity (similar curves) → independent two-axis scaling (affine curves) → varying constants not homogeneous with the variables (infinite congruent copies along a directrix and/or rotated); closing meridian-circles example.
- `wiki/thread-constants.md` — §435: total thread-degree (variables + constants) must agree across every term of a curve equation, on pain of comparing heterogeneous magnitudes; pure-number constants exempted; purely-variable homogeneous equations represent line bundles, not curves. Algebraic backbone of the chapter's three classification statements.
- `wiki/similar-curves.md` — §§436–441, 447–448: definition by single varying constant with thread-degree homogeneity; the cubic example $y^3 - 2x^3 + ay^2 - a^2 x + 2a^2 y = 0$ (figures 88–89); $y$ as first-degree homogeneous function of $x$ and $a$; pantograph construction; tangent angles preserved, arcs linear, areas quadratic, osculating radii linear; one-parameter family fills the plane.
- `wiki/affine-curves.md` — §§442–446: independent scalings $x \mapsto X/m, y \mapsto Y/n$; affinity contains similarity ($m=n$); frame-dependence (not intrinsic to the curve) versus shared order and genus; circle-to-ellipse derivation $y^2 = 2cx - x^2 \to m^2 Y^2 = 2mn^2 cX - n^2 X^2$; two-term-equation collapse (parabola and $y^p = c^q x^r$ family) where affinity reduces to similarity.
- `wiki/infinite-copies-of-curve.md` — §§448–456: writing a single equation for infinitely many positioned copies of one curve. Stages: vertex translation along a directrix (§449, figure 90) giving $(y-A)^2 = 2c(z-a) - (z-a)^2$; arbitrary body curve (§450); pure rotation about a fixed center (§§451–452, figure 91) with $t = z\cos\alpha + y\sin\alpha - c$; full directrix + rotation (§§453–454, figure 92) with $t = (z-a)\cos\alpha - (y-A)\sin\alpha$, $u = (z-a)\sin\alpha + (y-A)\cos\alpha$; §455 equal/similar/dissimilar trichotomy; §456 meridian-circles example $y^2 = c^2 - 2az - z^2$ (figure 93).

Updated:

- `wiki/index.md` — added chapter 18 summary entry and a "From Chapter 18" concept block.

## 2026-05-12 — Ingested chapter19.pdf

Source: `raw/chapter19.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 19: "On the Intersection of Curves", §§457–485). Referenced figures 94, 95, 96 (in `figures94-98.pdf`).

Created:

- `wiki/chapter-19-on-the-intersection-of-curves.md` — chapter summary in four movements: elimination procedure for line–curve and two-curve cases (§§457–464); the phenomenon of complex intersections — real roots of the eliminant with complex ordinates — and the sufficient condition for absence (§§465–473); closed-form eliminant tables for low-degree pairs (§§474–482); the indeterminate-multiplier method as alternative to cascaded subtraction (§§483–485). Forward link to chapter 20 / Bézout.
- `wiki/intersection-of-two-curves.md` — §§457–464: master procedure (eliminate $y$, find real roots in $z$, recover ordinates from either equation); the §461 reason for eliminating rather than intersecting ordinates; degree bound on the eliminant; worked parabola-vs-circle example (§465).
- `wiki/complex-intersections.md` — §§465–473: definition (real $z$-root with complex matching $y$); the §466–468 disjoint parabola-and-circle example with figure 96; the §471–473 cubic-vs-parabola example where a spurious factor of the linearized eliminant masks complex intersections; sufficient conditions for absence (§§469–470, 473); framing as algebraic shadow of the modern Bézout-over-$\mathbb{C}$ count.
- `wiki/elimination-of-ordinate.md` — §§474–482: closed-form eliminant tables for $\deg y$ pairs $(1, 1), (1, 2), (1, 3), (1, 4), (2, 2)$ (pure-even and general), $(2, 3), (3, 3), (4, 4)$; the $(4, 4)$ cascade of brevity substitutions $A,B,C,D \mid a,b,c,d \mid E,F,G \mid H,I,h,i$ exploiting the recursive symmetries $a = D$, $G = e$, $I = h$, terminating in $Hi - Ih = 0$.
- `wiki/indeterminate-multiplier-elimination.md` — §§483–485: alternative method by multiplying each equation by a polynomial in $y$ with unknown coefficients $A, B, C, \ldots$ and $a, b, c, \ldots$, matching coefficients of every $y$-power. The count $k = m + n - 1$ forced by equating indeterminate-letter count to matching-equation count. Worked $(2, 3)$ case (§485) verifies agreement with §480 entry. Framed as the resultant via Bézout/Sylvester construction.

Updated:

- `wiki/line-curve-intersection-bound.md` — added "Generalization to two curves (chapter 19)" section linking forward to [[intersection-of-two-curves]], [[complex-intersections]], and the elimination methods; "Last updated" bumped to 2026-05-12.
- `wiki/index.md` — added chapter 19 summary entry and a "From Chapter 19" concept block.

## 2026-05-12 — Ingested chapter20.pdf

Source: `raw/chapter20.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 20: "On the Construction of Equations", §§486–505). Referenced figures 97, 98 (in `figures94-98.pdf`) and figures 99, 100 (in `figures99-102.pdf`).

Created:

- `wiki/chapter-20-on-the-construction-of-equations.md` — chapter summary in three movements: low-degree constructions (linear via two lines, quadratic via line+circle or two circles, biquadratic via circle+parabola, cubic as a limit); the $mn$ intersection bound; the general construction method via $P + Qy = 0$ as first curve.
- `wiki/construction-of-equations.md` — §§486–487, 505: the master inverse-of-chapter-19 program; spurious-roots and missing-roots caveats; map of the four sample constructions and the general parabola+conic method.
- `wiki/quadratic-by-line-and-circle.md` — §§488–491: linear via two lines (figure 97) with $z = ab(d-c)/(bc+ad)$; quadratic via line + circle (figure 98) with eliminant $(a^2+b^2)z^2 + 2(ab(b-g) - a^2 f)z + a^2(b-g)^2 + a^2 f^2 - a^2 c^2 = 0$; §490 matching of $Az^2+Bz+C = 0$; §491 simplest form $b = 0$ with center $AD = -B/(2A)$ on the axis, radius $\sqrt{B^2 - 4AC}/(2A)$; square-root-free variant with $CD = C/B$ and radius $AD + CD$.
- `wiki/quadratic-by-two-circles.md` — §492: alternative construction via two circles (figure 99); radical-axis derivation; six free constants; relegated to an aside because line + circle covers the same case with fewer parameters and the two-circle bound stops at quadratics.
- `wiki/biquadratic-by-circle-and-parabola.md` — §§493–495: circle + parabola (figure 100) realizes the quartic $z^4 - Az^3 + Bz^2 - Cz + D = 0$ via the eliminant $z^4 - 4fz^3 + (6f^2 - 4hk + 4h^2)z^2 + (4fhk - 4f^3 - 8ah^2)z + (f^2 - 2hk)^2 + 4a^2 h^2 - 4c^2 h^2 = 0$; Tschirnhaus shift removes cubic term; sign-of-$D$ trichotomy (case I positive, case II negative) with explicit parameter choices; cubic $z^3 + Bz - C = 0$ as $E = 0$ limit (Bäcker's rule).
- `wiki/intersection-product-degree-bound.md` — §§496–498: two curves of orders $m, n$ meet in at most $mn$ points; two derivations (algebraic via §§479–482 eliminant tables; geometric via complex-curve decomposition into $n$ straight lines); cumulative bounds for $(2,2), (2,3), (3,3), (4,4)$; how to factor a target degree, with the $N = 39 \to mn = 42 = 6 \cdot 7$ worked example; framing as the real-affine multiplicity-free shadow of Bézout's theorem.
- `wiki/general-construction-by-parabola-and-conic.md` — §§499–504: master method. First curve in form $P + Qy = 0$ to keep $y$ single-valued in $z$ and eliminate complex intersections; substitute $y = -P/Q$ into target to derive second curve. Worked quartic example with parabola $ay = z^2 + bz$ yields conic $a^2 y^2 + a(A - 2b)yz + (B - Ab + b^2)z^2 + Cz + D = 0$; §501 enrichment with third parameter $c$ via multiplied first equation; §502 conic-type discriminant $A^2 - 4B - 4ac$ classifies as hyperbola / parabola / ellipse; circle subcase $b = A/2$, $c = a + A^2/(4a) - B/a$; higher-degree generalization via parabolic-line first curve $y = P(z)$; §504 multiply-by-$z$ trick for awkward degrees.

Updated:

- `wiki/index.md` — added chapter 20 summary entry and a "From Chapter 20" concept block.

## 2026-05-12 — Ingested chapter21.pdf

Source: `raw/chapter21.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 21: "On Transcendental Curves", §§506–528). Referenced figures 101, 102 (in `figures99-102.pdf`), 103, 104, 105 (in `figures103-105.pdf`), 106, 107, 108 (in `figures106-108.pdf`), 109, 110 (in `figures109-110.pdf`), and 111 (in `figures111-114.pdf`).

Created:

- `wiki/chapter-21-on-transcendental-curves.md` — chapter summary in five clusters (definition / intercendental / complex-exponent; logarithmic curve and paradoxes; exponentials; circular-arc genus; spirals); tabular index of all sections with figure references.
- `wiki/transcendental-curves.md` — §§506–508, 511: the §506 definition; §508 non-irrational criterion; the §511 complex-exponent example $2y = x^i + x^{-i} = 2\cos\log x$ via the §138 Book I identity.
- `wiki/intercendental-curves.md` — §§509–510: Leibniz's term for irrational-exponent curves like $y = x^{\sqrt 2}$; algebraic approximations of orders 3, 7, 17, 41, 99, …; infinite-order limit; exact construction $\log y = \sqrt 2 \log x$.
- `wiki/logarithmic-curve.md` — §§512–514: $y = ae^{x/b}$, arithmetic-to-geometric correspondence (figure 101); origin-invariance under translation; the constant-subtangent derivation $PT = b$ via the series for $e^{u/b}$.
- `wiki/discrete-points-below-asymptote.md` — §§515, 517: parity anomaly. Even-denominator $x/b$ gives a negative second root; dense scatter of isolated points below the asymptote; same anomaly on $y = (-1)^x$ producing two horizontal lines filled with dense discrete points. Paradox impossible for algebraic curves.
- `wiki/infinite-logarithms-paradox.md` — §516: every number has infinitely many logarithms; from $-1 = 1/(-1)$ we get $\log(-1) = -\log(-1)$ but $\log(-1) \neq 0$; cube-roots-of-unity give three values for $a/3$; resolution via the infinite-degree expansion $a = e^z = 1 + z + z^2/2 + \cdots$.
- `wiki/exponential-curves.md` — §518: $y = x^x$ (figure 102); assigned to logarithmic genus via $m\log y = x\log x$; minimum at $x = 1/e \approx 0.368$, $y \approx 0.692$; discrete-point shadow on negative axis (same anomaly as logarithmic curve); abrupt termination at $B$.
- `wiki/implicit-exponential-curve.md` — §519: $z^y = y^z$ (figure 103). Diagonal $y = z$ is one component. Substitution $y = tz$ yields the parametric branch $z = (1+1/u)^u$, $y = (1+1/u)^{u+1}$ asymptotic to the axes and meeting the diagonal at $(e, e)$. Rational solutions $(2, 4), (9/4, 27/8), (64/27, 256/81), \ldots$ dense on the branch.
- `wiki/sine-line.md` — §520: $y/a = \arcsin(x/c)$ (figure 104); Leibniz's name; infinitely-multi-valued $y$-values $\{as, a(\pi-s), a(2\pi+s), \ldots\}$ on every vertical line; identical pieces of height $\pi a$; period $2\pi a$; same curve = cosine line up to $\pi a/2$ translation.
- `wiki/tangent-and-secant-lines.md` — §521: $y = \arctan x$ (infinitely many parallel horizontal asymptotes); $y = \arcsec x$ (infinitely many branches each going to infinity, $|x| \geq 1$). Brief siblings of the sine line.
- `wiki/cycloid.md` — §§521–522 (figure 105): rolling-circle construction with tracing point at distance $b$ from center on extended diameter. Master equation $y = \sqrt{2bx - x^2} + a\arcsin(\sqrt{2bx - x^2}/b)$, centered form $y = \sqrt{b^2 - t^2} + a\arccos(t/b)$; three species (ordinary $b = a$, curtate $b > a$, prolate $b < a$); deferral of brachistochrone/tautochrone properties to integral calculus.
- `wiki/epicycloid-and-hypocycloid.md` — §§523–524 (figure 106): circle of radius $a$ rolling on outside (or inside, $a < 0$) of stationary circle of radius $c$; parametric $z = (a+c)\cos(s/c) + b\cos((a+c)s/(ac))$ and $y$ analogue; algebraic iff $(a+c)/a$ rational; special case $b = -(a+c), c = 2a$ yields the explicit sextic $(z^2+y^2)^3 - 2f^2(z^2+y^2)^2 + f^4 z^2 = 0$ with $f^2 = 18a^2$.
- `wiki/arccos-log-curve.md` — §525 (figure 107): $y = \arccos\log z$, equivalently $z = e^{\arccos y}$. Axis crossings at $e^{(2n+1)\pi/2}$ — geometric progression with ratio $e^\pi$; tangent-point geometric progression on parallel lines $y = \pm 1$; **finite-interval asymptote $BC$** instead of an infinite line — the curve's transcendental signature.
- `wiki/spirals.md` — §526 (figure 108): general polar setup $z = CM$, $s = \angle ACM$; multi-valued substitution $s + 2k\pi$ producing infinitely many curve-on-radius intersections; bridge to chapter 17's [[curves-from-polar-coordinates]] setup; four-example catalogue.
- `wiki/spiral-of-archimedes.md` — §526 (figure 109): $z = as$; tangent at $C$ along axis; perpendicular axis $BCB^{-1}$ is a diameter; right-angle crossings of both axes; coiling spacing $2\pi a$.
- `wiki/hyperbolic-and-lemniscate-spirals.md` — §527 (figure 110): hyperbolic spiral $z = a/s$ (John Bernoulli's name, by analogy with the hyperbola's straight-line asymptote at infinite distance); square-root variant $z = a\sqrt s$ with double-valued arms; lemniscate spiral $z = a\sqrt{n^2 - s^2}$, bounded figure-eight $ACBCA$ tangent to two lines making angle $\pm n$ with the axis at $C$.
- `wiki/logarithmic-spiral.md` — §528 (figure 111): $s = n\log(z/a)$, equivalently $z = ae^{s/n}$. **Equiangular** property derived from $LN = z(v/n + v^2/(2n^2) + \cdots) \Rightarrow ML/LN \to n$ as $v \to 0$; constant angle $\arctan n$ between every radius and the curve; semi-rectangular ($\pi/4$) for $n = 1$. The single transcendental-equation spiral Euler distinguishes.

Updated:

- `wiki/algebraic-and-transcendental-curves.md` — added forward link to [[transcendental-curves]] and [[chapter-21-on-transcendental-curves]] noting that the chapter-1 sketch is fully developed in chapter 21; "Last updated" bumped to 2026-05-12.
- `wiki/index.md` — added chapter 21 summary entry and a "From Chapter 21" concept block.

## 2026-05-12 — Ingested chapter22.pdf (final chapter of Book II)

Source: `raw/chapter22.pdf` (Euler, *Introductio in analysin infinitorum*, Book II, Chapter 22: "On the Solution to Several Problems Pertaining to the Circle", §§529–540). Referenced figures 112, 113, 114 (in `figures111-114.pdf`) and figures 115, 116, 117, 118 (in `figures115-118.pdf`). Source ends "END OF THE SECOND BOOK."

Created:

- `wiki/chapter-22-on-the-solution-to-several-problems-pertaining-to-the-circle.md` — chapter summary; the nine-problem table, the master constant $s_0 = 42^\circ\,20'\,47''\,14'''$ for Problems I/III/IV, the algorithm rotation (false position eight times; series inversion once for Problem IX), and the §540 closing remark.
- `wiki/false-position-method.md` — regula falsi. Bracket/interpolate/iterate; log-table evaluation via the constants $1.7581226$ (degrees), $3.5362739$ (minutes), $5.3144251$ (seconds); worked Problem-I pass; why the method succeeds on these monotone, near-linear transcendental equations; sexagesimal convergence rate.
- `wiki/arc-equals-cosine.md` — Problem I (§531). Trinity of reductions: III via $u = s - 45^\circ$ doubled, IV via $u = s - 90^\circ$; full false-position trace; the Dottie-number identification.
- `wiki/equal-area-bisection-problems.md` — Problems II, III, IV (§§532–534, figures 112, 113, 114). Problem II ($s = \sin 2s$, $s = 54^\circ\,18'\,6''\,52'''\,43''''\,33'''''$, six-sexagesimal-digit precision); III and IV reductions to Problem I; reduction-map table.
- `wiki/circle-trisection-by-chords.md` — Problem V (§535, figure 115). $s - \sin s = 120^\circ$, substitution $u = s - 120^\circ$ to $u = \sin(60^\circ - u)$; why this doesn't reduce to Problem I (the $\pi/2$ vs $2\pi/3$ shift distinction); $u = 29^\circ\,16'\,27''$, chord $1.9285340$.
- `wiki/arc-equals-versine-plus-sine.md` — Problem VI (§536, figure 116). Full trig-reduction derivation $1 + \cos s + \sin s = 2\sqrt 2 \cos\tfrac{s}{2}\cos(45^\circ - \tfrac{s}{2})$; false-position trace; the $DE = 0.6665578$ vs $\tfrac23$ near-miss that grounds §540.
- `wiki/arc-equals-half-tangent.md` — Problem VII (§537, figure 117). $2s = \tan s$, $s = 66^\circ\,46'\,54''\,14'''$; geometric reading via sector-vs-triangle areas; contrast with Problem IX's all-quadrants $s = \tan s$.
- `wiki/chord-extension-equal-arc.md` — Problem VIII (§538, figure 118). $s\sin\tfrac{s}{2} = 1$ from similar-triangles proportion; $AE = 84^\circ\,53'\,38''\,51'''$; connection to involute/cycloid constructions noted. Flagged a sketch derivation of the similar-triangles step (Euler's diagram-driven proportion is reproduced via the resulting equation rather than re-derived in full).
- `wiki/arcs-equal-to-tangents-series.md` — Problem IX (§539). Quadrant-by-quadrant root count; series-inversion derivation of the asymptotic expansion $s_n = (2n+1) \cdot 90^\circ - 131313''/(2n+1) - 35479''/(2n+1)^3 - \cdots$; full ten-row table $1 \cdot 90^\circ - 90^\circ$ through $19 \cdot 90^\circ - 1'\,55''\,16'''$; why series is preferred over false position for this family.
- `wiki/quadrature-commensurability-remark.md` — §540, the closer. The if-DE-had-been-$\tfrac23$ thought experiment; the three-claim parse (method-completeness, commensurability-would-settle-quadrature, impossibility-plausible-but-unproven); Lindemann (1882) settling the wager 134 years later.

Updated:

- `wiki/index.md` — added chapter 22 summary entry and a "From Chapter 22" concept block.

## 2026-05-12 — Ingested appendix.pdf, appendix1.pdf, appendix2.pdf, appendix3.pdf

Source: `raw/appendix.pdf` (title page only, "APPENDIX on SURFACES"); `raw/appendix1.pdf` (Appendix Chapter I "On the Surfaces of Solids", §§1–25); `raw/appendix2.pdf` (Appendix Chapter II "On the Intersection of a Surface and an Arbitrary Plane", §§26–51); `raw/appendix3.pdf` (Appendix Chapter III "On Sections of Cylinders, Cones, and Spheres", §§52–85). Referenced figures 119, 120 (in `raw/figures119-120.pdf`), 121–123 (in `raw/figures121-123.pdf`), 124–127 (in `raw/figures124-127.pdf`), 128–130 (in `raw/figures128-130.pdf`), 131–132 (in `raw/figures131-132.pdf`), 133–134 (in `raw/figures133-134.pdf`), 135–137 (in `raw/figures135-137.pdf`), 138, 139 (in `raw/figures138-141.pdf`).

Created:

- `wiki/appendix-1-on-the-surfaces-of-solids.md` — chapter summary; three-coordinate apparatus, algebraic/transcendental and single/multi-valued dichotomies, diametral planes by parity, eight octants and region symmetries.
- `wiki/surface-coordinates-and-equation.md` — §§3–12: the three-coordinate framework $(AP=x, PQ=y, QM=z)$ in figure 119; multi-valued surfaces via $z^2 - Pz + Q = 0$, $z^3 - Pz^2 + Qz - R = 0$; six coordinate orderings; $AM = \sqrt{x^2+y^2+z^2}$.
- `wiki/algebraic-and-transcendental-surfaces.md` — §§6–7: $z = x\log y, z = y^x, z = y\sin x$ as the canonical transcendental examples; one-paragraph lift of Book II's chapter-1 dichotomy.
- `wiki/diametral-plane.md` — §§13–14: even-exponent criterion → bisecting plane; the sphere has all three planes diametral; 3D analogue of [[diameter-and-center-from-equation]].
- `wiki/octants-and-region-symmetries.md` — §§15–25: eight regions $PQR, PQr, \ldots, pqr$ (figure 120); conjugate/disjoint/opposite relations (§§17–18); single-variable parity rules giving 4 mirror pairs (§19); joint-degree parity rules giving 4 rotation pairs (§20); combined-conditions 4- and 8-fold congruences (§§21–24); §25 substitution test.
- `wiki/appendix-2-on-the-intersection-of-a-surface-and-an-arbitrary-plane.md` — chapter summary; principal-plane and parallel-section method, genus catalogue (cylindrical/prismatic, conical/pyramidal, $Z(z)$-unified, turned, triangular, axial), §§47–50 general oblique substitution, §51 quadric → conic sections.
- `wiki/sections-by-coordinate-planes.md` — §§26–31: sphere worked example (§28); parallel-plane stack (§§29–30); congruent-section ↔ missing-variable equivalence (§31).
- `wiki/cylindrical-and-prismatic-surfaces.md` — §§32–33: one-variable-absent construction (figure 122); circle/ellipse/polygon bases; genus table positioning relative to cones, $Z(z)$, and turned solids.
- `wiki/conical-and-pyramidal-surfaces.md` — §§34–38: homogeneous equation → sections-similar-and-proportional-to-distance (figure 123); unified $Z(z)$-generalization makes cones and cylinders one family (with the cylinder as cone with vertex at infinity, §38).
- `wiki/surfaces-of-revolution.md` — §39: turned (lathed) solids with $Z(z)^2 = x^2 + y^2$; cone, cylinder, sphere as the three canonical profile choices.
- `wiki/triangular-section-solids.md` — §§40–44: Wallis's wedge-cone (figure 124) $z = c - cy/P$; right-triangle sections on a curve (figure 125) $Pz + Qy = PQ$; affine-section solids (figure 126) lifting [[affine-curves]] to one dimension up.
- `wiki/axial-section-solids.md` — §§45–46: equation $z = T + S$ with $T$ linear in $y, z$ (figure 127); §46 axial-section substitution $y = v\cos\phi, z = v\sin\phi$; cone and cylinder as special cases.
- `wiki/oblique-plane-section-method.md` — §§47–50 (and §§84–85): master substitution $x = t\cos\theta + v\cos\phi\sin\theta, y = v\cos\phi\cos\theta - t\sin\theta - f, z = v\sin\phi$; §50 algebraic-surface ↔ algebraic-section invariance with degree preserved or dropped; lifts [[degree-invariance]] one dimension up.
- `wiki/general-quadric-surface.md` — §51: linear surface = plane (every section a line); quadric in $x, y, z$ has every plane section of order $\leq 2$; corollary of [[oblique-plane-section-method]] §50.
- `wiki/appendix-3-on-sections-of-cylinders-cones-and-spheres.md` — chapter summary; algebraic Apollonius worked surface by surface; §64 theorem, §73 parabola condition, §74 subcontrary circle, §75 hyperbola.
- `wiki/cylinder-sections.md` — §§52–67: right/scalene cylinders (§52); equation $a^2 c^2 = a^2 y^2 + c^2 x^2$ (§53, figure 130); parallel-to-conjugate-axis ellipse with semiaxes $a/\cos\phi, c$ (§§55–56) and subcontrary circle at $\cos\phi = a/c$ (§57); general oblique section (§§58–63) with §64 *theorem* $aD \cdot eD = ac/\cos\phi$; §§65–67 reformulation in figure 133.
- `wiki/cone-sections.md` — §§68–80: cone $m^2 n^2 z^2 = m^2 y^2 + n^2 x^2$ (§68, figure 134); sections perpendicular to a base axis are hyperbolas (§69); §§70–71 hyperbolic oblique-to-axes case (figure 135); §§72–75 oblique-to-axis-perpendicular-to-$AB$ case (figure 136) with parabola/ellipse/hyperbola trichotomy by sign of $(\cos\phi)^2 - m^2(\sin\phi)^2$ (parabola at $\tan\phi = 1/m$); §74 subcontrary circle $\sin\phi = \sqrt{n^2-m^2}/(n\sqrt{1+m^2})$; §75 equilateral hyperbola; §§76–80 general oblique section (figure 137).
- `wiki/sphere-sections.md` — §§81–85: $x^2 + y^2 + z^2 = a^2$ section by plane $(f, \phi)$ is a circle of radius $\sqrt{a^2 - f^2 \sin^2\phi}$ centered at the foot of the perpendicular from $C$ (§§81–83, figure 138); §§84–85 closing re-derivation of the universal oblique-section algorithm (figure 139), ending the Appendix.

Updated:

- `wiki/index.md` — added "Appendix on Surfaces" chapter-summary block and three "From Appendix Chapter X" concept blocks.
- `wiki/algebraic-and-transcendental-curves.md` — added forward link to [[algebraic-and-transcendental-surfaces]] and mention of the Appendix's lift of the dichotomy.

## 2026-05-12 — Ingested appendix4.pdf, appendix5.pdf, appendix6.pdf

Source: `raw/appendix4.pdf` (Appendix Chapter IV "On the Change of Coordinates", §§86–100); `raw/appendix5.pdf` (Appendix Chapter V "On Second Order Surfaces", §§101–130); `raw/appendix6.pdf` (Appendix Chapter VI "On the Intersection of Two Surfaces", §§131–152 — closing Book II). Referenced figures 140, 141 (in `raw/figures138-141.pdf`), 142–144 (in `raw/figures142-144.pdf`), 145–147 (in `raw/figures145-147.pdf`), 148, 149 (in `raw/figures148-149.pdf`).

Created:

- `wiki/appendix-4-on-the-change-of-coordinates.md` — chapter summary; three-stage rigid-motion construction (translation §87, in-plane rotation §§88–89, out-of-plane tilt §90, full composition §§91–92 with six free constants — Euler angles); degree invariance §94; first-order surfaces are planes §§96–98; plane-inclination angles §§99–100.
- `wiki/change-of-coordinates-3d.md` — §§86–92: master substitution. Three layers — origin translation $(x,y,z) \mapsto (t\pm a, u\pm b, v\pm c)$, in-plane rotation by $\zeta$ in the $xy$-plane (figure 140), tilt of $xy$-plane about $AP$ by $\eta$ (figure 141), and final §92 composition with six arbitrary constants $a, b, \zeta, \eta, \theta, f, g, h$. 3D lift of [[coordinate-transformations]].
- `wiki/degree-invariance-surfaces.md` — §§93–96: total degree is invariant under every change of coordinates; sphere stays second-degree; sections of order-$n$ surface have order $\le n$, recovering [[oblique-plane-section-method]] §50 from a higher vantage. 3D lift of [[degree-invariance]].
- `wiki/plane-inclination-angles.md` — §§97–100: first-order surfaces are exactly planes (3D lift of [[straight-line-equation]]); for $\alpha x + \beta y + \gamma z = a$, inclination angles to the three coordinate planes have tangents $-\sqrt{\alpha^2+\beta^2}/\gamma$, $-\sqrt{\alpha^2+\gamma^2}/\beta$, $-\sqrt{\beta^2+\gamma^2}/\alpha$ — direction cosines via figure 142.
- `wiki/appendix-5-on-second-order-surfaces.md` — chapter summary; the master tool is the **asymptotic cone** (homogeneous degree-2 part); canonical reduction $Ap^2 + Bq^2 + Cr^2 + K = 0$; six genera with figures 143–147 (ellipsoid, elliptic hyperboloid, hyperbolic hyperboloid, elliptic paraboloid, parabolic hyperboloid, parabolic cylinder); §§127–128 algorithm; §§129–130 higher-order outlook.
- `wiki/asymptotic-cone.md` — §§104–107: $\alpha z^2 + \beta yz + \gamma xz + \delta y^2 + \epsilon xy + \zeta x^2 = 0$ as the cone with vertex at origin governing the surface's behaviour at infinity. Real vs complex vs degenerate distinguish the genera. 3D analogue of [[branches-at-infinity]].
- `wiki/bounded-quadric-criterion.md` — §§108–112: four conditions for boundedness — $4\alpha\zeta > \gamma^2$, $4\alpha\delta > \beta^2$, $4\delta\zeta > \epsilon^2$, and $\alpha\epsilon^2 + \delta\gamma^2 + \zeta\beta^2 < \beta\gamma\epsilon + 4\alpha\delta\zeta$. The equality case in the fourth gives the intermediate "borderline" that splits Genera 4, 5, 6 by linear-factor structure.
- `wiki/quadric-canonical-form.md` — §§113–115: rotation kills cross-terms $D = E = F = 0$, translation kills linear terms, yielding $Ap^2 + Bq^2 + Cr^2 + K = 0$ with three mutually perpendicular diametral planes through a center (possibly at infinity for paraboloid/cylinder cases). 3D lift of [[principal-axes-and-foci]].
- `wiki/ellipsoid.md` — §§116–118, figure 143: Genus 1, $Ap^2+Bq^2+Cr^2 = a^2$ with all $A, B, C > 0$. Semiaxes $a/\sqrt{A}, a/\sqrt{B}, a/\sqrt{C}$. Three species: sphere (all equal), spheroid (prolate/oblate when two equal), triaxial ellipsoid. The only bounded genus.
- `wiki/elliptic-and-hyperbolic-hyperboloids.md` — §§119–122, figures 144–145: Genus 2 = elliptic hyperboloid $Ap^2+Bq^2-Cr^2 = a^2$ (one negative coefficient, one ellipse + two hyperbola sections, circumscribes its asymptotic cone); Genus 3 = hyperbolic hyperboloid $Ap^2-Bq^2-Cr^2=a^2$ (two negatives, two hyperbola sections + one complex section, inscribed in its asymptotic cone); both collapse to the cone at $a = 0$.
- `wiki/paraboloids-and-parabolic-hyperboloid.md` — §§123–125, figures 146–147: Genus 4 = elliptic paraboloid $Ap^2+Bq^2 = ar$ with two complex asymptotic planes (center at infinity); cylinder species at $a=0$, parabolic cone at $A=B$. Genus 5 = parabolic hyperboloid $Ap^2-Bq^2 = ar$ with two real intersecting asymptotic planes — the modern saddle surface; hyperbolic cylinder at $a=0$.
- `wiki/parabolic-cylinder-quadric.md` — §126: Genus 6, $Ap^2 = aq$. Double asymptotic plane. Quasi-species $a=0$: two parallel planes — analogue of two parallel lines as degenerate parabola in conic classification.
- `wiki/quadric-classification-algorithm.md` — §§127–128: decision tree reading the genus from the original equation. Same four expressions partition $\mathbb{R}^9$-coefficient-space into the six genera. Genera 2 and 3 are harder to distinguish from a generic equation; canonical reduction settles it.
- `wiki/higher-order-surface-cones.md` — §§129–130: brief preview. Third-degree homogeneous part either factors (asymptotic planes plus possibly second-order cone) or doesn't (third-order asymptotic cone, with much greater variety than second-order); no third-order surface is bounded (since odd-order curves are unbounded).
- `wiki/appendix-6-on-the-intersection-of-two-surfaces.md` — chapter summary; non-planar curves need two equations; projection by elimination (figure 148); tangency by double roots (sphere–plane, cone–sphere); tangent plane from two perpendicular section tangents (figure 149); Bezout bound $mn$ on projection order; closing planar-intersection example. The closing sentence of Book II.
- `wiki/non-planar-curves-by-projection.md` — §§131–136: skew curves need two equations in $(x, y, z)$; projection $E(x, y) = 0$ by eliminating $z$, with curve point $M$ mapped to its foot $Q$ on the plane $BAC$ (figure 148); two projections together reconstruct the space curve.
- `wiki/intersection-of-two-surfaces.md` — §§137–138: master elimination procedure for the projection onto any coordinate plane. Surface ∩ plane is the special case $\alpha z + \beta y + \gamma x = f$ — substituting $z = (f - \beta y - \gamma x)/\alpha$ recovers [[oblique-plane-section-method]].
- `wiki/tangency-of-surfaces.md` — §§139–146: tangency = coincident intersections, read off the eliminant's double-root / perfect-square structure. Sphere–plane tangent at $f = a\sqrt{\alpha^2+\beta^2+\gamma^2}$ with tangent point $(\gamma a, \beta a, \alpha a)/\sqrt{\alpha^2+\beta^2+\gamma^2}$. Cone–sphere tangent along a circle for right cones at $f = a\sqrt{1+n}$ with $z = a/\sqrt{1+n}$; tangent at two isolated points for scalene cones.
- `wiki/tangent-plane-to-surface.md` — §§147–149, figure 149: tangent plane at $M$ from the tangents to two perpendicular sections through $M$. Subtangents $QS = s, QT = t$ give trace slope $\tan(\angle AXS) = t/s$, plane inclination $\tan(\angle MRQ) = z\sqrt{s^2+t^2}/(st)$, normal $MN$ with $PV = z^2/s, NW = z^2/t$. Implicit-function-theorem computation of $\nabla F$ two centuries early.
- `wiki/bezout-bound-surfaces.md` — §150: projection of intersection of surfaces of orders $m, n$ has order $\le mn$. 3D lift of [[intersection-product-degree-bound]]. Modern Bezout in projective space gives equality counting multiplicities.
- `wiki/planar-intersection-condition.md` — §§151–152: the intersection lies in a plane iff both surface equations imply a common linear relation. Worked example: right cone $z^2 = x^2 + y^2$ and elliptic hyperboloid $z^2 = x^2 + 2y^2 - 2ax - a^2$ → subtracting gives $y^2 = 2ax + a^2$ and $z = x + a$, so the intersection (a parabola in space) lies in the plane $z = x + a$. Closes Book II with the remark "these two books have prepared the way for [analysis of the infinite]."

Updated:

- `wiki/index.md` — added chapter-summary entries for appendix chapters 4, 5, 6 and three new "From Appendix Chapter X" concept blocks.

## 2026-05-12 — Lint pass

Audited all 178 wiki pages. Fixed:

- `chapter-20-on-the-construction-of-equations.md` — repaired broken link `[[Complex-intersections]]` → `[[complex-intersections]]` (capitalized target did not resolve).
- `chapter-3-on-the-classification-of-algebraic-curves-by-orders.md`, `chapter-4-on-the-special-properties-of-lines-of-any-order.md`, `complex-curves.md`, `coordinate-transformations.md`, `curve-through-given-points.md` — corrected source citations: the bogus `figures.pdf` (which doesn't exist in `raw/`) replaced with the actual split files (`figures15-18.pdf` for figures 16–18; `figures6-10.pdf` + `figures11-14.pdf` for figures 7–11).

Leftover observations not acted on: `**Last updated**` field has mixed trailing-period style across pages (cosmetic); `raw/appendix.pdf` is unused (likely a duplicate of the six split `appendixN.pdf` files).

## 2026-05-12 — Figure plates ingested

Converted all 40 `raw/figures*.pdf` plates to PNG with `pdftoppm -r 150 -png -singlefile` and placed them in `wiki/figures/` (≈ 1.5 MB total). Added `*.png` to `/Users/stefanos.levantis/Documents/org-notes/.gitattributes` so plates are LFS-tracked alongside the source PDFs.

Embedded each plate in the wiki pages that reference its figures (117 pages updated). Embeds live in a `## Figures` section just before `## Related pages`, marked with `<!-- figures: auto-embedded -->` so the script can re-run idempotently. Created `wiki/figures.md` as a single browse page listing all 40 plates and added it to `wiki/index.md` under a new "Figures" section.

Figure number → plate mapping comes from the filename ranges (e.g. `figures19-22.png` covers Figures 19–22). Page-side detection uses the regex `[Ff]igure[s]?|[Ff]ig\.?` followed by integers, ranges (`19–22` or `19-22`), and comma-separated lists, capped at 200 to avoid stray section numbers.
