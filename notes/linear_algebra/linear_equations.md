# Linear Equations

## Linear Equations and Functions

Single Linear Equation
$$
a_1 x_1 + a_2 x_2 + \cdots + a_n x_n = b
$$

$i$-th Equation
$$
a_{i1} x_1 + a_{i2} x_2 + \cdots + a_{in} x_n = b_i
$$

System of $m$ Linear Equations in $n$ Unknowns
$$
\begin{aligned} a_{11} x_1 + a_{12} x_2 + \cdots + a_{1n} x_n &= b_1 \\ a_{21} x_1 + a_{22} x_2 + \cdots + a_{2n} x_n &= b_2 \\ &\;\;\vdots \\ a_{m1} x_1 + a_{m2} x_2 + \cdots + a_{mn} x_n &= b_m \end{aligned}
$$

The number $b_1 \ldots b_m$ are called the constant terms.

This unknown can be presented in $m \times n$ matrix like this

$$ 
\begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{bmatrix}
$$

Augumented matrix of system is just constant terms appended as column in matrix associated with the system

$$[A \mid \mathbf{b}] = \left[\begin{array}{cccc|c}
a_{11} & a_{12} & \cdots & a_{1n} & b_1 \\
a_{21} & a_{22} & \cdots & a_{2n} & b_2 \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
a_{m1} & a_{m2} & \cdots & a_{mn} & b_m
\end{array}\right]$$

Previous system of linear equation can also be written as 

$$
\underbrace{\begin{bmatrix} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn} \end{bmatrix}}_{A \in \mathbb{R}^{m \times n}} \underbrace{\begin{bmatrix} x_1 \\ x_2 \\ \vdots \\ x_n \end{bmatrix}}_{\mathbf{x} \in \mathbb{R}^{n \times 1}} = \underbrace{\begin{bmatrix} b_1 \\ b_2 \\ \vdots \\ b_m \end{bmatrix}}_{\mathbf{b} \in \mathbb{R}^{m \times 1}}
$$

---

In expression $a_1 x_1 + a_2 x_2 + \cdots + a_n x_n$, Substituting arbitrary numbers 
$x_1 = c_1,\quad x_2 = c_2,\quad \dots,\quad x_n = c_n$ 
produces, for each choice, a corresponding number 
$a_1 c_1 + a_2 c_2 + \cdots + a_n c_n$. From this perspective, we have a function.

**Definition**  
The input is the tuple $(c_1, c_2, \dots, c_n)$—called a row of length $n$ (the same as a $1 \times n$ matrix)—and the output is the number. Writing $M$ for the set of all rows of length $n$ and $N$ for the set of all numbers, this defines a function$$F : M \to N, \qquad F(c_1, c_2, \dots, c_n) = a_1 c_1 + a_2 c_2 + \cdots + a_n c_n.$$

Short notation:  
$\boldsymbol{c} = (c_1, c_2, \dots, c_n)$ is a single object in $M$ (a $1 \times n$ matrix), so writing $F(\boldsymbol{c})$ is shorthand for $F(c_1, c_2, \dots, c_n)$.

**Definition**  
Let $\boldsymbol{c}$ and $\boldsymbol{d}$ be rows of a fixed length $n$, that is,$$\boldsymbol{c} = (c_1, c_2, \dots, c_n), \qquad \boldsymbol{d} = (d_1, d_2, \dots, d_n).$$Their sum is the row$$\boldsymbol{c} + \boldsymbol{d} = (c_1 + d_1,\; c_2 + d_2,\; \dots,\; c_n + d_n).$$The product of the row $\boldsymbol{c}$ and the number $p$ is the row$$p\boldsymbol{c} = (p c_1,\; p c_2,\; \dots,\; p c_n).$$

**Theorem**  
A function $F$ on the set $M$ of rows of length $n$ is linear if and only if it possesses the following properties:

$$F(\boldsymbol{c} + \boldsymbol{d}) = F(\boldsymbol{c}) + F(\boldsymbol{d}), $$

$$F(p\boldsymbol{c}) = pF(\boldsymbol{c}) $$

for all rows $\boldsymbol{c}, \boldsymbol{d} \in M$ and all numbers $p$.


**Definition**  
Let $F$ and $G$ be two linear functions on the set $M$ of rows of length $n$.
- Their sum is the function $F + G$ on $M$, defined by
$$(F + G)(\boldsymbol{c}) = F(\boldsymbol{c}) + G(\boldsymbol{c})$$
for every row $\boldsymbol{c} \in M$.
- The product of the linear function $F$ and a number $p$ is the function $pF$ on $M$, defined by
$$(pF)(\boldsymbol{c}) = p F(\boldsymbol{c})$$
for every row $\boldsymbol{c} \in M$.


A system of linear equations can be written in the form

$$\begin{cases} > F_1(\boldsymbol{x}) = b_1 \\ > \;\;\vdots \\ > F_m(\boldsymbol{x}) = b_m > \end{cases}$$

where $F_1(\boldsymbol{x}), \dots, F_m(\boldsymbol{x})$ are linear functions defined by
$$F_i(\boldsymbol{x}) = a_{i1} x_1 + a_{i2} x_2 + \cdots + a_{in} x_n \qquad (i = 1, 2, \dots, m).$$

A row $\boldsymbol{c}$ is called a solution of the system if, on substituting $\boldsymbol{x}$ by $\boldsymbol{c}$, all the equations are transformed into identities, that is,
$$F_1(\boldsymbol{c}) = b_1,\quad F_2(\boldsymbol{c}) = b_2,\quad \dots,\quad F_m(\boldsymbol{c}) = b_m.$$

**Definition**  
A system possessing at least one solution is said to be consistent, while a system with no solutions is called inconsistent. If a system is consistent and has only one solution, then it is said to be definite (or uniquely determined, since it has precisely one solution), and if it has more than one solution, it is indefinite.

| Case | Number of solutions | Term  |
| --- | --- | --- |
| No $\boldsymbol{c}$ satisfies all $F_i(\boldsymbol{c}) = b_i$ | $0$ | Inconsistent |
| Exactly one $\boldsymbol{c}$ satisfies all $F_i(\boldsymbol{c}) = b_i$ | $1$ | Definite (uniquely determined) |
| Multiple $\boldsymbol{c}$ satisfy all $F_i(\boldsymbol{c}) = b_i$ | $\infty$ (over infinite fields) | Indefinite |

In the $xy$-plane (two unknowns, $x_1 = x$ and $x_2 = y$), each equation $F_i(x, y) = b_i$ represents a **line**, and a solution $(x, y)$ is a point where all lines intersect.

| Case | System in $xy$-coordinates | Textbook term | Geometric meaning | Solution(s) |
| --- | --- | --- | --- | --- |
| **No solution** | $\begin{cases} x + y = 1 \\ x + y = 3 \end{cases}$ | **Inconsistent** | Two distinct parallel lines | None |
| **Unique solution** | $\begin{cases} x + y = 3 \\ x - y = 1 \end{cases}$ | **Definite** (uniquely determined) | Two intersecting lines | $(2, 1)$ |
| **Infinitely many** | $\begin{cases} x + y = 2 \\ 2x + 2y = 4 \end{cases}$ | **Indefinite** | Same line (coincident) | All $(x, 2 - x)$ |


**Theorem**  
if a system  of linear  equations  is consistent  and indefinite,  then  it has infinitely  many  solutions. 

## Gaussian Elimination

## Examples
