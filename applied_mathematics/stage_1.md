# Stage 1 — Single-Variable Calculus and Linear Algebra

## Purpose

A rigorous second pass through the two subjects everything else rests on. You have seen both before. This time the emphasis is different:

- **Calculus, as Piskunov does it:** clear derivations of the standard theorems (Rolle, the mean value theorem, Cauchy, L'Hôpital, Taylor's formula, the fundamental theorem), solid technique, and applications to geometry and mechanics. The foundations underneath are proved in Stage 4: the axioms of $\mathbb{R}$, the intermediate and extreme value theorems from completeness, the construction of the integral and uniform convergence.
- **Linear algebra, as Axler does it:** vector spaces and linear maps first. Matrices are only representations of maps in a chosen basis. The track builds to the spectral theorem and the SVD, and finishes with the matrix exponential as a bridge to Stage 3.

Expected duration: **5–7 months**. The 24-week schedule below is the fast end; stretch it freely.

## Before You Start

You should have finished Stage 0 (see "Ready for Stage 1" in **stage_0.md**). In particular, you should be comfortable with:

- reading and writing proofs, including induction and contradiction (Set A);
- manipulating inequalities, including the triangle and Cauchy–Schwarz inequalities (Set B);
- complex numbers in polar form, and Euler's formula (Set C).

## How to Split the Week

Run both tracks in parallel, about 3.5 hours a week each:

| Activity | Calculus | Linear Algebra |
|---|---:|---:|
| Reading and reconstructing proofs | 1 hour | 1 hour |
| Exercises | 2 hours | 2 hours |
| Programming experiment | 30 minutes | 30 minutes |

If one track stalls, it's fine to pause the other for a week and concentrate.

## Books

- *Differential and Integral Calculus* (2 vols.) — N. Piskunov. Main calculus text. Volume 1 covers most of the track; the chapter on series in Volume 2 covers the last block. Chapters are cited by topic below, because the numbering differs between editions.
- *Linear Algebra Done Right* (4th ed.) — Sheldon Axler. Main linear algebra text, free online.
- *Introduction to Linear Algebra* — Gilbert Strang. Computation, least squares, SVD and applications.
- *Problems in Mathematical Analysis* — B. P. Demidovich. The main calculus problem source; it follows the same order as Piskunov. It gives answers, not worked solutions.

---

# Week 1 — Entry Check

Before starting, work through Sets D and E below without notes and grade them as in Stage 0 (Pass / Shaky / Fail). This is a baseline, not a gate: Stage 1 re-teaches all of it. Use the result to decide where to move quickly and where to slow down.

## Set D — Single-Variable Calculus

1. Using the $\varepsilon$–$\delta$ definition, prove $\lim_{x \to 2} x^2 = 4$.
2. Compute $\displaystyle\lim_{x \to 0} \frac{\sin x - x}{x^3}$.
3. Use the mean value theorem to prove $|\sin a - \sin b| \le |a - b|$ for all real $a, b$.
4. Compute $\displaystyle\frac{d}{dx}\, x^x$ and $\displaystyle\frac{d}{dx} \int_0^{x^2} \sin(t^2)\,dt$.
5. Evaluate $\displaystyle\int_0^1 x \ln x \, dx$. Explain why it is an improper integral and why it converges.
6. Find the degree-4 Taylor polynomial of $\cos x$ at $0$, and bound the error on $[-\tfrac12, \tfrac12]$ using the remainder term.
7. Decide whether each series converges, and justify your answer:
   - $\sum_{n \ge 2} \dfrac{1}{n \ln n}$
   - $\sum_{n \ge 2} \dfrac{1}{n (\ln n)^2}$
   - $\sum_{n \ge 1} \dfrac{(-1)^n}{\sqrt{n}}$ (absolutely or conditionally?)
   - $\sum_{n \ge 1} \dfrac{n!}{n^n}$
8. Find the radius of convergence of $\displaystyle\sum_{n \ge 0} \frac{n^2 x^n}{3^n}$.

## Set E — Linear Algebra

1. For the matrix
   $$A = \begin{pmatrix} 1 & 2 & 1 & 0 \\ 2 & 4 & 0 & 2 \\ 3 & 6 & 1 & 2 \end{pmatrix},$$
   find the rank, a basis for the null space and a basis for the column space. Check your answer against the rank–nullity theorem.
2. Diagonalize $B = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ and use the diagonalization to compute $B^{10}$.
3. Show that $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ is not diagonalizable. What does it do to the plane geometrically?
4. Find the area of the parallelogram spanned by $(3, 1)$ and $(1, 2)$, and explain why the determinant gives it.
5. Project $\mathbf{b} = (1, 2, 3)$ onto the line spanned by $\mathbf{a} = (1, 1, 1)$. Verify that the error vector is orthogonal to $\mathbf{a}$.
6. Write the matrices for reflection across the line $y = x$ and for rotation by $90^\circ$. Compute both products, in both orders, and interpret each one geometrically.
7. Prove the following:
   - (a) An invertible matrix does not have $0$ as an eigenvalue.
   - (b) Two eigenvectors with distinct eigenvalues are linearly independent.

---

# Track A — Calculus (Piskunov)

| Weeks | Block | Piskunov |
|---|---|---|
| 2–4 | Number, variable, function; limits; continuity | Vol. 1: number, variable, function; limit and continuity |
| 5–8 | The derivative and differential; theorems on differentiable functions | Vol. 1: derivative and differential; theorems on differentiable functions |
| 9–11 | Investigating functions; curvature | Vol. 1: investigating the behavior of functions; curvature |
| 12–15 | The indefinite integral and its techniques | Vol. 1: complex numbers and polynomials (as needed); the indefinite integral |
| 16–19 | The definite integral and its applications | Vol. 1: the definite integral; geometric and mechanical applications |
| 20–24 | Series: numerical, functional, power and Taylor series | Vol. 2: series |

Do the matching sections of Demidovich alongside each block.

## Weeks 2–4 — Number, Variable, Function; Limits; Continuity

- Real numbers, absolute value, intervals and neighborhoods.
- Functions: domain, ways of defining them, the basic elementary functions and their graphs.
- The limit of a sequence and of a function, with $\varepsilon$–$\delta$ and $\varepsilon$–$N$ definitions.
- Infinitesimals and their comparison; the standard limits $\frac{\sin x}{x} \to 1$ and $\left(1 + \frac1n\right)^n \to e$.
- Continuity, kinds of discontinuity, and the properties of functions continuous on a closed interval: the intermediate value and extreme value theorems.

**You should be able to:** prove simple limits from the definition; compute limits using standard limits and infinitesimal equivalence; state the intermediate and extreme value theorems precisely and use them. Their proofs from completeness come in Stage 4.

## Weeks 5–8 — The Derivative and Differential

- The derivative as a rate of change and as the slope of a tangent; differentiability implies continuity, but not the converse.
- Rules of differentiation, derivatives of the elementary functions, implicit and parametric differentiation.
- The differential and linear approximation.
- Higher-order derivatives.
- **Theorems on differentiable functions:** Rolle, Lagrange (the mean value theorem), Cauchy, and L'Hôpital's rule.
- Taylor's formula with the Lagrange remainder.

**You should be able to:** prove the mean value theorem from Rolle's theorem, and Cauchy's theorem in the same way; use the MVT to prove inequalities such as $|\sin a - \sin b| \le |a - b|$; explain exactly when L'Hôpital's rule applies; derive Taylor's formula and bound its remainder.

## Weeks 9–11 — Investigating Functions; Curvature

- Monotonicity and extrema from the first derivative; the second-derivative test.
- Global maxima and minima on an interval; optimization problems.
- Convexity, concavity and points of inflection.
- Asymptotes and full curve sketching.
- Curvature of a plane curve, the radius and circle of curvature, evolutes.

**You should be able to:** sketch any reasonable function from its derivatives; solve applied optimization problems; compute the curvature of a curve given explicitly or parametrically.

## Weeks 12–15 — The Indefinite Integral

- Antiderivatives and the table of integrals.
- Substitution and integration by parts.
- Complex numbers and the factorization of polynomials, as needed for partial fractions.
- Rational functions by partial fractions; trigonometric and irrational integrands.
- Which integrals have no elementary antiderivative, e.g. $\int e^{-x^2}\,dx$.

**You should be able to:** choose a technique quickly and carry it out reliably; decompose any rational function into partial fractions.

## Weeks 16–19 — The Definite Integral and Its Applications

- The definite integral as a limit of integral sums, and its properties.
- The mean value theorem for integrals.
- The fundamental theorem of calculus (the Newton–Leibniz formula), with proof from the integral's properties.
- Substitution and integration by parts in definite integrals.
- Improper integrals and convergence tests for them.
- Applications: area, arc length, volume and surface area of solids of revolution, work, centers of mass.
- Approximate integration: rectangles, trapezoids, Simpson's rule.

**You should be able to:** prove the fundamental theorem given the integral's properties; set up an integral for a geometric or physical quantity from first principles; decide whether an improper integral converges. The construction of the integral, and why continuous functions are integrable, come in Stage 4.

## Weeks 20–24 — Series

- Numerical series: comparison, d'Alembert's ratio test, Cauchy's root test, the integral test; alternating series and Leibniz's test; absolute and conditional convergence.
- Functional series and uniform convergence; Weierstrass's test.
- Power series: radius of convergence, term-by-term differentiation and integration.
- Taylor and Maclaurin series of the elementary functions.
- Using series for approximate calculation.

**You should be able to:** decide convergence with the right test; find a radius of convergence; expand a function in a Taylor series and estimate the truncation error; explain why $a_n \to 0$ is necessary but not sufficient for $\sum a_n$ to converge. The theory of uniform convergence is proved properly in Stage 4.

**Computational experiments:**

- **Taylor visualizer:** plot $T_n$ for $\sin$, $e^x$ and $\ln(1+x)$ against the function, and watch the radius of convergence appear.
- **Curve investigator:** plot a function together with its first and second derivatives; mark the extrema, inflection points and asymptotes, and draw the circle of curvature at a chosen point.
- **Riemann sums:** plot the error vs. the number of subintervals on log–log axes for left, midpoint, trapezoid and Simpson sums.
- **Partial sums:** compare $\sum 1/n$, $\sum 1/n^2$ and the alternating harmonic series.
- **Uniform convergence:** animate $x^n$ on $[0,1]$ and $\sin(nx)/n$.

---

# Track B — Linear Algebra (Axler, with Strang)

| Weeks | Block | Axler |
|---|---|---|
| 2–4 | Vector spaces, span, independence, basis, dimension | Ch. 1–2 |
| 5–8 | Linear maps, rank–nullity, matrices of linear maps, change of basis | Ch. 3 |
| 9–12 | Eigenvalues, invariant subspaces, upper-triangular matrices, diagonalizability | Ch. 5 (Ch. 4 as needed) |
| 13–16 | Inner products, orthonormal bases, Gram–Schmidt, projection, least squares | Ch. 6, Strang for least squares |
| 17–20 | Spectral theorem, positive operators, SVD | Ch. 7 |
| 21–24 | Quadratic forms, the matrix exponential, determinants | Ch. 9 (selected), Strang |

## Weeks 2–4 — Vector Spaces

- Abstract vector spaces: $\mathbb{R}^n$, $\mathbb{C}^n$, polynomials, function spaces.
- Subspaces, sums and direct sums.
- Span, linear independence, basis and dimension.

**You should be able to:** prove that any two bases have the same length; decide whether a given set is a subspace.

## Weeks 5–8 — Linear Maps

- Linear maps, null space and range.
- The rank–nullity theorem (Axler calls it the fundamental theorem of linear maps).
- The matrix of a linear map with respect to chosen bases.
- Invertibility, isomorphism, change of basis and similarity.

**You should be able to:** prove rank–nullity; compute the matrix of differentiation on polynomials of degree at most $n$; explain why similar matrices represent the same map.

## Weeks 9–12 — Eigenvalues

- Invariant subspaces, eigenvalues and eigenvectors.
- Why every operator on a finite-dimensional complex vector space has an eigenvalue.
- Upper-triangular matrices and diagonalizability.

**You should be able to:** prove that eigenvectors with distinct eigenvalues are independent; explain why a real rotation can have no real eigenvalues but always has complex ones.

## Weeks 13–16 — Inner Product Spaces

- Inner products, norms, the Cauchy–Schwarz inequality.
- Orthonormal bases and the Gram–Schmidt process.
- Orthogonal complements and orthogonal projection.
- Least squares: projection onto a column space and the normal equations (Strang).

**You should be able to:** prove that the orthogonal projection is the closest point in a subspace; set up and solve a least-squares fit by hand.

## Weeks 17–20 — Spectral Theorem and SVD

- Adjoints, and self-adjoint and normal operators.
- The real and complex spectral theorems.
- Positive operators.
- The singular value decomposition and its geometry.

**You should be able to:** state and prove the real spectral theorem; describe what the SVD says any linear map does to the unit sphere.

## Weeks 21–24 — Quadratic Forms, the Matrix Exponential, Determinants

- Quadratic forms, positive definiteness and principal axes; conics revisited.
- $e^{A}$ defined by a power series, and $\frac{d}{dt} e^{At} = A e^{At}$ (a preview of Stage 3).
- Determinants as volume scaling, and the characteristic polynomial (Axler chapter 9, selected).

**You should be able to:** rotate $Ax^2 + Bxy + Cy^2 = 1$ to its principal axes; compute $e^{At}$ for a diagonalizable $A$.

**Computational experiments:**

- **Gram–Schmidt** in classical and modified versions; watch the classical one lose orthogonality on nearly dependent vectors.
- **Least-squares curve fitting** via the normal equations and via QR. Compare the results.
- **Power iteration** for the dominant eigenvalue.
- **SVD image compression:** reconstruct an image from its top $k$ singular values.
- **Matrix visualizer** (Odin with raylib): show a 2×2 matrix acting on the plane, with its eigenvectors and the SVD axes highlighted.
- **Conic rotation:** draw $Ax^2 + Bxy + Cy^2 = 1$ and its principal axes, computed from eigenvectors.

---

# Proof Traps to Add

Add these to the sheet you started in Stage 0:

- $a_n \to 0$ is necessary but not sufficient for $\sum a_n$ to converge.
- Differentiable implies continuous, but not the converse.
- Pointwise convergence doesn't preserve continuity, integrals or derivatives; uniform convergence (with extra hypotheses for derivatives) does.
- Check that a theorem's hypotheses hold, e.g. a closed interval for the extreme value theorem.
- Eigenvalues of real matrices can be complex; diagonalizability isn't automatic.
- A matrix depends on the choice of basis; a linear map does not.

# Ready for Stage 2 When

- You can prove the mean value theorem and the fundamental theorem of calculus without notes, and state the intermediate and extreme value theorems precisely.
- You can differentiate, integrate and expand functions in series fluently, and set up integrals for geometric and physical quantities.
- You can prove rank–nullity and state the spectral theorem precisely.
- You can explain the SVD geometrically and compute it for a 2×2 matrix.
- You can redo Sets D and E cleanly, including every proof.

---

# Answers to Entry Check

| Problem | Answer |
|---|---|
| D2 | $-\tfrac16$ |
| D4 | $x^x(\ln x + 1)$ and $2x\sin(x^4)$ |
| D5 | $-\tfrac14$ |
| D6 | $1 - \tfrac{x^2}{2} + \tfrac{x^4}{24}$. The error is at most $\tfrac{(1/2)^6}{720} \approx 2.2 \times 10^{-5}$, using that $T_4 = T_5$ for $\cos$. |
| D7 | Diverges; converges; converges conditionally; converges (ratio test, limit $1/e$) |
| D8 | $R = 3$ |
| E1 | Rank 2. Null space basis $(-2,1,0,0), (-1,0,1,1)$. Column space basis $(1,2,3), (1,0,1)$. |
| E2 | Eigenvalues 3 and 1, with eigenvectors $(1,1)$ and $(1,-1)$. $B^{10} = \tfrac12\begin{pmatrix} 3^{10}+1 & 3^{10}-1 \\ 3^{10}-1 & 3^{10}+1 \end{pmatrix}$ |
| E4 | 5 |
| E5 | $(2, 2, 2)$ |
