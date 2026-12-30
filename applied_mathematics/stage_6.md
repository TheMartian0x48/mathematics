# Stage 6 — Mathematical Breadth

## Purpose

Stages 1–5 built the core: linear algebra, calculus in one and several variables, differential equations, analysis and numerical methods. Stage 6 is different. It isn't a fixed sequence but a menu of five subjects, each of which opens a different part of mathematics:

- **A. Complex Analysis:** calculus over $\mathbb{C}$, where differentiability is so restrictive that it forces rigidity and beauty.
- **B. Probability:** mathematics of uncertainty, from counting to Markov chains.
- **C. Fourier Analysis:** decomposing functions into frequencies; the language of signals, waves and PDEs.
- **D. Optimization:** convexity, duality and algorithms for constrained problems.
- **E. Discrete Mathematics:** recurrences, sums, generating functions, asymptotics and graphs.

Expected duration: **4–6 months**, for 2–3 subjects. Doing all five would take about 9 months; that's fine too, but it isn't necessary.

## Before You Start

You should have finished Stage 5 (see "Ready for Stage 6" in **stage_5.md**). Every module except Optimization can start after Stage 4. Each module uses earlier stages:

| Module | Draws on |
|---|---|
| Complex Analysis | Stage 2 (line integrals, Green's theorem), Stage 4 (series, uniform convergence) |
| Probability | Stage 1 (series), Stage 2 (multiple integrals, change of variables), Stage 1 linear algebra for Markov chains |
| Fourier Analysis | Stage 4 (uniform convergence, Riemann integration), Stage 1 (inner product spaces) |
| Optimization | Stage 1 (positive definiteness), Stage 2 (gradients, Hessians, Lagrange multipliers), Stage 5 (Newton's method) |
| Discrete Mathematics | Stage 0 (induction), Stage 1 (series, power series) |

---

# How to Choose

## What Stage 7 needs

Some Stage 7 subjects require particular Stage 6 modules. Pick with your Stage 7 goal in mind.

| Stage 7 subject | Required from Stage 6 | Helpful |
|---|---|---|
| Partial differential equations | Fourier Analysis | Complex Analysis |
| Stochastic processes | Probability | Fourier Analysis |
| Mathematical physics | Complex Analysis, Fourier Analysis | Probability |
| Continuum mechanics | (needs PDEs from Stage 7 first) | Fourier Analysis |
| Advanced dynamical systems | — | Fourier Analysis, Probability |
| Differential geometry | — | — |

## Suggested picks

- **Default (keeps most of Stage 7 open):** Complex Analysis → Fourier Analysis → Probability. About 24 weeks.
- **Towards PDEs and physics:** Complex Analysis → Fourier Analysis, plus Optimization if time allows.
- **Towards randomness and data:** Probability → Optimization → Fourier Analysis.
- **For pure enjoyment:** Discrete Mathematics pairs well with any of the others.

## Ordering

- **Complex analysis before Fourier** is helpful but not required. Contour integration makes many Fourier transforms easy to compute, and the two subjects share ideas (harmonic functions, Poisson kernel).
- **Probability** is independent of the other modules and can go anywhere.
- **Optimization** builds directly on Stage 5; do it while that is fresh.
- Running two modules in parallel works if they are unrelated, e.g. Probability alongside Complex Analysis.

## How to Split the Week

| Activity | Weekly Time |
|---|---:|
| Reading and reconstructing proofs | 2 hours |
| Exercises | 3 hours |
| Programming experiment | 1.5 hours |
| Reviewing notes and mistakes | 30 minutes |

If you run two modules in parallel, split each row roughly in half.

---

# A. Complex Analysis

**Duration:** about 8 weeks.

**Books:**
- *Visual Complex Analysis* — Tristan Needham. Geometric intuition; read the relevant chapter before each block.
- *Complex Variables and Applications* — James Brown and Ruel Churchill. Technique and exercises.

## Schedule

| Week | Topics |
|---|---|
| 1 | The complex plane revisited; Möbius transformations; $e^z$, $\log z$ and branches |
| 2 | Complex differentiability, the Cauchy–Riemann equations, conformality |
| 3 | Power series and analytic functions; harmonic functions |
| 4 | Contour integrals; Cauchy's theorem |
| 5 | Cauchy's integral formula; Liouville's theorem; the fundamental theorem of algebra; maximum modulus |
| 6 | Laurent series; classification of singularities |
| 7 | The residue theorem; evaluating real integrals |
| 8 | Conformal maps and applications: 2D potential flow, the Dirichlet problem |

## Topics

- **Analytic functions:** complex differentiability, the Cauchy–Riemann equations, and why the derivative is a rotation combined with scaling.
- **Elementary functions:** $e^z$, $\log z$, $z^a$, and why the logarithm needs a branch cut.
- **Cauchy's theorem and integral formula:** an analytic function is determined by its boundary values and is infinitely differentiable.
- **Consequences:** Liouville's theorem, the fundamental theorem of algebra, the maximum modulus principle, the identity theorem.
- **Laurent series and residues:** removable singularities, poles and essential singularities; the residue theorem.
- **Applications:** real integrals by contour integration; conformal maps for 2D flow and heat problems.

## You should be able to

- explain geometrically why $\bar z$ is not complex differentiable;
- prove the fundamental theorem of algebra from Liouville's theorem;
- compute residues at simple and higher-order poles;
- evaluate $\int_{-\infty}^{\infty} R(x)\,dx$ and $\int_0^{2\pi} R(\cos\theta, \sin\theta)\,d\theta$ by contour integration;
- map a half-plane to a disk with a Möbius transformation.

## Experiments

- **Domain coloring visualizer:** color each point $z$ by the argument (hue) and modulus (brightness) of $f(z)$. Look at $z^2$, $1/z$, $e^z$, $\sin z$ and $e^{1/z}$, and identify zeros, poles and the essential singularity from the pictures alone.
- **Conformal grid mapper:** apply a function to a square grid and check that right angles are preserved, except where $f'(z) = 0$.
- **Numerical contour integrals:** compute $\oint f(z)\,dz$ around a circle with the trapezoid rule, compare with the residue theorem, and observe how fast the trapezoid rule converges for periodic integrands.

## Set 6A — Exit Check

1. Use the Cauchy–Riemann equations to show $f(z) = \bar z$ is complex differentiable nowhere.
2. Find all points where $f(z) = |z|^2$ is complex differentiable. Is it analytic anywhere?
3. Compute $\displaystyle\oint_{|z| = 2} \frac{dz}{z^2 + 1}$.
4. Compute $\displaystyle\int_{-\infty}^{\infty} \frac{dx}{(1 + x^2)^2}$ by contour integration.
5. Find the Laurent series of $\dfrac{1}{z(1 - z)}$ on $0 < |z| < 1$, and the residue at $0$.
6. Compute $\displaystyle\int_0^{2\pi} \frac{d\theta}{2 + \cos\theta}$.

| Problem | Answer |
|---|---|
| 6A1 | $u = x$, $v = -y$: $u_x = 1 \neq v_y = -1$ |
| 6A2 | Only at $z = 0$; analytic nowhere (no open set) |
| 6A3 | $0$ (residues $\tfrac{1}{2i}$ and $-\tfrac{1}{2i}$ at $\pm i$ cancel) |
| 6A4 | $\tfrac{\pi}{2}$ (residue at $i$ is $\tfrac{1}{4i}$) |
| 6A5 | $\tfrac1z + 1 + z + z^2 + \cdots$; residue $1$ |
| 6A6 | $\tfrac{2\pi}{\sqrt3}$ |

---

# B. Probability

**Duration:** about 8 weeks.

**Book:** *Introduction to Probability* (2nd ed.) — Joseph Blitzstein and Jessica Hwang. Free online. The Harvard Stat 110 lectures follow it.

## Schedule

| Week | Topics | Blitzstein & Hwang |
|---|---|---|
| 1 | Sample spaces, counting, the axioms of probability | Ch. 1 |
| 2 | Conditional probability, Bayes' rule, independence | Ch. 2 |
| 3 | Discrete random variables; expectation, linearity, indicator variables | Ch. 3–4 |
| 4 | Continuous random variables; uniform, normal, exponential; universality of the uniform | Ch. 5 |
| 5 | Moments and generating functions; joint distributions, covariance | Ch. 6–7 |
| 6 | Transformations; conditional expectation | Ch. 8–9 |
| 7 | Inequalities; the law of large numbers; the central limit theorem | Ch. 10 |
| 8 | Markov chains: transition matrices, stationary distributions | Ch. 11 |

## Topics

- **Foundations:** probability spaces, counting, conditional probability, Bayes' rule, independence.
- **Random variables:** discrete and continuous distributions, expectation and variance, linearity of expectation.
- **Joint behavior:** joint, marginal and conditional distributions; covariance and correlation; transformations via the Jacobian (Stage 2).
- **Conditional expectation:** $E[Y \mid X]$ as a random variable, Adam's and Eve's laws.
- **Limit theorems:** Markov, Chebyshev and Jensen inequalities; the law of large numbers; the central limit theorem.
- **Markov chains:** transition matrices, stationary distributions as eigenvectors (Stage 1), convergence.

## You should be able to

- solve conditional-probability problems without falling into the base-rate fallacy;
- compute expectations with indicator variables, even when the variables are dependent;
- derive the density of a transformed random variable;
- state the law of large numbers and the central limit theorem precisely, including their hypotheses;
- find the stationary distribution of a Markov chain and explain it as an eigenvector.

## Experiments

- **Monte Carlo lab:** estimate $\pi$, a multiple integral and a few textbook probabilities by simulation. Plot the error against the number of samples and check that it scales like $1/\sqrt{N}$.
- **CLT visualizer:** histogram standardized sums of uniform, exponential and Bernoulli variables for $n = 1, 2, 5, 30$, overlaid with the normal density. Then try the Cauchy distribution and watch the CLT fail.
- **Markov chain simulator:** run a chain for a long time, compare the visit frequencies with the stationary distribution, and compare with the dominant eigenvector of the transition matrix.

## Set 6B — Exit Check

1. Two fair dice are rolled. Given that at least one shows a 6, what is the probability that the sum is 7?
2. A disease affects 1% of a population. A test detects it 99% of the time, and gives a false positive 5% of the time. Given a positive test, what is the probability of having the disease?
3. Let $X \sim \text{Exp}(\lambda)$. Find $E[X]$ and $\operatorname{Var}(X)$, and prove the memoryless property $P(X > s + t \mid X > s) = P(X > t)$.
4. A random permutation of $\{1, \dots, n\}$ is chosen uniformly. Find the expected number of fixed points.
5. How many rolls of a fair die are needed, on average, to see all six faces?
6. A fair coin is tossed 100 times. Use the central limit theorem to approximate the probability of at least 60 heads.
7. Find the stationary distribution of the Markov chain with transition matrix $\begin{pmatrix} 0.9 & 0.1 \\ 0.5 & 0.5 \end{pmatrix}$.

| Problem | Answer |
|---|---|
| 6B1 | $\tfrac{2}{11}$ |
| 6B2 | $\tfrac{0.0099}{0.0594} = \tfrac16 \approx 0.167$ |
| 6B3 | $E[X] = \tfrac1\lambda$, $\operatorname{Var}(X) = \tfrac{1}{\lambda^2}$ |
| 6B4 | $1$, for every $n$ (indicator variables) |
| 6B5 | $6\left(1 + \tfrac12 + \cdots + \tfrac16\right) = 14.7$ |
| 6B6 | About $0.029$, using $P(Z \ge 1.9)$ with continuity correction (exact: about $0.028$) |
| 6B7 | $\left(\tfrac56, \tfrac16\right)$ |

---

# C. Fourier Analysis

**Duration:** about 8 weeks.

**Books:**
- *Fourier Analysis: An Introduction* — Elias Stein and Rami Shakarchi. Main text.
- *Fourier Analysis* — T. W. Körner. Short chapters full of history and applications; read for enjoyment alongside.

## Schedule

| Week | Topics | Stein & Shakarchi |
|---|---|---|
| 1 | Where Fourier series come from: the vibrating string and the heat equation | Ch. 1 |
| 2–3 | Fourier coefficients, uniqueness, convolution, good kernels, Fejér and Abel summability | Ch. 2 |
| 4–5 | Mean-square convergence, Parseval's identity, pointwise convergence, the Gibbs phenomenon | Ch. 3 |
| 6 | Applications, selectively: the isoperimetric inequality, Weyl equidistribution, the heat equation on the circle | Ch. 4 |
| 7 | The Fourier transform on $\mathbb{R}$: inversion, Plancherel, Poisson summation, the uncertainty principle | Ch. 5 |
| 8 | Finite Fourier analysis: the discrete Fourier transform and the FFT | Ch. 7 |

## Topics

- **Fourier series:** coefficients as inner products (Stage 1); trigonometric polynomials as best approximations.
- **Convergence:** where Stage 4 pays off. Convergence in mean square always holds for square-integrable functions; pointwise convergence needs more; continuity alone is not enough.
- **Convolution and kernels:** Dirichlet, Fejér and Poisson kernels; why averaging helps.
- **The Fourier transform:** inversion, Plancherel, convolution becomes multiplication, Poisson summation.
- **Sampling and the DFT:** aliasing, the discrete Fourier transform, the FFT's $O(n \log n)$ cost.
- **Applications:** the heat and wave equations (a preview of Stage 7 PDEs), signal filtering.

## You should be able to

- compute the Fourier series of simple piecewise functions;
- use Parseval's identity to evaluate sums such as $\sum 1/n^2$;
- explain the difference between mean-square, pointwise and uniform convergence of Fourier series;
- prove the convolution theorem for the Fourier transform;
- explain why the FFT is $O(n \log n)$, and what aliasing is.

## Experiments

- **Fourier visualizer:** draw a function and its partial Fourier sums; show the Gibbs overshoot near jumps, and how Fejér (Cesàro) averaging removes it.
- **Epicycles:** reconstruct a closed curve in the plane from rotating circles, using the Fourier coefficients of a complex-valued function.
- **FFT:** implement the radix-2 FFT, check it against the $O(n^2)$ DFT and NumPy's FFT, and plot runtime against $n$.
- **Signal filtering:** remove noise from a signal by zeroing high frequencies; demonstrate aliasing by sampling a sine wave too slowly.

## Set 6C — Exit Check

1. Find the Fourier series of $f(x) = x$ on $(-\pi, \pi)$.
2. Apply Parseval's identity to the series in #1 to show that $\sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6}$.
3. Find the Fourier series of the square wave $f(x) = \operatorname{sign}(x)$ on $(-\pi, \pi)$. Evaluate it at $x = \pi/2$ to get a series for $\pi$.
4. With the convention $\hat f(\xi) = \int_{-\infty}^{\infty} f(x)\, e^{-2\pi i x \xi}\,dx$, compute the Fourier transform of $e^{-|x|}$.
5. Prove that $\widehat{f * g} = \hat f \, \hat g$ for integrable $f$ and $g$.
6. Compute the DFT of the length-4 vectors $(1, 0, 0, 0)$ and $(1, 1, 1, 1)$, and explain the pattern.

| Problem | Answer |
|---|---|
| 6C1 | $2\sum_{n \ge 1} \frac{(-1)^{n+1}}{n} \sin nx$ |
| 6C2 | $\tfrac1\pi\int_{-\pi}^{\pi} x^2\,dx = \tfrac{2\pi^2}{3} = \sum \tfrac{4}{n^2}$ |
| 6C3 | $\tfrac{4}{\pi}\sum_{n \text{ odd}} \tfrac{\sin nx}{n}$; at $\pi/2$: $\tfrac\pi4 = 1 - \tfrac13 + \tfrac15 - \cdots$ |
| 6C4 | $\dfrac{2}{1 + 4\pi^2\xi^2}$ |
| 6C6 | $(1, 1, 1, 1)$ and $(4, 0, 0, 0)$: a spike has a flat spectrum, a constant has a single frequency |

---

# D. Optimization

**Duration:** about 7 weeks.

**Book:** *Convex Optimization* — Stephen Boyd and Lieven Vandenberghe. Free online, with Stanford EE364A lectures that follow it.

## Schedule

| Week | Topics | Boyd & Vandenberghe |
|---|---|---|
| 1 | Convex sets: hyperplanes, cones, separating hyperplanes | Ch. 2 |
| 2 | Convex functions: first- and second-order conditions, operations preserving convexity | Ch. 3 |
| 3 | Convex problems: LP, QP, least squares, standard forms | Ch. 4 |
| 4–5 | Duality: the Lagrangian, weak and strong duality, Slater's condition, KKT conditions | Ch. 5 |
| 6 | Unconstrained minimization: gradient descent, Newton's method, convergence | Ch. 9 |
| 7 | Equality constraints and interior-point methods (overview) | Ch. 10–11, selected |

## Topics

- **Convexity:** convex sets and functions; why a local minimum of a convex function is global.
- **Problem classes:** linear programs, quadratic programs, least squares, and recognizing convex problems in disguise.
- **Duality:** the Lagrange dual, weak and strong duality, Slater's condition, shadow prices.
- **Optimality:** the KKT conditions, extending Lagrange multipliers (Stage 2) to inequality constraints.
- **Algorithms:** gradient descent and its dependence on conditioning, Newton's method, projected gradient, barrier methods.

## You should be able to

- prove that a function is convex using the definition, the Hessian, or composition rules;
- formulate a practical problem as an LP or QP;
- derive a dual problem and interpret the dual variables;
- write down and solve the KKT conditions for small problems;
- explain why gradient descent is slow on ill-conditioned problems, and why Newton's method isn't.

## Experiments

- **Gradient descent vs. Newton:** on quadratics with increasing condition number, plot the error against iterations for both methods on a log scale.
- **Projected gradient:** minimize a quadratic over a box or a simplex, visualizing the iterates in 2D.
- **A small LP solver:** solve 2D LPs by enumerating vertices, then implement a simple simplex or barrier method; check against SciPy's `linprog`.
- **Least squares with regularization:** compare ordinary, ridge ($\ell_2$) and lasso ($\ell_1$) fits, and watch $\ell_1$ produce sparse solutions.

## Set 6D — Exit Check

1. Which of these are convex on the stated domain: $x^2$, $e^x$, $|x|$, $x^3$ on $\mathbb{R}$; $-\log x$, $\sqrt{x}$ on $x > 0$?
2. Prove that a local minimum of a convex function is a global minimum.
3. Minimize $x^2 + y^2$ subject to $x + 2y \ge 4$, using the KKT conditions. Find the multiplier.
4. Maximize $3x + 2y$ subject to $x + y \le 4$, $x + 3y \le 6$, $x, y \ge 0$. Write the dual and check that the optimal values agree.
5. Gradient descent with fixed step $t$ is applied to $f(\mathbf{x}) = \tfrac12 \mathbf{x}^T A \mathbf{x}$ with $A = \operatorname{diag}(1, 10)$. For which $t$ does it converge? Which $t$ is optimal, and what is the resulting contraction factor?
6. Find the dual function of: minimize $\mathbf{x}^T\mathbf{x}$ subject to $A\mathbf{x} = \mathbf{b}$.

| Problem | Answer |
|---|---|
| 6D1 | Convex: $x^2$, $e^x$, $\lvert x\rvert$, $-\log x$. Not convex: $x^3$; $\sqrt x$ is concave |
| 6D3 | $(x, y) = \left(\tfrac45, \tfrac85\right)$, minimum $\tfrac{16}{5}$, multiplier $\lambda = \tfrac85$ |
| 6D4 | Maximum $12$ at $(4, 0)$. Dual: minimize $4u + 6v$ s.t. $u + v \ge 3$, $u + 3v \ge 2$, $u, v \ge 0$; optimum $(u, v) = (3, 0)$, value $12$ |
| 6D5 | Converges for $0 < t < 0.2$; optimal $t = \tfrac{2}{11}$, contraction factor $\tfrac{9}{11}$ |
| 6D6 | $g(\boldsymbol\nu) = -\tfrac14 \boldsymbol\nu^T A A^T \boldsymbol\nu - \mathbf{b}^T \boldsymbol\nu$ |

---

# E. Discrete Mathematics

**Duration:** about 7 weeks.

**Books:**
- *Concrete Mathematics* — Ronald Graham, Donald Knuth and Oren Patashnik. Main text for weeks 1–6. Do the warmups and basics; the research problems are optional.
- *Introduction to Graph Theory* — Robin Wilson. Short and readable; for week 7, since Concrete Mathematics doesn't cover graphs.

## Schedule

| Week | Topics | Source |
|---|---|---|
| 1 | Recurrent problems: Tower of Hanoi, lines in the plane, the Josephus problem | *Concrete Mathematics* Ch. 1 |
| 2 | Sums: manipulation, perturbation, finite calculus | Ch. 2 |
| 3 | Binomial coefficients and identities | Ch. 5 |
| 4 | Special numbers: Stirling, harmonic, Fibonacci | Ch. 6 |
| 5 | Generating functions: solving recurrences, convolutions | Ch. 7 |
| 6 | Asymptotics: $O$ notation, Euler–Maclaurin summation | Ch. 9 |
| 7 | Graph theory: trees, Euler and Hamilton paths, planarity, coloring | Wilson |

## Topics

- **Recurrences:** solving linear recurrences with characteristic equations and with generating functions.
- **Sums:** closed forms, perturbation, finite differences as a discrete calculus.
- **Combinatorics:** binomial coefficients, combinatorial proofs, special numbers.
- **Generating functions:** formal power series as a tool for counting.
- **Asymptotics:** precise $O$, $\Theta$ and $\sim$ statements; Stirling's formula; Euler–Maclaurin summation (linking to Stage 5 quadrature).
- **Graphs:** trees and spanning trees, Euler's formula for planar graphs, coloring.

## You should be able to

- solve linear recurrences with constant coefficients by two methods;
- prove binomial identities both algebraically and by counting;
- derive a generating function from a recurrence and extract a closed form;
- state the asymptotic growth of $H_n$ and $n!$ precisely;
- use Euler's formula to prove that a graph is not planar.

## Experiments

- **Recurrence explorer:** compute recurrence terms exactly with big integers, compare with the closed form, and check that the ratio of consecutive Fibonacci numbers converges to the golden ratio.
- **Generating functions:** expand a generating function's power series with a small polynomial-arithmetic library, and check its coefficients against brute-force counting.
- **Asymptotics:** plot $H_n - \ln n$ to estimate Euler's constant $\gamma$; check Stirling's formula and its relative error.
- **Graph algorithms:** generate random graphs, count spanning trees with the matrix-tree theorem (a determinant, from Stage 1), and compare with Cayley's formula for complete graphs.

## Set 6E — Exit Check

1. Solve $a_n = a_{n-1} + 2a_{n-2}$ with $a_0 = 0$, $a_1 = 1$.
2. The Tower of Hanoi satisfies $T_n = 2T_{n-1} + 1$, $T_0 = 0$. Find a closed form and prove it.
3. Find the generating function $F(z) = \sum_{n \ge 0} F_n z^n$ of the Fibonacci numbers ($F_0 = 0$, $F_1 = 1$).
4. Prove $\sum_{k=0}^{n} \binom{n}{k}^2 = \binom{2n}{n}$ with a counting argument.
5. How many binary strings of length 5 contain no two consecutive 1s? Generalize to length $n$.
6. How many spanning trees does the complete graph $K_4$ have?
7. Use Euler's formula to prove that $K_5$ is not planar.

| Problem | Answer |
|---|---|
| 6E1 | $a_n = \dfrac{2^n - (-1)^n}{3}$ |
| 6E2 | $T_n = 2^n - 1$ |
| 6E3 | $F(z) = \dfrac{z}{1 - z - z^2}$ |
| 6E5 | $13$; in general $F_{n+2}$ |
| 6E6 | $16$ (Cayley: $n^{n-2}$) |
| 6E7 | A simple planar graph with $V \ge 3$ has $E \le 3V - 6$; $K_5$ has $E = 10 > 9$ |

---

# Proof Traps to Add

Add these to your sheet from earlier stages:

**Complex analysis**
- Complex differentiable at a point is not the same as analytic; analyticity needs an open set.
- Cauchy's theorem needs the function to be analytic on and inside the contour, with no singularities inside.
- $\log z$ and $z^a$ need a branch; identities like $\log(zw) = \log z + \log w$ can fail.

**Probability**
- $P(A \mid B) \neq P(B \mid A)$: confusing them is the base-rate fallacy.
- Disjoint events are not independent (unless one has probability zero).
- Uncorrelated does not imply independent.
- The law of large numbers and the CLT need finite moments; the Cauchy distribution breaks both.

**Fourier analysis**
- The Fourier series of a continuous function need not converge pointwise everywhere.
- Mean-square convergence does not imply pointwise convergence.
- Partial sums overshoot near jumps by about 9% of the jump (Gibbs), however many terms you take.
- Check which Fourier transform convention a source uses; constants differ.

**Optimization**
- A local minimum is global only for convex problems.
- KKT conditions are sufficient under convexity, and necessary only under a constraint qualification.
- Strong duality needs a condition such as Slater's; it can fail.

**Discrete mathematics**
- $f \sim g$ and $f = O(g)$ are different statements.
- A formal power series manipulation is valid even where the series diverges; an analytic one isn't.
- Check base cases and initial conditions: they fix the constants in a closed form.

# Ready for Stage 7 When

- You have completed at least two modules and can solve most of their exit checks without notes.
- You have completed the Stage 6 prerequisites for the Stage 7 subject you want to start (see "What Stage 7 needs" above).
- You can explain, for each module you studied, what its central theorem is and why it matters.
