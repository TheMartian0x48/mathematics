# Stage 4 — Real Analysis

## Purpose

Stage 1 (Piskunov) taught you to use calculus and proved its standard theorems from properties it took for granted. This stage proves those properties too, and then extends analysis to the tools later stages need:

- **The foundations of single-variable calculus:** the completeness of $\mathbb{R}$; why it gives the intermediate and extreme value theorems; the mean value theorem and Taylor's theorem proved from first principles; and the Riemann integral constructed, with the fundamental theorem proved.

- **Topology and metric spaces:** "open", "closed", "compact" and "complete" defined once, so they work for $\mathbb{R}$, $\mathbb{R}^n$ and spaces of functions alike.
- **The contraction mapping theorem:** one short proof that gives Picard's existence and uniqueness theorem from Stage 3, convergence of fixed-point iterations in Stage 5, and the inverse function theorem.
- **Sequences and series of functions:** when you may swap a limit with a sum, an integral or a derivative. Fourier series (Stage 6) and every approximation scheme depend on this.
- **Analysis in $\mathbb{R}^n$:** proofs of the inverse and implicit function theorems, which Stage 2 only stated.

Expected duration: **3–4 months**. The 16-week schedule below is the slow end.

## Before You Start

You should have finished Stage 3 (see "Ready for Stage 4" in **stage_3.md**). In particular, you should be comfortable with:

- fluent single-variable calculus, including $\varepsilon$–$\delta$ limits, the mean value theorem, Taylor's formula and power series (Stage 1, Piskunov);
- writing proofs (Stage 0, Set A);
- the derivative as a linear map and the statements of the inverse and implicit function theorems (Stage 2);
- Picard iteration and the existence and uniqueness theorem (Stage 3).

## How to Split the Week

| Activity | Weekly Time |
|---|---:|
| Reading and reconstructing proofs | 2.5 hours |
| Exercises and proof writing | 3.5 hours |
| Programming experiment | 1 hour |
| Reviewing notes and mistakes | 30 minutes |

This stage is the most proof-heavy in the plan, so programming gets the least time.

## Books

- *Understanding Analysis* (2nd ed.) — Stephen Abbott. Main text. Work properly through chapters 1–7 and parts of 8.
- *Vector Calculus, Linear Algebra, and Differential Forms* — Hubbard and Hubbard. For analysis in $\mathbb{R}^n$ and the proofs of the inverse and implicit function theorems.
- *Principles of Mathematical Analysis* — Walter Rudin. Optional. A terser, harder alternative; its chapters on metric spaces and on functions of several variables are good second readings.

---

# Schedule

| Weeks | Block | Main source |
|---|---|---|
| 1–2 | The real numbers, completeness and sequences | Abbott Ch. 1–2 |
| 3 | Series in depth | Abbott Ch. 2 |
| 4–5 | Topology of $\mathbb{R}$ | Abbott Ch. 3 |
| 6–8 | Continuity and the derivative, proved | Abbott Ch. 4–5 |
| 9–10 | Sequences and series of functions | Abbott Ch. 6 (and §5.4) |
| 11–12 | The Riemann integral, constructed | Abbott Ch. 7 |
| 13–14 | Metric spaces and the contraction mapping theorem | Abbott Ch. 8 (metric spaces), Rudin Ch. 2 (metric spaces) and Ch. 9 (contraction principle) |
| 15–16 | Analysis in $\mathbb{R}^n$: inverse and implicit function theorems | Hubbard & Hubbard |

---

# Weeks 1–2 — The Real Numbers, Completeness and Sequences

- Why $\mathbb{Q}$ is not enough: $\sqrt2$ is irrational, and $\{q \in \mathbb{Q} : q^2 < 2\}$ has no rational least upper bound.
- The axiom of completeness: every nonempty set bounded above has a least upper bound. Supremum and infimum.
- Consequences: the Archimedean property; $\mathbb{Q}$ is dense in $\mathbb{R}$; the nested interval property.
- Countable and uncountable sets; Cantor's diagonal argument.
- Sequences: the $\varepsilon$–$N$ definition, and the algebraic and order limit theorems proved.
- The monotone convergence theorem, subsequences, the Bolzano–Weierstrass theorem and the Cauchy criterion, all proved from completeness.

**You should be able to:**
- prove that a set has a given supremum directly from the definition;
- prove the monotone convergence theorem and the Bolzano–Weierstrass theorem;
- prove that every Cauchy sequence converges, and explain where completeness is used.

**Experiment:** iterate $x_{n+1} = \tfrac12\left(x_n + \tfrac{2}{x_n}\right)$ in exact rational arithmetic. Every term is rational, yet the sequence is Cauchy with limit $\sqrt2 \notin \mathbb{Q}$. This is what "$\mathbb{Q}$ is not complete" looks like.

# Week 3 — Series in Depth

- The convergence tests proved: comparison, ratio, root and alternating series.
- Absolute vs. conditional convergence.
- **Rearrangements:**
  - an absolutely convergent series can be rearranged without changing its sum;
  - the Riemann rearrangement theorem: a conditionally convergent series can be rearranged to converge to any real number, or to diverge.
- **Double series:** when $\sum_i \sum_j a_{ij} = \sum_j \sum_i a_{ij}$, and an example where the two orders disagree.
- The Cauchy product of two series.

**You should be able to:**
- prove the ratio test and the alternating series test;
- prove the Riemann rearrangement theorem;
- give a double array whose two iterated sums are different.

**Experiment:** rearrange the alternating harmonic series greedily: add positive terms until the partial sum passes a target, then negative terms until it drops below, and repeat. Plot the partial sums for several targets, and plot how fast they converge.

# Weeks 4–5 — Topology of $\mathbb{R}$

- Open and closed sets, limit points, closure and interior.
- Compact sets: the sequential definition, the Heine–Borel theorem and the open-cover definition, and why they are equivalent in $\mathbb{R}$.
- Perfect sets and the Cantor set.
- Connected sets.

**You should be able to:**
- prove the Heine–Borel theorem;
- explain why the Cantor set is uncountable and has total length zero.

**Experiment:** draw the first several stages of constructing the Cantor set, and compute the total length remaining at each stage.

# Weeks 6–8 — Continuity and the Derivative, Proved

These are the theorems Stage 1 used and stated. Here they are proved from completeness.

- Functional limits: the $\varepsilon$–$\delta$ definition and the sequential characterization.
- Continuity, and the algebra of continuous functions.
- Continuous functions map compact sets to compact sets, which gives the **extreme value theorem**.
- Continuous functions map connected sets to connected sets, which gives the **intermediate value theorem**. Also prove it directly from the least upper bound property.
- Uniform continuity; a continuous function on a compact set is uniformly continuous.
- Sets of discontinuity; monotone functions have only countably many discontinuities.
- The derivative: differentiability implies continuity; the chain rule proved.
- The interior extremum theorem, **Rolle's theorem** and the **mean value theorem**, proved.
- Darboux's theorem: derivatives have the intermediate value property even when they aren't continuous.
- **Taylor's theorem** with the Lagrange remainder, proved.

**You should be able to:**
- prove the intermediate value theorem from the least upper bound property, and the extreme value theorem from compactness;
- prove that a continuous function on $[a, b]$ is uniformly continuous;
- prove the mean value theorem from first principles and Taylor's theorem from it;
- give a differentiable function whose derivative is not continuous, e.g. $x^2 \sin(1/x)$.

**Experiment:** plot $g(x) = x^2 \sin(1/x)$ and its derivative near $0$. The derivative exists everywhere but oscillates without a limit at $0$, while still taking every intermediate value, as Darboux's theorem says.

# Weeks 9–10 — Sequences and Series of Functions

- Pointwise vs. uniform convergence, and the sup norm $\|f\|_\infty$.
- The uniform limit of continuous functions is continuous.
- Swapping limits:
  - integrals: allowed under uniform convergence on $[a, b]$;
  - derivatives: allowed if the derivatives converge uniformly and the functions converge at one point.
- The Cauchy criterion for uniform convergence and the **Weierstrass M-test**.
- Power series: uniform convergence on compact subsets of the interval of convergence, and term-by-term differentiation.
- A continuous, nowhere-differentiable function (Abbott §5.4).
- The Weierstrass approximation theorem (statement, and an idea of the proof).

**You should be able to:**
- give examples where pointwise convergence fails to preserve continuity, integrals and derivatives;
- prove the M-test;
- explain why a power series can be differentiated term by term inside its radius of convergence.

**Experiments:**
- Plot partial sums of the Weierstrass function $\sum a^n \cos(b^n \pi x)$, e.g. $a = \tfrac12$, $b = 13$. Zoom in repeatedly and watch the graph refuse to become a line.
- Plot $f_n(x) = nx(1 - x^2)^n$ for increasing $n$. The functions converge to $0$ at every point, but their integrals do not converge to $0$.

# Weeks 11–12 — The Riemann Integral, Constructed

- Partitions, upper and lower sums, refinements; the definition of the Riemann integral.
- The integrability criterion: $U(f, P) - L(f, P) < \varepsilon$ for some partition $P$.
- Continuous functions on $[a, b]$ are integrable. The proof uses uniform continuity.
- Properties of the integral, proved.
- **The fundamental theorem of calculus**, both parts, proved.
- Integrability of functions with finitely or countably many discontinuities.
- Sets of measure zero.
- **Lebesgue's criterion** (statement): a bounded function on $[a, b]$ is Riemann integrable if and only if its set of discontinuities has measure zero.
- Thomae's function and the Dirichlet function as test cases.
- Why the Riemann integral is not enough: pointwise limits of integrable functions need not be integrable, and the space of Riemann-integrable functions is not complete. This motivates the Lebesgue integral, a topic for later study.

**You should be able to:**
- prove that continuous functions are integrable, and prove both parts of the fundamental theorem;
- prove that Thomae's function is integrable on $[0, 1]$ with integral $0$;
- prove that the Dirichlet function is not integrable;
- explain in a paragraph what problem the Lebesgue integral solves.

# Weeks 13–14 — Metric Spaces and the Contraction Mapping Theorem

- Metric spaces: $\mathbb{R}^n$ with several metrics, and $C[a, b]$ with the sup metric.
- Open and closed sets, convergence and continuity in a metric space.
- Completeness:
  - $\mathbb{R}^n$ and $C[a, b]$ with the sup metric are complete;
  - $\mathbb{Q}$ is not, and neither is $C[a, b]$ with the $L^1$ metric.
- Compactness in metric spaces: sequential compactness, and closed and bounded vs. compact.
- **The contraction mapping theorem:** a contraction on a complete metric space has exactly one fixed point, and iteration converges to it. A priori error bound:
  $$d(x_n, x^*) \le \frac{L^n}{1 - L}\, d(x_1, x_0).$$
- **Application:** proof of the Picard–Lindelöf theorem. Write the initial value problem as a fixed-point problem $y = Ty$, where $(Ty)(t) = y_0 + \int_{t_0}^{t} f(s, y(s))\,ds$, and show $T$ is a contraction on a suitable space of continuous functions.
- Optional: the Baire category theorem (Abbott Ch. 8).

**You should be able to:**
- prove the contraction mapping theorem, including the error bound;
- prove existence and uniqueness for $y' = f(t, y)$ with $f$ Lipschitz in $y$, and explain where the Lipschitz condition is used;
- give a metric space in which a closed, bounded set is not compact.

**Experiments:**
- Iterate $x_{n+1} = \cos x_n$ and plot $|x_n - x^*|$ on a log scale. Compare the observed rate with the global bound $L = \sin 1$ and with the local rate $|\sin x^*|$.
- Do the same for Newton's map $N(x) = x - f(x)/f'(x)$ near a simple root. Observe that $N'(x^*) = 0$, so convergence is faster than any linear rate. This is a preview of Stage 5.
- Run Picard iteration for $y' = y$, $y(0) = 1$, symbolically or numerically. Check that the $n$th iterate is the Taylor polynomial $\sum_{k=0}^{n} t^k / k!$ of $e^t$.

# Weeks 15–16 — Analysis in $\mathbb{R}^n$

- Norms on $\mathbb{R}^n$ and on linear maps; all norms on $\mathbb{R}^n$ are equivalent.
- Differentiability, revisited rigorously: continuous partial derivatives imply differentiability.
- The mean value inequality in several variables: $|f(\mathbf{x}) - f(\mathbf{y})| \le \sup \|Df\| \, |\mathbf{x} - \mathbf{y}|$.
- **The inverse function theorem:** a proof, using either the contraction mapping theorem or Newton's method (Hubbard & Hubbard's approach).
- **The implicit function theorem**, proved from the inverse function theorem.
- Local vs. global invertibility.

**You should be able to:**
- prove the inverse function theorem;
- derive the implicit function theorem from it;
- give a map whose Jacobian is invertible everywhere but which is not injective.

**Experiment:** use Newton's method in $\mathbb{R}^2$ to invert a nonlinear map near a point, and watch the basin of convergence shrink as the Jacobian approaches singularity.

---

# Proof Traps to Add

Add these to your sheet from earlier stages:

- Rearranging a series is safe only when it converges absolutely.
- Swapping the order of a double sum or double integral needs absolute convergence (or nonnegativity).
- Closed and bounded implies compact in $\mathbb{R}^n$, but not in a general metric space.
- Completeness depends on the metric, not just on the set.
- A pointwise limit of continuous functions need not be continuous; a uniform limit is.
- Uniform convergence of $f_n$ does not let you differentiate term by term; you need uniform convergence of $f_n'$.
- Lebesgue's criterion applies only to bounded functions on a closed interval. "Discontinuous on a measure-zero set" is not the same as "discontinuous at finitely many points".
- An invertible Jacobian gives only local invertibility.
- For a contraction, you need $L < 1$ uniformly. Having $|g(x) - g(y)| < |x - y|$ for all $x \neq y$ is not enough on a non-compact space.

# Ready for Stage 5 When

- You can prove the intermediate value, extreme value and mean value theorems, and the fundamental theorem of calculus, from the completeness of $\mathbb{R}$.
- You can prove the contraction mapping theorem and use it to prove Picard–Lindelöf.
- You can explain exactly when limits can be swapped with sums, integrals and derivatives, and give counterexamples otherwise.
- You can work with open, closed, compact and complete sets in a metric space.
- You can prove the inverse function theorem and derive the implicit function theorem from it.
- You can solve most of Set H below without notes.

---

# Set H — Exit Check

1. Find the interior and the closure of $\mathbb{Q}$ in $\mathbb{R}$. Is $\mathbb{Q}$ open, closed, both or neither?
2. Show that $f(x) = x^2$ is uniformly continuous on $[0, 1]$ but not on $\mathbb{R}$.
3. Assume $1 - \tfrac12 + \tfrac13 - \tfrac14 + \cdots = \ln 2$. Show that the rearrangement
   $$1 - \tfrac12 - \tfrac14 + \tfrac13 - \tfrac16 - \tfrac18 + \tfrac15 - \tfrac1{10} - \tfrac1{12} + \cdots$$
   (one positive term followed by two negative terms) converges to a different sum, and find it.
4. Let $f_n(x) = x^n$ on $[0, 1]$. Find the pointwise limit. Show that the convergence is not uniform on $[0, 1]$, but is uniform on $[0, a]$ for every $a < 1$.
5. Let $f_n(x) = nx(1 - x^2)^n$ on $[0, 1]$. Show that $f_n \to 0$ pointwise, and compute $\lim_{n \to \infty} \int_0^1 f_n$. What does this show?
6. Show that $\sum_{n \ge 1} \dfrac{\sin(nx)}{n^2}$ converges uniformly on $\mathbb{R}$ to a continuous function. Does the term-by-term derivative series converge at $x = 0$?
7. Show that $\sum_{n \ge 0} x^n / n!$ converges uniformly on $[-R, R]$ for every $R > 0$, but not uniformly on $\mathbb{R}$.
8. Show that $g(x) = \cos x$ maps $[0, 1]$ into itself and is a contraction there. Starting from $x_0 = 1$, use the a priori error bound to find how many iterations guarantee $|x_n - x^*| < 10^{-6}$.
9. For $y' = y$, $y(0) = 1$, define $(Ty)(t) = 1 + \int_0^t y(s)\,ds$ on $C[-h, h]$ with the sup metric.
   - (a) Compute the Picard iterates $y_n = T^n(1)$.
   - (b) Show that $T$ is a contraction when $h < 1$, and find its contraction constant.
10. Show that $d(x, y) = \dfrac{|x - y|}{1 + |x - y|}$ is a metric on $\mathbb{R}$. Is $(\mathbb{R}, d)$ complete? Is it bounded? Is it compact?
11. Use Lebesgue's criterion to decide whether each function is Riemann integrable on $[0, 1]$:
    - (a) Thomae's function: $f(p/q) = 1/q$ in lowest terms, and $f(x) = 0$ for irrational $x$;
    - (b) the Dirichlet function: $1$ on rationals, $0$ on irrationals.
12. Let $F(x, y) = (e^x \cos y,\ e^x \sin y)$. Compute $\det DF$. Show that $F$ is locally invertible everywhere but not injective on $\mathbb{R}^2$.
13. Near $(1, 1, 1)$, the equation $x^2 + y^2 + z^2 = 3$ defines $z$ as a function $g(x, y)$. Compute $\partial g / \partial x$ at $(1, 1)$. At which points of the sphere does the implicit function theorem fail to give $z$ as a function of $(x, y)$?
14. Prove that a continuous function on a compact metric space is uniformly continuous.
15. Prove the intermediate value theorem directly from the least upper bound property: if $f$ is continuous on $[a, b]$ and $f(a) < 0 < f(b)$, consider $c = \sup\{x \in [a, b] : f(x) < 0\}$.
16. Prove that $\sup\{1 - \tfrac1n : n \in \mathbb{N}\} = 1$ from the definition of supremum, using the Archimedean property.
17. Prove the mean value theorem from Rolle's theorem, and prove Rolle's theorem from the extreme value theorem.

## Answers

| Problem | Answer |
|---|---|
| H1 | Interior $\varnothing$, closure $\mathbb{R}$; neither open nor closed |
| H3 | $\tfrac12 \ln 2$. Group as $\left(\tfrac1{2k-1} - \tfrac1{4k-2}\right) - \tfrac1{4k} = \tfrac12\left(\tfrac1{2k-1} - \tfrac1{2k}\right)$ |
| H4 | The limit is $0$ for $0 \le x < 1$ and $1$ at $x = 1$. The limit is discontinuous, so the convergence can't be uniform. On $[0, a]$: $\sup |f_n| = a^n \to 0$ |
| H5 | $\int_0^1 f_n = \dfrac{n}{2(n+1)} \to \tfrac12 \neq 0$: pointwise convergence doesn't allow swapping the limit and the integral |
| H6 | Use the M-test with $M_n = 1/n^2$. The derivative series $\sum \cos(nx)/n$ at $x = 0$ is the harmonic series, which diverges |
| H7 | On $[-R, R]$, use the M-test with $M_n = R^n/n!$. On $\mathbb{R}$, $\sup |e^x - S_N(x)| = \infty$ for every $N$ |
| H8 | $\cos[0,1] = [\cos 1, 1] \subset [0, 1]$, and $L = \sin 1 \approx 0.8415$. The bound $\frac{L^n}{1-L}\,(1 - \cos 1) < 10^{-6}$ gives $n \ge 87$. The fixed point is $x^* \approx 0.739085$ |
| H9 | (a) $y_n(t) = \sum_{k=0}^{n} t^k/k!$. (b) $\|Ty - Tz\|_\infty \le h\,\|y - z\|_\infty$, so the contraction constant is $h$ |
| H10 | A metric, because $t \mapsto t/(1+t)$ is increasing and subadditive. Complete, because $d$-Cauchy and $|\cdot|$-Cauchy sequences are the same. Bounded ($d < 1$) but not compact: $x_n = n$ has no convergent subsequence |
| H11 | (a) Integrable, with integral $0$: it is discontinuous exactly at the rationals, a set of measure zero. (b) Not integrable: it is discontinuous everywhere |
| H12 | $\det DF = e^{2x} > 0$, so $F$ is locally invertible everywhere. But $F(x, y + 2\pi) = F(x, y)$, so $F$ is not injective |
| H13 | $\partial g/\partial x = -x/z = -1$ at $(1, 1)$. It fails where $\partial F/\partial z = 2z = 0$, i.e. on the equator $z = 0$ |
