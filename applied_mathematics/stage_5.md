# Stage 5 — Numerical Mathematics

## Purpose

Connect mathematical theory with programming. Almost nothing in applied mathematics is computed exactly. Roots, integrals, eigenvalues and ODE solutions are approximated with finite-precision arithmetic. This stage asks three questions about every method:

- **Accuracy:** how fast does the error shrink as the work increases? This is the method's order of convergence.
- **Stability:** do rounding errors stay small or grow?
- **Cost:** how much computation and memory does a given accuracy require?

The answers come from the earlier stages:
- Taylor's theorem (Stage 1) gives the error formulas.
- Linear algebra (Stage 1) is the backbone of almost every algorithm.
- Stage 3's dynamics explains why some ODE methods drift and others don't.
- Stage 4's contraction mapping theorem explains when iterations converge.

Expected duration: **3–4 months**. The 16-week schedule below is the slow end.

## Before You Start

You should have finished Stage 4 (see "Ready for Stage 5" in **stage_4.md**). In particular, you should be comfortable with:

- Taylor's theorem with remainder (Stage 1);
- the spectral theorem, orthogonal matrices and the SVD (Stage 1);
- the Hessian and gradient descent on quadratic landscapes (Stage 2);
- the linear stability of $\mathbf{x}' = A\mathbf{x}$, and the pendulum's energy (Stage 3);
- the contraction mapping theorem and its a priori error bound (Stage 4). Orders of convergence are new here.

## How to Split the Week

This stage leans hardest on programming. Almost every topic has an experiment, so the programming share is the largest of any stage.

| Activity | Weekly Time |
|---|---:|
| Reading and deriving error estimates | 2 hours |
| Exercises | 2 hours |
| Programming experiments and the library | 3 hours |
| Reviewing notes and mistakes | 30 minutes |

## Books

- *An Introduction to Numerical Analysis* — Endre Süli and David Mayers. Main text. It proves its error estimates, which suits the analysis you did in Stage 4.
- *Numerical Linear Algebra* — Lloyd N. Trefethen and David Bau. For Weeks 9–12. It is organized as 40 short lectures in six parts: fundamentals; QR factorization and least squares; conditioning and stability; systems of equations; eigenvalues; and iterative methods.
- *Numerical Analysis* — Richard Burden and J. Douglas Faires. Alternative, with many more worked examples and algorithms written out in pseudocode.

## Tools

- **Odin:** the numerical methods library you build throughout this stage. Use `f64` by default, and `f32` deliberately for the precision experiments.
- **Python (NumPy, SciPy, Matplotlib):** reference results (`numpy.linalg`, `scipy.integrate`, `scipy.optimize`) and log–log error plots.

Keep a test suite from the start. Every routine in the Odin library should be checked against a NumPy/SciPy result, or against an exact answer, before you trust it.

---

# Schedule

| Weeks | Block | Main source |
|---|---|---|
| 1–2 | Floating-point arithmetic, conditioning and stability | Süli & Mayers; Trefethen & Bau Part III |
| 3–4 | Root finding and fixed-point iteration | Süli & Mayers |
| 5–6 | Polynomial interpolation, Chebyshev nodes, splines | Süli & Mayers |
| 7–8 | Numerical integration | Süli & Mayers |
| 9–12 | Numerical linear algebra | Trefethen & Bau Parts I–VI (selected) |
| 13–15 | Numerical ODEs | Süli & Mayers |
| 16 | Numerical optimization | Süli & Mayers, Burden & Faires; Boyd & Vandenberghe (preview of Stage 6) |

---

# Part A — Foundations and Scalar Problems

## Weeks 1–2 — Floating-Point Arithmetic, Conditioning and Stability

- IEEE 754 double precision: sign, exponent and mantissa; subnormals, infinities and NaN.
- Machine epsilon and unit roundoff. The model $\mathrm{fl}(x \circ y) = (x \circ y)(1 + \delta)$, with $|\delta| \le u$.
- Absolute vs. relative error, and significant digits.
- Catastrophic cancellation: subtracting nearly equal numbers.
- **Conditioning** is a property of the *problem*: the condition number $\kappa = \left|\frac{x f'(x)}{f(x)}\right|$ measures how much relative errors in the input are amplified.
- **Stability** is a property of the *algorithm*: a backward-stable algorithm gives the exact answer to a nearby problem.
- The rule of thumb: forward error $\lesssim$ condition number $\times$ backward error.

**You should be able to:**
- explain why $0.1 + 0.2 \neq 0.3$ in floating point;
- compute the condition number of a simple function and say whether the problem is well- or ill-conditioned;
- rewrite an expression to avoid cancellation;
- explain the difference between an ill-conditioned problem and an unstable algorithm.

**Experiments:**
- Find machine epsilon in Odin for `f32` and `f64` by halving until `1 + eps == 1`.
- Evaluate $(1 - \cos x)/x^2$ naively and as $2\sin^2(x/2)/x^2$ for $x = 10^{-1}, 10^{-2}, \dots, 10^{-10}$. Plot the relative error of each against the true limit $\tfrac12$.
- Sum $\sum_{k=1}^{N} 1/k$ forward, backward and with Kahan compensated summation, in `f32`. Compare with an `f64` reference.

## Weeks 3–4 — Root Finding

- Bisection: guaranteed, but linear convergence.
- Fixed-point iteration $x_{n+1} = g(x_n)$: convergence when $|g'(x^*)| < 1$, the contraction mapping theorem from Stage 4.
- Newton's method: derivation from the tangent line, and quadratic convergence at simple roots.
- Newton at multiple roots: convergence drops to linear.
- The secant method: no derivative needed, order $\varphi = \tfrac{1 + \sqrt5}{2} \approx 1.618$.
- Order of convergence: $|e_{n+1}| \approx C |e_n|^p$, and how to estimate $p$ from data.
- Newton's method for systems $\mathbf{F}(\mathbf{x}) = \mathbf{0}$, using the Jacobian from Stage 2.
- Basins of attraction: Newton's method can converge to an unexpected root, or not at all.

**You should be able to:**
- prove that Newton's method converges quadratically near a simple root, using Taylor's theorem;
- explain why it slows down at a double root;
- bound the number of bisection steps needed for a given tolerance;
- estimate the order $p$ from three consecutive errors.

**Experiments:**
- Add bisection, Newton and secant to your library. For each, plot $\log|e_{n+1}|$ against $\log|e_n|$ and read off the order from the slope.
- Plot the basins of attraction of Newton's method for $z^3 = 1$ in the complex plane, coloring each starting point by the root it reaches.

## Weeks 5–6 — Interpolation

- Polynomial interpolation: existence and uniqueness of the interpolating polynomial.
- The Lagrange form, and Newton's divided differences.
- The interpolation error formula:
  $$f(x) - p_n(x) = \frac{f^{(n+1)}(\xi)}{(n+1)!} \prod_{i=0}^{n} (x - x_i).$$
- **Runge's phenomenon:** high-degree interpolation at equispaced nodes can diverge.
- Chebyshev nodes, and why they minimize the node product $\max |\prod (x - x_i)|$.
- Piecewise interpolation and cubic splines: smoothness conditions and the tridiagonal system.

**You should be able to:**
- construct an interpolating polynomial by hand in both forms;
- derive the error formula, or at least explain every factor in it;
- explain Runge's phenomenon using the error formula;
- set up the linear system for a natural cubic spline.

**Experiments:**
- Interpolate $f(x) = \dfrac{1}{1 + 25x^2}$ on $[-1, 1]$ with $n = 5, 10, 15, 20$ equispaced nodes and with Chebyshev nodes. Plot the interpolants and the maximum error against $n$.
- Implement natural cubic splines and compare them with `scipy.interpolate.CubicSpline` on the same data.

## Weeks 7–8 — Numerical Integration

- Newton–Cotes rules: midpoint, trapezoid and Simpson, derived by integrating interpolants.
- Error estimates: composite trapezoid $O(h^2)$, composite Simpson $O(h^4)$.
- Degree of precision: Simpson's rule is exact for cubics, not just quadratics.
- Richardson extrapolation and Romberg integration.
- Gaussian quadrature: nodes at the roots of orthogonal polynomials, exact for degree $2n - 1$ with $n$ points.
- Adaptive quadrature.
- When smoothness fails: an integrand with a singularity or a kink destroys the high orders.

**You should be able to:**
- derive the trapezoid and Simpson error terms;
- explain why $n$-point Gaussian quadrature reaches degree $2n - 1$;
- predict how the error changes when $h$ is halved;
- use Richardson extrapolation to raise the order of a rule.

**Experiments:**
- Integrate $\int_0^1 e^x\,dx$ with the composite trapezoid, Simpson and Gauss–Legendre rules. Plot error against the number of function evaluations on log–log axes and read off each rule's order.
- Repeat with $\int_0^1 \sqrt{x}\,dx$ and watch the orders collapse. Explain why.

---

# Part B — Numerical Linear Algebra

## Weeks 9–12 — Linear Systems, Least Squares and Eigenvalues

- Vector and matrix norms; the condition number $\kappa(A) = \|A\|\,\|A^{-1}\|$.
- **Gaussian elimination as LU factorization.** Its cost is about $\tfrac23 n^3$ operations.
- Why pivoting is necessary: small pivots amplify rounding errors. Partial pivoting gives $PA = LU$.
- Cholesky factorization for symmetric positive-definite matrices.
- **QR factorization:**
  - classical vs. modified Gram–Schmidt (revisiting Stage 1);
  - Householder reflections, which are backward stable.
- Least squares three ways: normal equations (which square the condition number), QR and the SVD.
- **Eigenvalue algorithms:**
  - power iteration, with convergence rate $|\lambda_2/\lambda_1|$;
  - inverse iteration and the Rayleigh quotient;
  - the QR algorithm, with an idea of why it works.
- **Iterative methods:** Jacobi and Gauss–Seidel; the conjugate gradient method for symmetric positive-definite systems, and its connection to minimizing a quadratic.
- Sparse matrices, and why iterative methods matter for large problems.

**You should be able to:**
- compute an LU factorization with partial pivoting by hand for a small matrix;
- explain why the normal equations can lose accuracy that QR keeps;
- estimate how many digits a solve will lose from the condition number;
- explain the convergence rate of power iteration from the eigenvector expansion;
- explain conjugate gradient as minimizing $\tfrac12 \mathbf{x}^T A \mathbf{x} - \mathbf{b}^T \mathbf{x}$ over growing Krylov subspaces.

**Experiments:**
- Add LU with partial pivoting, Cholesky, Householder QR and a least-squares solver to your library. Test each against `numpy.linalg` on random and ill-conditioned matrices, such as Hilbert matrices.
- Solve least-squares polynomial fits of increasing degree via the normal equations and via QR. Plot the residual and the error in the coefficients; watch the normal equations fail first.
- Implement power iteration, inverse iteration and the unshifted QR algorithm. Compare the convergence rates with the eigenvalue ratios.
- Solve the 2D Poisson matrix system (a preview of PDEs) with Jacobi, Gauss–Seidel and conjugate gradient. Plot the residual against the iteration number.
- **Same algorithm, several ways:** implement matrix–matrix multiplication with naive triple loops in each loop order, then a blocked version. Time them for $n = 100$ to $2000$ against NumPy. Repeat in `f32` and `f64`. Explain the results in terms of $O(n^3)$ cost, cache behavior and memory layout.

---

# Part C — Differential Equations and Optimization

## Weeks 13–15 — Numerical ODEs

- One-step methods: forward Euler, backward Euler, the trapezoidal method.
- Local truncation error vs. global error; consistency, stability and convergence.
- Runge–Kutta methods: derivation of second-order methods, and the classical RK4.
- Step-size control: embedded pairs (as in `solve_ivp`'s RK45).
- Linear multistep methods (Adams–Bashforth, Adams–Moulton): an overview.
- **Absolute stability:** the test equation $y' = \lambda y$ and stability regions.
- **Stiffness:** why explicit methods need tiny steps on stiff problems, and why implicit methods don't.
- **Symplectic integrators** (symplectic Euler, Störmer–Verlet): they preserve the geometry of Hamiltonian systems. This closes the loop on Stage 3's pendulum.

**You should be able to:**
- derive the stability region of forward and backward Euler;
- explain stiffness using the eigenvalues of the Jacobian (Stage 3);
- explain why forward Euler makes energy grow on an oscillator;
- explain why a symplectic method keeps the energy error bounded over long times.

**Experiments:**
- Add Euler, RK4, backward Euler (with a Newton solve each step) and Störmer–Verlet to your library. Compare them with `scipy.integrate.solve_ivp`.
- Plot the global error at $t = 1$ against $h$ on log–log axes for each method, and read off the orders (expect 1, 4, 1, 2).
- **Pendulum energy, revisited:** integrate the pendulum for $10^4$ periods with forward Euler, RK4 and Störmer–Verlet at the same step size. Plot the energy error over time:
  - Euler grows steadily;
  - RK4 drifts slowly;
  - Störmer–Verlet oscillates but stays bounded.
- A stiff problem such as $y' = -1000(y - \cos t)$: find the largest stable step for forward Euler, and show backward Euler is stable at any step size.

## Week 16 — Numerical Optimization

- Gradient descent: step size, convergence on quadratics, and the role of the condition number (revisiting Stage 2).
- Line searches and the Armijo condition.
- Newton's method for optimization: quadratic convergence, and its cost per step.
- Quasi-Newton methods: the idea behind BFGS, approximating the Hessian from gradients.
- How optimization connects to root finding ($\nabla f = 0$) and to linear algebra (conjugate gradient).

**You should be able to:**
- derive the best fixed step size and convergence rate of gradient descent on a quadratic;
- explain why Newton's method minimizes a quadratic in one step;
- explain why BFGS is often preferred to Newton's method in practice.

**Experiment:** minimize the Rosenbrock function with gradient descent (with and without a line search), Newton's method and your own BFGS. Compare iteration counts and function evaluations with `scipy.optimize.minimize`.

---

# Numerical Traps to Add

Add these to your proof traps sheet from earlier stages:

- Floating-point addition is not associative; summation order changes the answer.
- Never test floats for exact equality; use a tolerance scaled to the problem.
- Subtracting nearly equal numbers destroys relative accuracy.
- A small residual doesn't mean a small error when the problem is ill-conditioned.
- Ill-conditioning belongs to the problem; no algorithm can fix it. Instability belongs to the algorithm, and a better algorithm can fix it.
- Never form $A^{-1}$ to solve $A\mathbf{x} = \mathbf{b}$; factor instead.
- The normal equations square the condition number.
- A high-order method is only high order on smooth problems.
- Higher-degree interpolation at equispaced nodes is not more accurate (Runge).
- Newton's method converges quadratically only near a simple root, and only from a good starting guess.
- A stable-looking numerical solution is not necessarily accurate; check by refining $h$.
- Explicit methods on stiff problems fail through instability, not through inaccuracy.

# Ready for Stage 6 When

- You can explain the difference between conditioning and stability, with an example of each.
- You can derive the order of convergence of Newton's method, the trapezoid rule and Euler's method.
- You can choose between LU, Cholesky, QR and an iterative method for a given linear system, and justify the choice.
- You can explain stiffness and why symplectic methods conserve energy well.
- Your Odin library passes its tests against NumPy/SciPy.
- You can solve most of Set I below without notes.

---

# Set I — Exit Check

1. What are machine epsilon (the gap between 1 and the next double) and the unit roundoff for IEEE double precision?
2. Explain why evaluating $(1 - \cos x)/x^2$ naively in double precision at $x = 10^{-8}$ returns $0$. Give a mathematically equivalent formula that is accurate there, and state the true limit as $x \to 0$.
3. The roots of $x^2 - 10^8 x + 1 = 0$ are approximately $10^8$ and $10^{-8}$. Why does the quadratic formula compute the small root badly? Give a stable way to compute it.
4. Compute the condition numbers $\kappa(x) = \left|\frac{x f'(x)}{f(x)}\right|$ of:
   - (a) $f(x) = \sqrt{x}$;
   - (b) $f(x) = x - 1$ near $x = 1$.

   Which problem is ill-conditioned?
5. Bisection is started on $[0, 2]$ for $x^2 - 2 = 0$. How many steps are needed before the interval has width less than $10^{-6}$?
6. Apply Newton's method to $x^2 - 2 = 0$ with $x_0 = 1$. Compute $x_1$, $x_2$ and $x_3$ as exact fractions, and describe how the error behaves.
7. Apply Newton's method to $f(x) = x^2$ starting from $x_0 = 1$. Find $x_n$ and the order of convergence. Why isn't it quadratic?
8. Find the polynomial of degree at most 2 interpolating $(0, 1)$, $(1, 3)$ and $(2, 7)$, using divided differences.
9. Apply the single-interval trapezoid rule and Simpson's rule to $\int_0^2 x^3\,dx$. Compare each with the exact value and explain the result for Simpson's rule.
10. A composite trapezoid rule gives an error of $10^{-3}$ with step $h$. Estimate the error with step $h/2$. What would the estimate be for composite Simpson?
11. Find the nodes and weights of two-point Gauss–Legendre quadrature on $[-1, 1]$. What is its degree of precision? Verify it on $\int_{-1}^{1} x^2\,dx$.
12. Compute the LU factorization with partial pivoting, $PA = LU$, of $A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$.
13. Compute the 2-norm condition number of $A = \begin{pmatrix} 1 & 0 \\ 0 & 10^{-6} \end{pmatrix}$. Roughly how many significant digits can a solve with $A$ lose?
14. Apply power iteration to $B = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ from $(1, 0)$. What do the iterates converge to, and by what factor does the error shrink per step?
15. For $y' = -\lambda y$ with $\lambda > 0$:
    - (a) For which step sizes $h$ is forward Euler stable?
    - (b) What is the bound when $\lambda = 1000$?
    - (c) Show that backward Euler is stable for every $h > 0$.
16. Apply forward Euler with step $h$ to the oscillator $x' = v$, $v' = -x$. Show that $x^2 + v^2$ is multiplied by exactly $1 + h^2$ at each step. Then show that the symplectic Euler step ($v_{n+1} = v_n - h x_n$, $x_{n+1} = x_n + h v_{n+1}$) has a step matrix of determinant $1$.
17. RK4 has global error $O(h^4)$. By what factor should the error fall when $h$ is halved?
18. Gradient descent $\mathbf{x}_{k+1} = \mathbf{x}_k - \alpha \nabla f(\mathbf{x}_k)$ is applied to $f(\mathbf{x}) = \tfrac12 \mathbf{x}^T A \mathbf{x}$ with $A = \operatorname{diag}(1, 10)$.
    - (a) For which $\alpha$ does it converge?
    - (b) What is the best fixed $\alpha$, and the resulting contraction factor per step?
19. Show that Newton's method minimizes $f(\mathbf{x}) = \tfrac12 \mathbf{x}^T A \mathbf{x} - \mathbf{b}^T \mathbf{x}$ (with $A$ symmetric positive definite) in a single step from any starting point.

## Answers

| Problem | Answer |
|---|---|
| I1 | Machine epsilon $2^{-52} \approx 2.22 \times 10^{-16}$; unit roundoff $2^{-53} \approx 1.11 \times 10^{-16}$ |
| I2 | $\cos(10^{-8}) = 1 - 5 \times 10^{-17} + \dots$ rounds to exactly $1$, since $5 \times 10^{-17}$ is below the unit roundoff. Use $\dfrac{2\sin^2(x/2)}{x^2}$; the limit is $\tfrac12$ |
| I3 | $x = \tfrac{10^8 - \sqrt{10^{16} - 4}}{2}$ subtracts two nearly equal numbers. Compute the large root $x_1$ with the $+$ sign, then $x_2 = \tfrac{c}{a x_1} = \tfrac{1}{x_1} \approx 10^{-8}$ |
| I4 | (a) $\kappa = \tfrac12$, well-conditioned. (b) $\kappa = \left|\tfrac{x}{x - 1}\right| \to \infty$ as $x \to 1$, ill-conditioned |
| I5 | Width after $n$ steps is $2/2^n$; need $2^n > 2 \times 10^6$, so $n = 21$ |
| I6 | $x_1 = \tfrac32$, $x_2 = \tfrac{17}{12}$, $x_3 = \tfrac{577}{408}$. Errors $\approx 8.6 \times 10^{-2}$, $2.5 \times 10^{-3}$, $2.1 \times 10^{-6}$: the number of correct digits roughly doubles each step (quadratic convergence) |
| I7 | $x_{n+1} = x_n/2$, so $x_n = 2^{-n}$: linear convergence with rate $\tfrac12$, because $0$ is a double root |
| I8 | $f[0,1] = 2$, $f[1,2] = 4$, $f[0,1,2] = 1$; $p(x) = 1 + 2x + x(x - 1) = x^2 + x + 1$ |
| I9 | Exact value $4$. Trapezoid: $8$. Simpson: $\tfrac{2}{6}(0 + 4 \cdot 1 + 8) = 4$, exact because Simpson's rule integrates cubics exactly |
| I10 | Trapezoid: about $2.5 \times 10^{-4}$ (factor 4). Simpson: about $6.25 \times 10^{-5}$ (factor 16) |
| I11 | Nodes $\pm \tfrac{1}{\sqrt3}$, weights $1$; degree of precision 3. $\tfrac13 + \tfrac13 = \tfrac23 = \int_{-1}^{1} x^2\,dx$ |
| I12 | $P = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, $L = \begin{pmatrix} 1 & 0 \\ \tfrac13 & 1 \end{pmatrix}$, $U = \begin{pmatrix} 3 & 4 \\ 0 & \tfrac23 \end{pmatrix}$ |
| I13 | $\kappa_2(A) = 10^6$; expect to lose about 6 significant digits |
| I14 | The direction converges to $\tfrac{1}{\sqrt2}(1, 1)$, with eigenvalue $3$; the error shrinks by $\lvert\lambda_2/\lambda_1\rvert = \tfrac13$ per step |
| I15 | (a) $\lvert 1 - h\lambda \rvert \le 1$, i.e. $h \le 2/\lambda$. (b) $h \le 0.002$. (c) $y_{n+1} = \tfrac{y_n}{1 + h\lambda}$ and $0 < \tfrac{1}{1 + h\lambda} < 1$ for all $h > 0$ |
| I16 | $x_{n+1}^2 + v_{n+1}^2 = (x_n + h v_n)^2 + (v_n - h x_n)^2 = (1 + h^2)(x_n^2 + v_n^2)$. Symplectic Euler: $\begin{pmatrix} x \\ v \end{pmatrix} \mapsto \begin{pmatrix} 1 - h^2 & h \\ -h & 1 \end{pmatrix}\begin{pmatrix} x \\ v \end{pmatrix}$, determinant $(1 - h^2) + h^2 = 1$ |
| I17 | By a factor of $2^4 = 16$ |
| I18 | (a) $0 < \alpha < \tfrac{2}{10} = 0.2$. (b) $\alpha = \tfrac{2}{1 + 10} = \tfrac{2}{11}$, contraction factor $\tfrac{\kappa - 1}{\kappa + 1} = \tfrac{9}{11}$ |
| I19 | $\nabla f = A\mathbf{x} - \mathbf{b}$, Hessian $A$; $\mathbf{x}_1 = \mathbf{x}_0 - A^{-1}(A\mathbf{x}_0 - \mathbf{b}) = A^{-1}\mathbf{b}$, the exact minimizer |
