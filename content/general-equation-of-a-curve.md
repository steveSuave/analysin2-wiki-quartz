# General Equation of a Curve

**Summary**: The single equation in two coordinates $t, u$ obtained by substituting the full rigid motion $x = mu + nt - f$, $y = nu - mt - g$ (with $m^2 + n^2 = 1$) into a curve's equation. It contains four free parameters $f, g, m, n$ and therefore subsumes every equation of the curve in any orthogonal coordinate system. Equivalence of two equations — i.e., whether they represent the same curve — reduces to solving for these parameters.

**Sources**: chapter2.pdf

**Last updated**: 2026-04-24

---

## Definition (§35)

Given a curve $LM$ and any one equation for it in orthogonal coordinates $x, y$, the substitution

$$
x = mu + nt - f, \qquad y = nu - mt - g, \qquad m^2 + n^2 = 1
$$

produces an equation in $t, u$ that holds in any rotated-and-translated orthogonal coordinate system (see [[coordinate-transformations]]). Since no axis $rs$ "lying in the same plane with the curve can be conceived which is not included in this last determination" (source: chapter2.pdf, §35), every possible orthogonal equation of $LM$ appears as a specialization. For this reason Euler calls the resulting equation in $t, u, f, g, m, n$ the **general equation** of the curve.

The general equation is not a new equation in the usual sense — it is the original equation with four auxiliary symbols held formal, to be specialized by choice.

## Deciding whether two equations represent the same curve (§36)

Suppose we are handed two equations — one in $x, y$, one in $t, u$ — and we want to know if they define the same curve. The recipe:

1. In the first equation substitute $x = mu + nt - f$ and $y = nu - mt - g$ (with $m^2 + n^2 = 1$).
2. Ask whether the resulting equation (now in $t, u$, with formal parameters $f, g, m, n$) is proportional to the second equation for some choice of those parameters.
3. If yes, the two equations describe the same curve; if no, they describe different curves.

This is Euler's answer to the problem he flagged at §24. It is decisive but "rather tedious" (§38), so for equations of high degree he relies on shortcuts — in particular degree invariance; see [[degree-invariance]].

## Worked example (§36)

Claim: $y^2 - ax = 0$ and $16 u^2 - 24 t u + 9 t^2 - 55 a u + 10 a t = 0$ describe the same curve, even though they look unrelated.

**Substitute** $x = mu + nt - f$, $y = nu - mt - g$ into $y^2 - ax = 0$:

$$
n^2 u^2 - 2 m n t u + m^2 t^2 - 2 n g u + 2 m g t + g^2 - m a u - n a t + a f = 0.
$$

**Scale to match the leading quadratic terms.** Multiply the above by $n^2$ and the target equation by $16$, so both have a leading $16 n^2 u^2$ term:

$$
\text{(transformed)} \quad 16 n^2 u^2 - 32 m n t u + 16 m^2 t^2 - 32 n g u + 32 m g t + 16 g^2 - 16 m a u - 16 n a t + 16 a f = 0,
$$

$$
\text{(target)} \quad 16 n^2 u^2 - 24 n^2 t u + 9 n^2 t^2 - 55 n^2 a u + 10 n^2 a t = 0.
$$

**Match the quadratic coefficients.** From $tu$: $32 m n = 24 n^2$, i.e. $4 m = 3 n$. From $t^2$: $16 m^2 = 9 n^2$, consistent with the same ratio. With $m^2 + n^2 = 1$:

$$
m = \tfrac{3}{5}, \qquad n = \tfrac{4}{5}.
$$

**Match the linear coefficients.** The $u$-coefficient gives $32 n g + 16 m a = 55 n^2 a$, and the $t$-coefficient gives $32 m g - 16 n a = -10 n^2 a$. Solving each for $g$,

$$
g = \frac{55 n a}{32} - \frac{m a}{2 n} = \tfrac{11a}{8} - \tfrac{3a}{8} = a,
$$

$$
g = \frac{5 m^2 a}{16 m} + \frac{n a}{2 m} = \tfrac{a}{3} + \tfrac{2a}{3} = a.
$$

The two values agree, so the linear terms match.

**Match the constant.** The transformed equation has constant $16 g^2 + 16 a f = 16 a^2 + 16 a f$, the target has constant $0$. This gives $f = -a$. Since $f$ was not previously determined, no conflict arises.

With $m = 3/5$, $n = 4/5$, $g = a$, $f = -a$ the two equations agree up to the overall factor $n^2 = 16/25$ (absorbed by the $n^2$-vs-$16$ scaling), so they define the same curve (source: chapter2.pdf, §36).

Geometrically: the target equation is the semicubical/parabolic curve $y^2 = ax$ (a parabola with axis along the $x$-direction) viewed from an orthogonal coordinate system rotated by angle $\arctan(3/4)$ and translated by $(f, g) = (-a, a)$.

## When equations *must* be different

If two equations pass the degree check (see [[degree-invariance]]) they may or may not be equivalent — one must run the full substitution to decide. But if they fail the degree check, they cannot be equivalent. This is the cheap half of the decision problem and is how Euler usually proceeds in practice.

## Related pages

- [[chapter-2-on-the-change-of-coordinates]]
- [[coordinate-transformations]]
- [[degree-invariance]]
- [[straight-line-equation]]
- [[oblique-coordinates]]
