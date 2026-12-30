# Stage 7 — Advanced Applied Mathematics

## Purpose

Earlier stages each had one main book and a week-by-week schedule. This one doesn't. Stage 7 is a menu of six subjects, and the main change is in *how* you study:

- **From schedules to self-direction:** you choose what to study, in what order, and when a subject is finished.
- **From one textbook to several sources:** at this level no single book covers everything. You'll read the main text alongside a second, harder book, survey articles and occasionally a research paper.
- **From exercises to projects:** each subject ends with a small independent project, and the stage ends with a capstone.

Expected duration: **6+ months**, open-ended. Each module below takes 2–4 months. Most people do two to four of them, not all six.

## Before You Start

You should have finished Stages 1–5 and the Stage 6 subjects your chosen modules need (see the table below, and "Ready for Stage 7" in **stage_6.md**). In particular, you should be comfortable with:

- rigorous analysis: uniform convergence, metric spaces, the contraction mapping theorem (Stage 4);
- linear and nonlinear ODEs and phase portraits (Stage 3);
- vector calculus and the integral theorems (Stage 2);
- numerical methods for ODEs and linear systems, including stability (Stage 5).

## How to Split the Week

| Activity | Weekly Time |
|---|---:|
| Reading the main text and a second source | 2.5 hours |
| Exercises and derivations | 2.5 hours |
| Project work | 2 hours |
| Writing up results | 30 minutes |

As a project grows, it's fine to let it take most of the week for a while.

---

# How to Choose

## Prerequisites

| Module | Interesting Question | Prerequisites | Duration |
|---|---|---|---|
| A. Partial differential equations | How do heat and waves propagate? | Stages 2–4, Fourier analysis | 3–4 months |
| B. Dynamical systems (advanced) | How does chaos emerge from simple rules? | Stages 3–4 | 2–3 months |
| C. Differential geometry | How do we describe curved spaces? | Stages 1–2, 4 | 3–4 months |
| D. Stochastic processes | How does randomness evolve over time? | Probability, Stage 4 | 3–4 months |
| E. Continuum mechanics | How do solids and fluids behave? | Stage 2, Module A | 3–4 months |
| F. Mathematical physics | How can physical laws be expressed mathematically? | Complex analysis, Fourier analysis, Module A | 3–4 months |

## Suggested Pathways

Choose a pathway that ends in a capstone project you actually want to build.

- **Continuum route:** A (PDEs) → E (continuum mechanics) → capstone: a fluid simulator.
- **Stochastic route:** D (stochastic processes), then A (PDEs). The two meet in the link between Brownian motion and the heat equation. Capstone: a stochastic simulation study.
- **Geometric route:** C (differential geometry) → F (mathematical physics, Lagrangian and Hamiltonian mechanics) → B (advanced dynamical systems, Hamiltonian chaos).
- **Dynamics route:** B (advanced dynamical systems) → D (stochastic processes) for noise-driven systems, or → A for pattern formation in reaction–diffusion equations.

If you're unsure, start with **Module A**. PDEs are a prerequisite for two other modules and connect to almost everything.

---

# How to Study at This Level

## Reading advanced texts

- **Read with a pencil.** Advanced books skip steps on purpose. Fill in every "it is easy to see" yourself, at least the first few times.
- **Use two books.** When the main text is unclear, a second book's explanation of the same result usually helps. Each module names one starting book and one next book.
- **Skim, then read.** Read a chapter quickly for its structure: which theorems, and why they matter. Then read it slowly for the proofs.

## Reading papers

Toward the end of a module, try reading one paper: a classic one, or a survey. Use three passes:

1. Read the abstract, introduction, figures and conclusion. What is claimed?
2. Read the main argument while skipping the technical lemmas. How is it proved?
3. Work through one technical section in full.

## Writing up

For each module, write a short report of 3–6 pages, in LaTeX or Markdown with math. It should state the main results, give one proof you reconstructed in full, and describe your project with figures. Writing things up is how you find out what you don't yet understand.

## Projects

Every module ends with a project that combines derivation, implementation and comparison with a trusted reference, as in course.md's Implementation Principle. The capstone at the end of the stage is a larger version of the same thing.

---

# Module A — Partial Differential Equations

**Question:** How do heat and waves propagate?

**Starting book:** *Partial Differential Equations: An Introduction* — Walter Strauss.
**Next book:** *Partial Differential Equations* — Lawrence C. Evans, for the modern theory (Sobolev spaces, weak solutions). For numerics, *Finite Difference Methods for Ordinary and Partial Differential Equations* — Randall LeVeque.

## Outline

| Block | Topics |
|---|---|
| 1 | First-order PDEs and the method of characteristics; classification of second-order PDEs (elliptic, parabolic, hyperbolic) |
| 2 | The wave equation: d'Alembert's formula, domains of dependence and influence, energy conservation |
| 3 | The heat equation: the fundamental solution, the maximum principle, uniqueness, infinite propagation speed |
| 4 | Separation of variables and Fourier series on bounded domains; eigenfunction expansions |
| 5 | Laplace's equation: harmonic functions, the mean value property, Green's functions, Poisson's formula on the disk |
| 6 | Finite-difference methods: explicit and implicit schemes, stability, the CFL condition |

## You should be able to

- classify a second-order linear PDE and explain why each type behaves differently;
- solve the wave and heat equations on the line and on an interval;
- prove uniqueness for the heat equation using either the maximum principle or an energy argument;
- explain why the explicit heat-equation scheme needs $\Delta t \le \tfrac12 \Delta x^2$.

## Experiments

- A 1D heat-equation solver with explicit and Crank–Nicolson schemes. Increase $\Delta t$ past the stability limit and watch the explicit scheme blow up.
- A 1D wave-equation solver. Check the CFL condition, and compare with d'Alembert's formula.
- Solve Laplace's equation on a 2D grid with Jacobi and Gauss–Seidel iteration, and compare convergence rates.

## Set 7A — Problems

1. Solve $u_t = u_{xx}$ on $0 < x < \pi$ with $u(0, t) = u(\pi, t) = 0$ and $u(x, 0) = \sin x + 3 \sin 3x$.
2. Solve $u_{tt} = c^2 u_{xx}$ on $\mathbb{R}$ with $u(x, 0) = e^{-x^2}$ and $u_t(x, 0) = 0$. Describe the solution.
3. Classify $u_{xx} + 4u_{xy} + u_{yy} = 0$.
4. For the explicit scheme $u_j^{n+1} = u_j^n + r\,(u_{j+1}^n - 2u_j^n + u_{j-1}^n)$ with $r = \Delta t / \Delta x^2$, use von Neumann analysis to find the condition on $r$ for stability.

| Problem | Answer |
|---|---|
| 7A1 | $u = e^{-t}\sin x + 3e^{-9t}\sin 3x$ |
| 7A2 | $u = \tfrac12\left(e^{-(x - ct)^2} + e^{-(x + ct)^2}\right)$: two half-height bumps traveling left and right at speed $c$ |
| 7A3 | $B^2 - 4AC = 16 - 4 = 12 > 0$: hyperbolic |
| 7A4 | Amplification factor $1 - 4r\sin^2(k\Delta x/2)$; stable iff $r \le \tfrac12$ |

---

# Module B — Dynamical Systems (Advanced)

**Question:** How does chaos emerge from simple rules?

**Starting book:** *Differential Equations, Dynamical Systems, and an Introduction to Chaos* — Hirsch, Smale and Devaney.
**Next book:** *Nonlinear Oscillations, Dynamical Systems, and Bifurcations of Vector Fields* — John Guckenheimer and Philip Holmes.

## Outline

| Block | Topics |
|---|---|
| 1 | Linear systems in $\mathbb{R}^n$ revisited: stable, unstable and center subspaces |
| 2 | Local theory: Hartman–Grobman, stable and unstable manifolds, center manifolds |
| 3 | Hamiltonian systems: phase-space volume conservation, integrability, a first look at KAM (statement and intuition) |
| 4 | Bifurcation theory: normal forms, codimension-one bifurcations, global bifurcations (homoclinic orbits) |
| 5 | Discrete dynamics: Poincaré maps, the horseshoe map, symbolic dynamics |
| 6 | Chaos: Lyapunov exponents, strange attractors, routes to chaos |

## You should be able to

- compute stable, unstable and center subspaces, and approximate a center manifold with a power series;
- explain why Hamiltonian flows can't have attracting fixed points;
- describe the Smale horseshoe and why it implies chaos;
- construct a Poincaré map for a periodically forced oscillator.

## Experiments

- Plot a Poincaré section of the forced, damped Duffing oscillator and watch the strange attractor appear as the forcing changes.
- Iterate the standard map and see KAM tori break up as the parameter grows.
- Compute the Lyapunov exponents of the Lorenz system using repeated QR re-orthogonalization (this uses Stage 5).

## Set 7B — Problems

1. For $H(q, p) = \tfrac12 p^2 + \tfrac14 q^4 - \tfrac12 q^2$, find the equilibria of Hamilton's equations and classify them.
2. Show that every Hamiltonian flow in the plane preserves area, i.e. that the vector field has zero divergence.
3. For $\dot x = xy$, $\dot y = -y + x^2$, find the center manifold of the origin to second order and determine the stability of the origin.

| Problem | Answer |
|---|---|
| 7B1 | $(0, 0)$ is a saddle; $(\pm 1, 0)$ are centers. The potential $V(q) = \tfrac14 q^4 - \tfrac12 q^2$ has $V''(0) = -1$ and $V''(\pm 1) = 2$ |
| 7B2 | $\operatorname{div}(H_p, -H_q) = H_{pq} - H_{qp} = 0$ |
| 7B3 | $y = x^2 + O(x^4)$. On the manifold, $\dot x = x^3 + \dots$, so the origin is unstable |

---

# Module C — Differential Geometry

**Question:** How do we describe curved spaces?

**Starting book:** *Differential Geometry of Curves and Surfaces* — Manfredo do Carmo.
**Next book:** *An Introduction to Manifolds* — Loring Tu. Then *Introduction to Smooth Manifolds* — John M. Lee. For intuition alongside either: *Visual Differential Geometry and Forms* — Tristan Needham.

## Outline

| Block | Topics |
|---|---|
| 1 | Curves: arc length, curvature, torsion, the Frenet–Serret frame |
| 2 | Regular surfaces, tangent planes, the first fundamental form (metric) |
| 3 | The Gauss map, the second fundamental form, principal, Gaussian and mean curvatures |
| 4 | Gauss's *Theorema Egregium*: Gaussian curvature is intrinsic |
| 5 | Geodesics; parallel transport |
| 6 | The Gauss–Bonnet theorem; a preview of manifolds and differential forms |

## You should be able to

- compute curvature and torsion of a space curve;
- compute the first and second fundamental forms and the Gaussian curvature of a parametrized surface;
- explain why a flat map of the Earth must distort distances;
- state Gauss–Bonnet and use it to relate total curvature to topology.

## Experiments

- A surface curvature visualizer: color a parametrized surface (torus, saddle, ellipsoid) by Gaussian and mean curvature.
- Compute geodesics numerically on a torus by solving the geodesic equations, a Stage 3 and 5 skill.
- Check Gauss–Bonnet numerically: integrate $K$ over a triangulated surface.

## Set 7C — Problems

1. Find the curvature and torsion of the helix $\mathbf{r}(t) = (a\cos t,\ a\sin t,\ bt)$, where $a > 0$.
2. What is the Gaussian curvature of a sphere of radius $R$? Check Gauss–Bonnet.
3. A cylinder of radius $R$: find the principal curvatures, the Gaussian curvature and the mean curvature. Why can you roll a sheet of paper into a cylinder but not into a sphere?

| Problem | Answer |
|---|---|
| 7C1 | $\kappa = \dfrac{a}{a^2 + b^2}$, $\tau = \dfrac{b}{a^2 + b^2}$ |
| 7C2 | $K = 1/R^2$; $\int K\,dA = \tfrac{1}{R^2}\cdot 4\pi R^2 = 4\pi = 2\pi\chi$ with $\chi = 2$ |
| 7C3 | Principal curvatures $1/R$ and $0$; $K = 0$, $H = \tfrac{1}{2R}$. The plane and the cylinder both have $K = 0$, so they are locally isometric; the sphere has $K > 0$ |

---

# Module D — Stochastic Processes

**Question:** How does randomness evolve over time?

**Starting book:** *Introduction to Stochastic Processes* — Gregory Lawler.
**Next book:** *Markov Chains* — J. R. Norris, for depth on chains. Then *Stochastic Differential Equations* — Bernt Øksendal, for Itô calculus. If you want measure-theoretic foundations first: *Probability: Theory and Examples* — Rick Durrett.

## Outline

| Block | Topics |
|---|---|
| 1 | Discrete-time Markov chains: transition matrices, classification of states, stationary distributions, convergence |
| 2 | Random walks, gambler's ruin, recurrence and transience |
| 3 | Continuous-time chains and the Poisson process; queues |
| 4 | Martingales and optional stopping |
| 5 | Brownian motion: construction as a limit of random walks, basic properties, the connection to the heat equation |
| 6 | Introduction to stochastic calculus: the Itô integral, Itô's formula, simple SDEs |

## You should be able to

- find the stationary distribution of a Markov chain and explain when the chain converges to it;
- solve gambler's ruin using a recurrence and using a martingale;
- explain why Brownian motion is continuous but nowhere differentiable;
- apply Itô's formula and explain the extra $dt$ term.

## Experiments

- A Markov chain simulator: compare empirical state frequencies with the stationary distribution computed as an eigenvector (Stage 1).
- Simulate random walks in 1, 2 and 3 dimensions and estimate the return probability (recurrence vs. transience).
- Simulate Brownian motion and the Euler–Maruyama method for $dX = -X\,dt + \sigma\, dB$ (Ornstein–Uhlenbeck), and compare the histogram with the stationary distribution.
- Solve the heat equation by Monte Carlo, averaging over Brownian paths, and compare with Module A's finite-difference solver.

## Set 7D — Problems

1. Find the stationary distribution of the two-state chain $P = \begin{pmatrix} 1 - a & a \\ b & 1 - b \end{pmatrix}$, where $0 < a, b < 1$.
2. In a fair gambler's ruin starting at $k$ with absorbing barriers $0$ and $N$, find the probability of reaching $N$ and the expected duration of the game.
3. Use Itô's formula to compute $d(B_t^2)$, and deduce $\mathbb{E}[B_t^2]$.
4. For a Poisson process with rate $\lambda$, what is the probability of no arrivals in $[0, t]$?

| Problem | Answer |
|---|---|
| 7D1 | $\pi = \left(\dfrac{b}{a + b},\ \dfrac{a}{a + b}\right)$ |
| 7D2 | $P(\text{reach } N) = k/N$; expected duration $k(N - k)$ |
| 7D3 | $d(B_t^2) = 2B_t\, dB_t + dt$, so $\mathbb{E}[B_t^2] = t$ |
| 7D4 | $e^{-\lambda t}$ |

---

# Module E — Continuum Mechanics

**Question:** How do solids and fluids behave?

**Starting book:** *A First Course in Continuum Mechanics* — Oscar Gonzalez and Andrew Stuart.
**Next book:** *A Mathematical Introduction to Fluid Mechanics* — Alexandre Chorin and Jerrold Marsden. For physical intuition: *Elementary Fluid Dynamics* — D. J. Acheson.

## Outline

| Block | Topics |
|---|---|
| 1 | Tensor algebra and calculus, with linear algebra (Stage 1) as the foundation |
| 2 | Kinematics: deformation, strain, velocity gradient, rate of strain and vorticity |
| 3 | Balance laws: mass, linear and angular momentum, energy; Cauchy's stress theorem |
| 4 | Constitutive laws: linear elasticity, Newtonian fluids |
| 5 | The Euler and Navier–Stokes equations; incompressibility; the Reynolds number |
| 6 | Classic exact solutions (Couette and Poiseuille flow) and vorticity dynamics |

## You should be able to

- split the velocity gradient into strain rate (symmetric part) and rotation (antisymmetric part);
- derive the continuity equation from conservation of mass using the divergence theorem;
- derive the Navier–Stokes equations from the balance laws and a Newtonian constitutive law;
- solve for plane Poiseuille flow and explain the parabolic profile.

## Experiments

- Visualize the 2D strain-rate and vorticity fields for simple flows.
- Plane Poiseuille flow: solve the steady 1D problem with finite differences and compare with the parabolic profile.
- A 2D incompressible fluid solver using Stam's "Stable Fluids" method (semi-Lagrangian advection plus a pressure projection). The projection step is a Poisson solve from Module A.

## Set 7E — Problems

1. For the velocity field $\mathbf{v} = (x, -y, 0)$, check incompressibility, compute the vorticity, and find the rate-of-strain tensor.
2. Show that a rigid rotation $\mathbf{v} = \boldsymbol{\omega} \times \mathbf{x}$ has zero rate of strain, and compute its vorticity.
3. Derive the velocity profile for steady flow between plates at $y = 0$ and $y = h$ driven by a constant pressure gradient $-G$ (with $G > 0$), with viscosity $\mu$ and no slip.

| Problem | Answer |
|---|---|
| 7E1 | $\nabla \cdot \mathbf{v} = 0$ (incompressible); vorticity $\mathbf{0}$; $D = \operatorname{diag}(1, -1, 0)$ |
| 7E2 | $\nabla \mathbf{v}$ is antisymmetric, so $D = 0$; vorticity $= 2\boldsymbol{\omega}$ |
| 7E3 | $\mu u'' = -G$, so $u(y) = \dfrac{G}{2\mu}\, y(h - y)$ |

---

# Module F — Mathematical Physics

**Question:** How can physical laws be expressed mathematically?

**Starting book:** *Mathematical Methods in the Physical Sciences* — Mary Boas.
**Next book:** *Mathematical Methods of Classical Mechanics* — V. I. Arnold. For a more advanced methods reference: *Mathematical Methods for Physics and Engineering* — Riley, Hobson and Bence.

## Outline

| Block | Topics |
|---|---|
| 1 | Calculus of variations: the Euler–Lagrange equations, constraints, classic problems |
| 2 | Lagrangian and Hamiltonian mechanics; Noether's theorem (symmetries and conservation laws) |
| 3 | Separation of variables in curvilinear coordinates; Sturm–Liouville theory |
| 4 | Special functions: Legendre polynomials, Bessel functions, spherical harmonics |
| 5 | Green's functions and integral transforms (Fourier, Laplace) for boundary value problems |
| 6 | Complex analysis in physics: contour integrals, dispersion relations (introduction) |

## You should be able to

- derive equations of motion from a Lagrangian, and conserved quantities from symmetries;
- solve Laplace's equation in polar and spherical coordinates;
- explain why Sturm–Liouville eigenfunctions are orthogonal, connecting to the spectral theorem from Stage 1;
- construct the Green's function for a simple boundary value problem.

## Experiments

- Plot spherical harmonics on a sphere, colored by value.
- Solve the brachistochrone numerically by optimization (Stage 6) and compare with the cycloid.
- Simulate a double pendulum from its Lagrangian; compare RK4 with a symplectic integrator (Stage 5) over long times.

## Set 7F — Problems

1. Derive the equation of motion from $L = \tfrac12 m \dot q^2 - \tfrac12 k q^2$.
2. Solve Laplace's equation on the unit disk with boundary values $u(1, \theta) = \cos 2\theta$. Express the solution in Cartesian coordinates.
3. Compute the Legendre polynomial $P_2$ using Rodrigues' formula $P_n(x) = \dfrac{1}{2^n n!} \dfrac{d^n}{dx^n}(x^2 - 1)^n$, and check that it is orthogonal to $P_0 = 1$ on $[-1, 1]$.

| Problem | Answer |
|---|---|
| 7F1 | $m\ddot q = -kq$ |
| 7F2 | $u = r^2\cos 2\theta = x^2 - y^2$ |
| 7F3 | $P_2(x) = \tfrac12(3x^2 - 1)$; $\int_{-1}^{1} \tfrac12(3x^2 - 1)\,dx = \tfrac12(2 - 2) = 0$ |

---

# Proof Traps to Add

- A PDE's type decides which conditions make the problem well posed. Initial data that's right for the heat equation is wrong for Laplace's equation.
- Separation of variables produces a series; check that it converges, and in what sense.
- A finite-difference scheme can be consistent without converging; stability is also needed (the Lax equivalence theorem).
- Linearization at a non-hyperbolic equilibrium tells you nothing; you need center manifolds.
- Gaussian curvature is intrinsic, but mean curvature is not.
- Itô calculus does not follow the ordinary chain rule.
- A Markov chain needs irreducibility and aperiodicity (in the finite case) to converge to its stationary distribution.
- In continuum mechanics, check whether a quantity is a vector, a tensor or a pseudo-vector (vorticity) before transforming it.

---

# Capstone Projects

Choose one, ideally at the end of your pathway. Plan for 1–3 months. Write it up like a short paper: the mathematics, the method, numerical verification, and the limitations.

1. **Fluid simulator** (continuum route). A 2D, then 3D, incompressible solver: semi-Lagrangian advection, pressure projection with a conjugate-gradient Poisson solver, and vorticity confinement. Start on the CPU in Odin. If you want GPU speed, port it to compute shaders. This is the one place course.md suggests Vulkan. Verify it against known flows (Poiseuille flow, the Taylor–Green vortex). Reference: *Fluid Simulation for Computer Graphics* — Robert Bridson.
2. **PDE solver library** (PDE route). A small library for heat, wave and Poisson problems in 1D and 2D with explicit, implicit and Crank–Nicolson schemes. Include convergence tests that measure the order of accuracy, and stability tests that confirm the CFL limits.
3. **Stochastic simulation study** (stochastic route). Choose a model, such as an epidemic, a queue, Ornstein–Uhlenbeck or geometric Brownian motion. Simulate it, derive its analytical properties (stationary distribution, mean hitting times), and compare. Include a convergence study of Euler–Maruyama.
4. **Geometry and mechanics explorer** (geometric route). Show geodesics on surfaces, parallel transport and holonomy, and the dynamics of a particle constrained to a surface, all derived from a Lagrangian.
5. **Chaos laboratory** (dynamics route). Poincaré sections, Lyapunov spectra and bifurcation diagrams for the Duffing, Lorenz and standard-map systems, with an essay on the routes to chaos you observe.

---

# Where to Go Next

Stage 7 is the edge of undergraduate study. From here, the natural directions are graduate-level:

- **Functional analysis:** Banach and Hilbert spaces, the foundation of modern PDE theory and quantum mechanics.
- **Measure theory and the Lebesgue integral:** needed for rigorous probability and modern analysis.
- **Numerical PDEs:** finite element methods, spectral methods, multigrid.
- **Modern PDE theory:** weak solutions, Sobolev spaces, nonlinear PDEs (Evans).
- **Riemannian geometry and general relativity.**
- **Stochastic analysis and its applications:** SDEs, filtering, stochastic PDEs.
- **Turbulence and computational fluid dynamics.**
- **Inverse problems, optimal control and data assimilation.**

At this point you are choosing a research direction more than a next textbook. Let the projects you enjoyed most decide.
