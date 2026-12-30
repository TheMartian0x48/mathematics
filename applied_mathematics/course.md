# A Long-Term Path into Applied Mathematics

## Philosophy

Approach mathematics as a multi-year intellectual journey rather than a course with a fixed destination.

The direction:

- **Breadth:** Explore different branches of mathematics instead of specializing early.
- **Depth:** Understand theory, derive important results, solve exercises and develop mathematical intuition.
- **Computing:** Use programming to experiment with mathematical concepts, not as a replacement for understanding them.
- **Freedom:** Follow interesting topics even when they have no immediate practical application.

The guiding principle is **mathematics-first, computation-assisted**.

## Starting Point

This plan assumes first-year university mathematics:

- **Single-variable calculus:** limits, derivatives, integrals, Taylor polynomials, basic series.
- **Introductory linear algebra:** matrices, Gaussian elimination, determinants, and computing eigenvalues of small matrices.
- **Some exposure to proofs**, even if informal.

Stage 0 is a short check of the tools needed for rigorous work: proofs and logic, algebra and inequalities, and complex numbers. Stage 1 then goes through calculus and linear algebra again. Linear algebra is rebuilt rigorously, through linear maps. Calculus is rebuilt for fluency, with the standard theorems derived; its foundations (completeness, the construction of the integral, uniform convergence) are proved in Stage 4. After that the plan moves into multivariable and vector calculus, differential equations, analysis and numerical methods.

---

# 1. Overall Roadmap

Suggested duration: 2½–3 years at a relaxed pace (6–8 hours a week).

| Stage | Subject | Estimated Duration |
|---|---|---|
| 0 | Proofs, Algebra and Complex Numbers | 1–2 weeks |
| 1 | Single-Variable Calculus and Linear Algebra | 5–7 months |
| 2 | Multivariable and Vector Calculus | 3–4 months |
| 3 | Differential Equations and Dynamical Systems | 3–4 months |
| 4 | Real Analysis | 3–4 months |
| 5 | Numerical Mathematics | 3–4 months |
| 6 | Mathematical Breadth | 4–6 months |
| 7 | Advanced Applied Mathematics | 6+ months |

These are planning estimates, not deadlines. Adjacent stages can overlap. In particular, Real Analysis (Stage 4) works well alongside Stage 3 at a slower pace.

## Why this order

- **Stage 0 checks only proof, algebra and complex-number skills** because Stage 1 depends on them from the first week. Axler expects you to read and write proofs from the first page, and complex numbers appear as soon as eigenvalues do.
- **Calculus and linear algebra come next, together** because everything after them uses both. The derivative of a multivariable function is a linear map. The Hessian test is a statement about positive-definite matrices. Linear systems of ODEs are solved with eigenvalues.
- **Multivariable calculus precedes ODEs** so that systems, phase portraits and vector fields feel natural.
- **Real analysis precedes numerical mathematics** because questions like "does this method converge, and how fast?" are analysis questions. Stage 4 also proves the single-variable calculus that Stages 1–3 used, so by then you have the intuition and examples that make the proofs meaningful.
- **Breadth subjects come late** because the main ones (Fourier, complex analysis, probability) depend on all of the above.

# 2. Detailed Curriculum

## Stage 0 — Proofs, Algebra and Complex Numbers

A 1–2 week check, not a refresher course. You work timed problem sets in three areas and revisit only the areas that fail:

1. Proofs and logic
2. Algebra and inequalities
3. Complex numbers

Complex numbers are included on purpose. They are often skipped in first year, but Stage 1 (complex eigenvalues) and Stage 3 (oscillating solutions $e^{i\omega t}$) need them.

See **stage_0.md** for the problem sets and the remediation guide.

## Stage 1 — Single-Variable Calculus and Linear Algebra

The most important stage. Both subjects are familiar, but this time they go deeper: linear algebra rigorously, calculus with full derivations and fluent technique. The two tracks run in parallel, about 3.5 hours a week each. Week 1 is an entry check that shows where to move quickly and where to slow down.

See **stage_1.md** for the week-by-week schedule, the checkpoints, the entry problem sets and the experiments.

### A. Calculus

The aim is to move from *remembering* calculus to *deriving* it, and using it fluently. The deeper foundations are proved in Stage 4.

| Topic | What to Understand |
|---|---|
| Limits and continuity | $\varepsilon$–$\delta$ definitions, standard limits, infinitesimals; the intermediate and extreme value theorems (stated) |
| Derivatives | Rolle, the mean value theorem, Cauchy, L'Hôpital; Taylor's formula with remainder |
| Investigating functions | Extrema, convexity, asymptotes, curve sketching, curvature |
| The indefinite integral | Substitution, integration by parts, partial fractions |
| The definite integral | Integral sums, the fundamental theorem, improper integrals |
| Applications of the integral | Area, arc length, volume, work, centers of mass |
| Series | Convergence tests, power series, Taylor series |

### B. Linear Algebra

The aim is to move from *computing with matrices* to *understanding linear maps*. Matrices are only their representations in a chosen basis.

| Topic | What to Understand |
|---|---|
| Vector spaces | Abstract spaces, subspaces, span, independence, basis, dimension |
| Linear maps | Null space, range, rank–nullity theorem |
| Matrices of linear maps | Change of basis, similarity |
| Eigenvalues | Existence over $\mathbb{C}$, invariant subspaces, diagonalizability |
| Inner product spaces | Orthonormal bases, Gram–Schmidt, orthogonal projection, least squares |
| Spectral theorem | Self-adjoint operators have orthonormal eigenbases |
| Singular value decomposition | Geometry of any linear map; low-rank approximation |
| Quadratic forms and $e^{At}$ | Positive definiteness, principal axes, a preview of linear ODEs |

**Books:**
- *Differential and Integral Calculus* (2 vols.) — N. Piskunov. Main calculus text.
- *Linear Algebra Done Right* (4th ed.) — Sheldon Axler. Main linear algebra text, free online.
- *Introduction to Linear Algebra* — Gilbert Strang. Computation, least squares, SVD and applications.
- *Problems in Mathematical Analysis* — B. P. Demidovich. Main calculus problem source, in the same order as Piskunov; gives answers, not worked solutions.

## Stage 2 — Multivariable and Vector Calculus

Calculus in several variables, with the derivative understood as the best linear approximation.

### A. Differential calculus

| Topic | What to Understand |
|---|---|
| Partial and directional derivatives | Change along a direction |
| The derivative as a linear map | The Jacobian matrix, differentiability vs. existence of partials |
| Chain rule | Composition of linear approximations |
| Taylor's theorem in several variables | Gradient and Hessian |
| Extrema | Classification via eigenvalues of the Hessian |
| Lagrange multipliers | Constrained optimization and its geometry |
| Inverse and implicit function theorems | Statements, intuition and use, without full proofs yet |

### B. Integral and vector calculus

| Topic | What to Understand |
|---|---|
| Multiple integrals | Fubini's theorem, change of variables, the Jacobian determinant |
| Vector fields | Gradient fields, conservative fields, potentials |
| Divergence and curl | Local expansion and rotation |
| Line and surface integrals | Work, circulation, flux |
| Green's, Stokes' and divergence theorems | One idea: boundary integrals equal interior integrals |

**Books:**
- *Vector Calculus* — Jerrold Marsden and Anthony Tromba. Main text.
- *Div, Grad, Curl, and All That* — H. M. Schey. Short and physical; read alongside part B.
- *Vector Calculus, Linear Algebra, and Differential Forms* — Hubbard and Hubbard. Optional, for a more rigorous and unified treatment.

**Computational experiments:**

- Visualize gradient fields and level curves together, and check that they are orthogonal.
- Run gradient descent on 2D landscapes (quadratic, Rosenbrock) and relate its behavior to the Hessian's eigenvalues.
- Estimate a multiple integral with a grid and with Monte Carlo sampling; compare how the error scales.
- Check Stokes' and the divergence theorem numerically on a non-trivial field.
- Build a vector field explorer that shows divergence and curl as colored overlays.

See **stage_2.md** for the week-by-week schedule, the checkpoints, the experiments and an exit problem set.

## Stage 3 — Differential Equations and Dynamical Systems

This is where mathematics starts describing systems that change.

### A. Linear theory

- First-order equations: a quick review, then the existence and uniqueness theorem (Picard iteration).
- Second-order linear equations, resonance, and complex exponential solutions.
- Linear systems $\mathbf{x}' = A\mathbf{x}$, solved with eigenvalues and the matrix exponential.
- Classification of 2D linear systems: the trace–determinant plane.

### B. Nonlinear dynamics

- Equilibria and linearization.
- Stability: Lyapunov functions and nullclines.
- Bifurcations in one and two dimensions.
- Limit cycles and the Poincaré–Bendixson theorem (statement and use).
- Chaos: the Lorenz system and the logistic map.

**Books:**
- *Differential Equations with Applications and Historical Notes* — George F. Simmons. For part A.
- *Nonlinear Dynamics and Chaos* — Steven Strogatz. Main text for part B.
- *Differential Equations, Dynamical Systems, and an Introduction to Chaos* — Hirsch, Smale and Devaney. Optional, more linear-algebraic.

### Programming Experiments

| Experiment | Mathematical Concepts |
|---|---|
| Phase portrait plotter | Linear systems, trace–determinant classification |
| Pendulum simulation | Nonlinear ODEs, energy, separatrices |
| Mass–spring–damper | Second-order linear ODEs, resonance |
| Lorenz attractor | Chaos, sensitive dependence |
| Logistic map bifurcation diagram | Period doubling, discrete dynamics |

See **stage_3.md** for the week-by-week schedule, the checkpoints, the experiments and an exit problem set.

## Stage 4 — Real Analysis

This stage proves the single-variable calculus used since Stage 1, then extends analysis to the tools later stages need. Applied mathematicians need these: convergence of numerical methods, Fourier series, existence of ODE solutions and error bounds are all analysis.

**Topics:**

- **The real numbers and completeness:** the least upper bound property, the Archimedean property, monotone convergence, Bolzano–Weierstrass, Cauchy sequences.
- **Single-variable calculus, proved:** the intermediate and extreme value theorems, uniform continuity, the mean value theorem and Taylor's theorem; the Riemann integral constructed and the fundamental theorem proved.
- **Topology of $\mathbb{R}$, then metric spaces:** open and closed sets, compactness, connectedness.
- **Completeness revisited:** Cauchy sequences, complete metric spaces, the contraction mapping theorem (which proves Picard's existence theorem from Stage 3).
- **Series in more depth:** rearrangements, double series.
- **Sequences and series of functions:** uniform convergence, the Weierstrass M-test, and swapping limits with integrals and derivatives.
- **Integration in more depth:** Lebesgue's criterion for Riemann integrability (statement), and a preview of why the Lebesgue integral exists.
- **Analysis in $\mathbb{R}^n$:** the derivative as a linear map, and proofs of the inverse and implicit function theorems.

**Books:**
- *Understanding Analysis* — Stephen Abbott. Main text; work through chapters 1–7 and parts of 8.
- *Vector Calculus, Linear Algebra, and Differential Forms* — Hubbard and Hubbard. For analysis in $\mathbb{R}^n$.
- *Principles of Mathematical Analysis* — Walter Rudin. Optional, a terser and harder alternative.

**Computational experiments:**

- Iterate contraction maps (e.g. $\cos x$, Newton's map) and compare the observed convergence rate with the contraction constant.
- Run Picard iteration for $y' = y$, $y(0) = 1$, and watch the iterates become the Taylor polynomials of $e^x$.
- Plot partial sums of the Weierstrass function, which is continuous everywhere but differentiable nowhere.
- Rearrange the alternating harmonic series to converge to a chosen target.

See **stage_4.md** for the week-by-week schedule, the checkpoints, the experiments and an exit problem set.

## Stage 5 — Numerical Mathematics

Connect mathematical theory with programming: how to solve problems approximately, and how to know how good the approximation is.

| Subject | Topics |
|---|---|
| Floating-point arithmetic | Machine epsilon, rounding, cancellation, conditioning vs. stability |
| Root finding | Bisection, Newton, secant; orders of convergence |
| Interpolation | Polynomial interpolation, Runge's phenomenon, Chebyshev nodes, splines |
| Numerical integration | Trapezoidal, Simpson, Gaussian quadrature; error estimates |
| Numerical linear algebra | LU with pivoting, Householder QR, least squares, eigenvalue algorithms, conjugate gradient |
| Numerical ODEs | Euler, Runge–Kutta, stiffness, implicit methods, symplectic integrators |
| Optimization | Gradient descent, Newton's method, quasi-Newton (BFGS) |

**Books:**
- *An Introduction to Numerical Analysis* — Endre Süli and David Mayers. Main text, more rigorous than most.
- *Numerical Linear Algebra* — Lloyd N. Trefethen and David Bau. For the linear algebra part; short and excellent.
- *Numerical Analysis* — Burden and Faires. Alternative with more worked examples.

### Experiments

1. Write a small numerical methods library in Odin, tested against NumPy/SciPy.
2. Plot error vs. step size on log–log axes for each integration and ODE method, and read off the order of convergence.
3. Investigate catastrophic cancellation, e.g. $(1 - \cos x)/x^2$ for small $x$.
4. Show Runge's phenomenon with equispaced nodes and fix it with Chebyshev nodes.
5. Integrate the pendulum with RK4 and with a symplectic method over long times, and compare energy drift.
6. Implement the same algorithm several ways and measure where floating-point precision, memory layout and computational complexity matter.

See **stage_5.md** for the week-by-week schedule, the checkpoints, the experiments and an exit problem set.

## Stage 6 — Explore Mathematical Breadth

Treat this as an exploration stage, not a rigid sequence. Check the prerequisites table under Stage 7 before choosing: some Stage 7 subjects require particular Stage 6 subjects.

### A. Complex Analysis

**Topics:** analytic functions, the Cauchy–Riemann equations, conformal maps, Cauchy's theorem and integral formula, Laurent series, residues, and evaluating real integrals by contour integration.

**Books:** *Visual Complex Analysis* — Tristan Needham (intuition); *Complex Variables and Applications* — Brown and Churchill (technique).

### B. Probability

**Topics:** probability spaces, conditional probability, random variables, distributions, expectation and variance, joint distributions, the law of large numbers, the central limit theorem, Markov chains.

**Book:** *Introduction to Probability* — Joseph Blitzstein and Jessica Hwang.

### C. Fourier Analysis

**Topics:** Fourier series, convergence (where analysis pays off), the Fourier transform, convolution, Parseval/Plancherel, sampling, the discrete Fourier transform and the FFT.

**Books:** *Fourier Analysis: An Introduction* — Stein and Shakarchi (main); *Fourier Analysis* — T. W. Körner (for enjoyment and history).

### D. Optimization

**Topics:** convex sets and functions, duality, KKT conditions, linear and quadratic programming, interior-point methods.

**Book:** *Convex Optimization* — Stephen Boyd and Lieven Vandenberghe (free online).

### E. Discrete Mathematics

**Topics:** combinatorics, recurrences, generating functions, asymptotics, graph theory.

**Books:** *Concrete Mathematics* — Graham, Knuth and Patashnik; *Introduction to Graph Theory* — Robin Wilson (for graph theory, which Concrete Mathematics doesn't cover).

See **stage_6.md** for how to choose, a schedule for each subject, experiments and exit problems.

## Stage 7 — Advanced Applied Mathematics

Once you have the foundations, explore these at your own pace. You don't need to study all of them.

| Subject | Interesting Question | Prerequisites | Starting Book |
|---|---|---|---|
| Partial differential equations | How do heat and waves propagate? | Stages 2–4, Fourier analysis | *Partial Differential Equations: An Introduction* — Walter Strauss |
| Dynamical systems (advanced) | How does chaos emerge from simple rules? | Stages 3–4 | Hirsch, Smale and Devaney |
| Differential geometry | How do we describe curved spaces? | Stages 1–2, 4 | *Differential Geometry of Curves and Surfaces* — Manfredo do Carmo |
| Stochastic processes | How does randomness evolve over time? | Probability, Stage 4 | *Introduction to Stochastic Processes* — Gregory Lawler |
| Continuum mechanics | How do solids and fluids behave? | Stage 2, PDEs | *A First Course in Continuum Mechanics* — Gonzalez and Stuart |
| Mathematical physics | How can physical laws be expressed mathematically? | Complex analysis, Fourier, PDEs | *Mathematical Methods in the Physical Sciences* — Mary Boas |

See **stage_7.md** for suggested pathways, an outline of each subject, experiments and capstone projects.

---

# 3. Parallel Programming Curriculum

Let programming projects follow your mathematics.

## Mathematical Computing Lab

| Project | Stage | Mathematical Concepts |
|---|---|---|
| Linear algebra toolkit | 1 | Vectors, matrices, decompositions |
| Taylor and convergence visualizer | 1 | Taylor polynomials, series, uniform convergence |
| Vector field explorer | 2 | Gradient, divergence, curl |
| Phase portrait and particle simulator | 3 | ODEs, numerical integration |
| Contraction mapping explorer | 4 | Fixed points, Picard iteration |
| Numerical methods library | 5 | All of Stage 5 |
| Complex function visualizer (domain coloring) | 6 | Analytic functions, conformal maps |
| Fourier visualizer | 6 | Fourier series, FFT |
| Monte Carlo laboratory | 6 | Probability, the central limit theorem |
| Fluid simulator | 7 | Vector calculus, PDEs |

### Languages and Tools

Keep the toolset small so the programming stays in service of the mathematics.

- **Odin:** the main language for libraries and simulations. Use the bundled `vendor:raylib` for interactive visualization.
- **Python (NumPy, SciPy, Matplotlib):** quick experiments, plots, and reference results to test your own implementations against.
- **Optional later:** C++, Go or Vulkan, if a specific project needs them (e.g. a GPU fluid simulator in Stage 7).

### Implementation Principle

Don't implement a mathematical algorithm as a black box.

1. Derive what it does.
2. Understand its assumptions.
3. Implement it.
4. Compare the result with a trusted reference.

---

# 4. How to Study Each Subject

Use the same learning cycle for every subject.

1. **Understand:** Read the theory. Understand definitions, notation and fundamental concepts.
2. **Derive:** Work through derivations and proofs. Close the book and reconstruct the key ones.
3. **Practice:** Solve exercises, including proofs and challenging problems.
4. **Implement:** Write a small program that explores or applies the mathematics.
5. **Visualize:** Create graphs, animations or simulations where appropriate.
6. **Reflect:** Write down what you understood, what confused you and what you want to explore next.

## Suggested Weekly Schedule

Aim for approximately 6–8 hours a week.

| Activity | Weekly Time |
|---|---:|
| Textbook reading and reconstructing proofs | 2 hours |
| Exercises and proof writing | 3 hours |
| Programming experiments | 1.5 hours |
| Reviewing notes and mistakes | 30 minutes |

Don't feel obligated to keep this schedule every week. Some weeks you might spend all your time solving problems; others you might spend an entire weekend on a simulation.

---

# 5. First Three Months

## Weeks 1–2 — Stage 0

Work through the three problem sets in **stage_0.md** (proofs and logic, algebra and inequalities, complex numbers), repair any weak areas and retest. If everything passes in the first week, start Stage 1 early.

## Weeks 3–13 — Stage 1, Both Tracks in Parallel

| Weeks | Calculus (Piskunov) | Linear Algebra (Axler) |
|---|---|---|
| 3 | Entry check: Set D | Entry check: Set E |
| 4–6 | Number, variable, function; limits; continuity | Vector spaces, basis, dimension (Ch. 1–2) |
| 7–10 | The derivative and differential; Rolle, the mean value theorem, L'Hôpital, Taylor's formula | Linear maps, rank–nullity, matrices, change of basis (Ch. 3) |
| 11–13 | Investigating functions; curvature | Eigenvalues and diagonalizability (Ch. 5) |

**Build:** a small linear algebra toolkit in Odin (vectors, matrices, change of basis) with a raylib visualizer that shows a 2×2 matrix acting on the plane, plus a Taylor-polynomial visualizer.

After these three months, continue Stage 1 using the schedule in **stage_1.md**.

---

# 6. Additional Learning Resources

| Resource | Purpose |
|---|---|
| 3Blue1Brown (*Essence of Linear Algebra*, *Essence of Calculus*, *Differential Equations*) | Visual intuition |
| MIT OpenCourseWare (18.06, 18.02, 18.03, 18.100, 18.330) | University lectures and problem sets matching Stages 1–5 |
| Paul's Online Math Notes | Explanations and practice |
| Wolfram MathWorld | Mathematical reference |
| Project Euler | Mathematical programming challenges |

Use visual resources as supplements, not substitutes for textbooks and exercises.

---

# 7. Initial Book Collection

Don't buy ten books immediately. Start with these, and buy later books when you reach their stage.

| Book | Author | Purpose |
|---|---|---|
| Differential and Integral Calculus | N. Piskunov | Stage 1 calculus main text (Vol. 1 first) |
| Linear Algebra Done Right | Sheldon Axler | Stage 1 linear algebra main text (free online) |
| Introduction to Linear Algebra | Gilbert Strang | Stage 1 computation and applications |
| Vector Calculus | Marsden and Tromba | Stage 2 main text |

Add Demidovich's *Problems in Mathematical Analysis* as the calculus problem book. Buy *How to Prove It* (Velleman) only if Stage 0 shows gaps in proofs and logic.

Next purchases, in order: Strogatz (Stage 3), Abbott (Stage 4), Süli and Mayers or Trefethen and Bau (Stage 5).

---

# Guiding Principles

- Don't rush through textbooks.
- Solve exercises, including difficult ones.
- Don't avoid proofs just because your goal is applied mathematics.
- Don't immediately search for programming applications of every concept.
- Allow yourself to spend a month exploring something simply because it is interesting.
- Don't turn mathematics into a collection of projects.
- It's perfectly fine to spend two weeks understanding why the spectral theorem matters without building anything.
- It's equally fine to spend a weekend making a beautiful visualization of a concept you barely understand yet.

The programming is your experimental laboratory. Mathematics is the subject you're actually learning.

## First Objective

Understand linear algebra deeply enough that you see a matrix as a linear map in a chosen basis, and can predict what it does to space from its eigenvalues and singular values.

That's a wonderful place to begin.
