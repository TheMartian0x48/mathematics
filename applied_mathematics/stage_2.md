# Stage 2 — Multivariable and Vector Calculus

## Purpose

Calculus in several variables, built on the linear algebra from Stage 1. The central idea is that **the derivative is the best linear approximation**. At each point, a differentiable map $f: \mathbb{R}^n \to \mathbb{R}^m$ looks like a linear map, and its matrix is the Jacobian. Everything else follows from that idea:

- The chain rule is composition of linear maps.
- Second-derivative tests come from the eigenvalues of the Hessian.
- The change-of-variables formula comes from the Jacobian determinant, which measures how volume scales.

The second half turns to vector fields and integration over curves and surfaces. It ends with Green's, Stokes' and the divergence theorems, which are three versions of one statement: integrating a derivative over a region equals integrating the field over the region's boundary.

Expected duration: **3–4 months**. The 16-week schedule below is the slow end; compress it if the material moves quickly.

## Before You Start

You should have finished Stage 1 (see "Ready for Stage 2" in **stage_1.md**). In particular, you should be comfortable with:

- linear maps and their matrices, and determinants as volume scaling;
- eigenvalues of symmetric matrices, and positive definiteness;
- the single-variable mean value theorem, Taylor's theorem and the fundamental theorem of calculus.

## How to Split the Week

| Activity | Weekly Time |
|---|---:|
| Reading and reconstructing derivations | 2 hours |
| Exercises | 3.5 hours |
| Programming experiment | 1.5 hours |
| Reviewing notes and mistakes | 30 minutes |

## Books

- *Vector Calculus* — Jerrold Marsden and Anthony Tromba. Main text.
- *Div, Grad, Curl, and All That* — H. M. Schey. Short and physical, built around electrostatics. Read it alongside Part B.
- *Vector Calculus, Linear Algebra, and Differential Forms* — Hubbard and Hubbard. Optional. It is more rigorous and treats everything through linear algebra; good for proofs Marsden and Tromba skip.
- 3Blue1Brown and Khan Academy (Grant Sanderson's multivariable calculus series) for geometric intuition about divergence, curl and the gradient.

---

# Schedule

| Weeks | Block | Marsden & Tromba |
|---|---|---|
| 1–2 | Geometry of $\mathbb{R}^n$, functions of several variables, limits and continuity | Ch. 1, 2 (first sections) |
| 3–5 | Differentiation: the derivative as a linear map, the chain rule, the gradient | Ch. 2 |
| 6–8 | Taylor's theorem, extrema, Lagrange multipliers, implicit function theorem | Ch. 3 |
| 9–10 | Paths, vector fields, divergence and curl | Ch. 4 |
| 11–13 | Multiple integrals and change of variables | Ch. 5–6 |
| 14–16 | Line and surface integrals; Green, Stokes and Gauss | Ch. 7–8, with Schey |

---

# Part A — Differential Calculus

## Weeks 1–2 — Geometry of $\mathbb{R}^n$ and Functions of Several Variables

- Vectors, the dot and cross products, lines and planes in $\mathbb{R}^3$.
- Cylindrical and spherical coordinates.
- Functions $\mathbb{R}^n \to \mathbb{R}$: graphs, level curves and level surfaces.
- Limits and continuity in $\mathbb{R}^n$. Approaching along every line is not enough.

**You should be able to:**
- sketch the level sets of a function and read its behavior from them;
- show that a limit fails by finding two paths with different limits;
- prove that a limit exists using a bound such as $|xy| \le \tfrac12(x^2 + y^2)$.

**Experiment:** a plotter for surfaces $z = f(x, y)$ with contour lines overlaid.

## Weeks 3–5 — Differentiation

- Partial and directional derivatives.
- Differentiability: $f(\mathbf{x} + \mathbf{h}) = f(\mathbf{x}) + Df(\mathbf{x})\,\mathbf{h} + o(|\mathbf{h}|)$.
- The Jacobian matrix as the matrix of $Df(\mathbf{x})$.
- Partials existing does not imply differentiability. Continuous partials do.
- The chain rule: $D(g \circ f)(\mathbf{x}) = Dg(f(\mathbf{x}))\, Df(\mathbf{x})$.
- The gradient: the direction of steepest ascent, orthogonal to level sets.
- Tangent planes and linear approximation.

**You should be able to:**
- explain why the chain rule is a product of Jacobian matrices;
- prove that $\nabla f$ is orthogonal to the level sets of $f$;
- give a function whose partial derivatives exist at a point where it is not continuous.

**Experiment:** visualize a gradient field together with the level curves, and check numerically that they are orthogonal.

## Weeks 6–8 — Higher Derivatives and Optimization

- Mixed partials, and when they are equal (Clairaut/Schwarz).
- Taylor's theorem in several variables: $f(\mathbf{x} + \mathbf{h}) \approx f(\mathbf{x}) + \nabla f \cdot \mathbf{h} + \tfrac12 \mathbf{h}^{T} H \mathbf{h}$.
- Critical points, classified by the eigenvalues of the Hessian $H$: positive definite, negative definite, indefinite, or inconclusive.
- Global extrema on closed, bounded regions.
- Lagrange multipliers: at a constrained extremum, $\nabla f$ is parallel to $\nabla g$.
- The implicit and inverse function theorems: statements, geometric meaning and use. Proofs come in Stage 4.

**You should be able to:**
- explain the second-derivative test as a statement about quadratic forms, using Stage 1;
- derive the Lagrange condition geometrically;
- use the implicit function theorem to compute $dy/dx$ on a level curve, and say when it fails.

**Experiment:** run gradient descent on a quadratic bowl with different Hessian eigenvalue ratios, and on the Rosenbrock function. Relate the zig-zagging to the condition number $\lambda_{\max}/\lambda_{\min}$.

---

# Part B — Integral and Vector Calculus

## Weeks 9–10 — Paths and Vector Fields

- Paths $\mathbf{c}: \mathbb{R} \to \mathbb{R}^n$: velocity, acceleration, arc length.
- Vector fields and flow lines. This is a preview of Stage 3: a flow line of $\mathbf{F}$ is a solution of $\mathbf{x}' = \mathbf{F}(\mathbf{x})$.
- Divergence as local expansion, curl as local rotation.
- The identities $\nabla \times (\nabla f) = \mathbf{0}$ and $\nabla \cdot (\nabla \times \mathbf{F}) = 0$.

**You should be able to:**
- compute and interpret divergence and curl for fields such as $(x, y)$, $(-y, x)$ and $(y, 0)$;
- explain why the shear field $(y, 0)$ has nonzero curl even though its flow lines are straight.

**Experiment:** build a vector field explorer that draws arrows and flow lines (traced with small Euler steps), with divergence and curl shown as colored overlays.

## Weeks 11–13 — Multiple Integrals and Change of Variables

- Double and triple integrals as limits of Riemann sums.
- Fubini's theorem: when the order of integration can be swapped, and why it can fail.
- Integration over general regions; choosing the order of integration.
- The change-of-variables formula:
  $$\int_{T(D)} f \, dV = \int_D (f \circ T)\, |\det DT| \, dV.$$
- Polar, cylindrical and spherical coordinates as special cases.
- Applications: mass, centers of mass, moments of inertia.

**You should be able to:**
- derive the polar and spherical volume elements from the Jacobian determinant;
- explain why the absolute value of the determinant appears;
- compute $\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}$ by switching to polar coordinates.

**Experiment:** estimate a multiple integral with a grid and with Monte Carlo sampling in 2, 5 and 10 dimensions. Compare how the error scales with the number of points.

## Weeks 14–16 — Line and Surface Integrals and the Integral Theorems

- Line integrals of scalar functions and of vector fields (work and circulation).
- Conservative fields, potentials, and path independence.
- Parametrized surfaces, normal vectors, surface area.
- Surface integrals and flux.
- **Green's theorem:** circulation around a curve in the plane equals the integral of the curl over the enclosed region.
- **Stokes' theorem:** the same statement for surfaces in $\mathbb{R}^3$.
- **The divergence (Gauss) theorem:** flux out of a closed surface equals the integral of the divergence over the enclosed volume.
- Why a curl-free field need not be conservative on a region with a hole.

**You should be able to:**
- state all three theorems, including the orientation conventions;
- prove Green's theorem for a rectangle;
- explain why divergence is "flux per unit volume" and curl is "circulation per unit area";
- explain the vortex field $\mathbf{F} = \frac{(-y,\, x)}{x^2 + y^2}$, which is curl-free but not conservative.

**Experiments:**
- Verify Stokes' theorem and the divergence theorem numerically on a non-trivial field and surface. Compute both sides separately and compare.
- Compute the circulation of the vortex field around circles that do and don't enclose the origin.

---

# Proof Traps to Add

Add these to your sheet from Stages 0 and 1:

- Partial derivatives existing at a point does not imply differentiability, or even continuity.
- Checking a limit along every straight line doesn't prove it exists.
- Mixed partials are equal only under continuity hypotheses.
- A semidefinite Hessian makes the second-derivative test inconclusive.
- Lagrange multipliers require $\nabla g \neq \mathbf{0}$ on the constraint.
- Change of variables uses $|\det DT|$, not $\det DT$.
- Curl-free implies conservative only on simply connected regions.
- Green's and Stokes' theorems depend on orientation; a sign error usually means a wrong orientation.
- Fubini's theorem needs integrability (e.g. absolute integrability); swapping the order of integration can change the answer otherwise.

# Ready for Stage 3 When

- You can explain the derivative as a linear map and compute Jacobians fluently.
- You can classify critical points using the Hessian and solve constrained problems with Lagrange multipliers.
- You can set up multiple integrals in the natural coordinates and justify the Jacobian factor.
- You can state Green's, Stokes' and the divergence theorems and use them in either direction.
- You can solve most of Set F below without notes.

---

# Set F — Exit Check

1. Let $f(x, y) = \dfrac{xy}{x^2 + y^2}$ for $(x, y) \neq (0, 0)$, with $f(0, 0) = 0$. Show that both partial derivatives exist at the origin but $f$ is not continuous there.
2. Compute the Jacobian matrix and its determinant for the polar map $(r, \theta) \mapsto (r\cos\theta,\ r\sin\theta)$.
3. Let $f(x, y, z) = x^2 y + y z^3$. Find the directional derivative at $(1, 2, 1)$ in the direction of $(1, 1, 1)$, and the maximum rate of increase at that point.
4. Find and classify the critical points of $f(x, y) = x^3 - 3x + y^2$.
5. Find the maximum and minimum of $xy$ on the ellipse $x^2 + 4y^2 = 8$.
6. Compute $\displaystyle\iint_{x^2 + y^2 \le R^2} e^{-(x^2 + y^2)}\, dA$. Let $R \to \infty$ and deduce $\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}$.
7. Find the volume of the region inside the sphere $x^2 + y^2 + z^2 = 4$ and above the cone $z = \sqrt{x^2 + y^2}$.
8. Show that $\mathbf{F} = (2xy + z,\ x^2,\ x)$ is conservative, find a potential, and compute $\int_C \mathbf{F} \cdot d\mathbf{r}$ along any path from $(0, 0, 0)$ to $(1, 1, 1)$.
9. For $\mathbf{F} = \dfrac{(-y,\ x)}{x^2 + y^2}$, show that the curl is zero on $\mathbb{R}^2 \setminus \{0\}$. Then compute the circulation around the unit circle, and explain why Green's theorem is not contradicted.
10. Verify the divergence theorem for $\mathbf{F} = (x, y, z)$ on the unit ball by computing both sides.
11. Use Stokes' theorem to compute $\oint_C \mathbf{F} \cdot d\mathbf{r}$ for $\mathbf{F} = (-y,\ x,\ z)$, where $C$ is the unit circle in the plane $z = 0$, oriented counterclockwise. Check the answer twice: once using the flat disk and once using the upper hemisphere.
12. Prove that $\nabla \times (\nabla f) = \mathbf{0}$ and $\nabla \cdot (\nabla \times \mathbf{F}) = 0$ for $C^2$ functions and fields, and interpret each identity physically.

## Answers

| Problem | Answer |
|---|---|
| F1 | $f_x(0,0) = f_y(0,0) = 0$; along $y = x$, $f \to \tfrac12 \neq 0$ |
| F2 | $\begin{pmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{pmatrix}$, determinant $r$ |
| F3 | $\nabla f = (4, 2, 6)$; directional derivative $\tfrac{12}{\sqrt3} = 4\sqrt3$; maximum rate $\sqrt{56} = 2\sqrt{14}$ |
| F4 | $(1, 0)$: local minimum, $f = -2$. $(-1, 0)$: saddle point |
| F5 | Maximum $2$ at $\pm(2, 1)$; minimum $-2$ at $\pm(2, -1)$ |
| F6 | $\pi\left(1 - e^{-R^2}\right) \to \pi$, and $\left(\int e^{-x^2}dx\right)^2 = \pi$ |
| F7 | $\tfrac{8\pi}{3}\left(2 - \sqrt2\right)$ |
| F8 | Potential $\varphi = x^2 y + xz$; integral $= 2$ |
| F9 | Circulation $2\pi$. $\mathbf{F}$ is undefined at the origin, which lies inside the circle, so Green's theorem doesn't apply |
| F10 | Both sides equal $4\pi$ |
| F11 | $\nabla \times \mathbf{F} = (0, 0, 2)$; the integral is $2\pi$ |
