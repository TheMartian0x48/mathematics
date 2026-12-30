# Stage 0 — Proofs, Algebra and Complex Numbers

## Purpose

This is a check, not a course. Stage 1 rebuilds calculus and linear algebra rigorously. That only works if three foundations are already solid:

- **Proofs and logic:** reading and writing quantified statements and proofs.
- **Algebra and inequalities:** manipulating expressions and bounds without losing information.
- **Complex numbers:** polar form and Euler's formula, needed for eigenvalues in Stage 1 and oscillations in Stage 3.

The goal is to find out, quickly and honestly, which of these are solid and which need repair.

Expected duration: **1–2 weeks**. If all three areas pass in the first week, move on to Stage 1.

## How It Works

1. **Attempt** each problem set in one or two sittings, without notes, books or software.
2. **Grade** each problem:
   - **Pass:** solved, and you can justify every step.
   - **Shaky:** solved with a hint, an error you later caught, or a step you can't justify.
   - **Fail:** couldn't start, or the answer was wrong.
3. **Repair** an area if it has any Fail or two or more Shaky problems. Use the remediation sources listed for that area, and read only the sections behind the problems you missed.
4. **Retest** with fresh problems of the same type from the remediation source. Don't redo the same problems: by then you remember the answers.

Short answers to the computational problems are at the end of this file. Proofs have no answer key: if you can't tell whether a proof is complete, grade it Shaky.

## Schedule

| Week | Work |
|---|---|
| 1 | Set A (Proofs and logic), Set B (Algebra and inequalities) |
| 2 | Set C (Complex numbers); repair and retest any weak areas |

---

# Set A — Proofs and Logic

1. Write the negation of the statement below without using "not" in front of a quantifier. Then explain in words what it means for a sequence to fail to converge to $L$.
   $$\forall \varepsilon > 0\ \exists N\ \forall n \ge N:\ |a_n - L| < \varepsilon$$
2. Prove that $n^3 - n$ is divisible by 6 for every integer $n$.
3. Prove that $A \setminus (B \cup C) = (A \setminus B) \cap (A \setminus C)$ by showing inclusion in both directions.
4. Let $f: A \to B$ and $g: B \to C$. Prove that if $g \circ f$ is injective, then $f$ is injective. Give an example where $g \circ f$ is injective but $g$ is not.
5. Prove by induction that for all $n \ge 1$:
   $$\sum_{k=1}^{n} \frac{1}{k^2} \le 2 - \frac{1}{n}.$$
6. Find the error in this argument: "All horses are the same color. Base case: one horse is trivially the same color as itself. Step: given $n+1$ horses, the first $n$ share a color and the last $n$ share a color. The groups overlap, so all $n+1$ share a color."
7. On $\mathbb{R}$, define $x \sim y$ if $x - y \in \mathbb{Z}$. Prove that $\sim$ is an equivalence relation and describe its equivalence classes.

**Remediation:** Velleman, *How to Prove It*: chapters 1–2 (logic and quantifiers), 3 (proof techniques), 4–5 (relations and functions) and 6 (induction).

# Set B — Algebra and Inequalities

1. Solve $|x - 1| + |x + 2| \le 5$.
2. Solve $\dfrac{x + 1}{x - 2} \ge 2$.
3. Prove the reverse triangle inequality: $\big||a| - |b|\big| \le |a - b|$.
4. For $a, b, c > 0$, prove $(a + b)(b + c)(c + a) \ge 8abc$. When does equality hold?
5. Prove the Cauchy–Schwarz inequality
   $$\Big(\sum_{i=1}^{n} a_i b_i\Big)^2 \le \Big(\sum_{i=1}^{n} a_i^2\Big)\Big(\sum_{i=1}^{n} b_i^2\Big)$$
   and determine when equality holds. Then use it to find the minimum of $x^2 + y^2 + z^2$ subject to $x + y + z = 1$.
6. Show that $x^2 + xy + y^2 \ge 0$ for all real $x, y$, and find exactly when equality holds.

**Remediation:** Gelfand and Shen, *Algebra*, for algebraic manipulation and inequalities. Velleman, *How to Prove It*, chapter 3, for writing inequality proofs.

# Set C — Complex Numbers

1. Write $(1 + i)^{10}$ in the form $a + bi$.
2. Find all complex solutions of $z^3 = -8$, and plot them.
3. Use Euler's formula $e^{i\theta} = \cos\theta + i\sin\theta$ to derive the formulas for $\cos(a + b)$ and $\sin(a + b)$.
4. Prove $|zw| = |z||w|$, and describe multiplication by a complex number geometrically.
5. Find the eigenvalues of the rotation matrix
   $$R_\theta = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}.$$
   Explain why $R_\theta$ has no real eigenvectors unless $\theta$ is a multiple of $\pi$.
6. Use a geometric sum of complex exponentials to find a closed form for $\cos x + \cos 2x + \cdots + \cos nx$, valid when $\sin(x/2) \neq 0$.

**Remediation:** Needham, *Visual Complex Analysis*, chapter 1. Or the chapter on complex numbers in Piskunov, *Differential and Integral Calculus*, Volume 1.

---

# Outputs of Stage 0

By the end you should have two pages of notes:

1. **A gaps list.** For each area: Pass or Repaired, and the specific topics that needed repair. Revisit this list when those topics come back in later stages.
2. **A proof traps sheet.** Reminders drawn from your own mistakes, for example:
   - Do not divide by an expression that might be zero.
   - Check the sign before multiplying both sides of an inequality.
   - Do not assume the converse of an implication.
   - Negate nested quantifiers one at a time.
   - A few examples do not prove a universal statement; one counterexample disproves it.
   - Check domains before simplifying an expression.
   - State a theorem's hypotheses and verify them before applying it.
   - Check the equality case when proving an inequality.

Keep the sheet; Stage 1 adds to it.

# Ready for Stage 1 When

- All three areas are graded Pass or have been repaired and retested.
- You can write a short proof, such as Set A #4, cleanly on a first attempt.
- You can do Set C #5 without hesitating: complex numbers in polar form feel routine.

---

# Answers to Computational Problems

| Problem | Answer |
|---|---|
| B1 | $[-3, 2]$ |
| B2 | $(2, 5]$ |
| B4 | Equality iff $a = b = c$ |
| B5 | Minimum $\tfrac13$, at $x = y = z = \tfrac13$ |
| B6 | Equality iff $x = y = 0$ |
| C1 | $32i$ |
| C2 | $-2,\ 1 + i\sqrt3,\ 1 - i\sqrt3$ |
| C5 | $e^{\pm i\theta}$ |
| C6 | $\dfrac{\sin(nx/2)\cos((n+1)x/2)}{\sin(x/2)}$ |
