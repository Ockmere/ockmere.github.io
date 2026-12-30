---
title: The Spectral Theorem for Symmetric Matrices
author: Hannah Whitfield
date: October 2026
bibliography: references.bib
numbersections: true
---

[TOC]

# Why symmetric matrices are easy {#sec:why}

Most matrices cannot be diagonalized over the real numbers. A rotation of the plane by a right angle,

$$ R = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, $$

has no real eigenvector at all, and the shear $\left(\begin{smallmatrix} 1 & 1 \\ 0 & 1 \end{smallmatrix}\right)$ has only one direction of them. Symmetric matrices never fail in either way. These notes prove it from scratch, following the spirit of [@axler2015, ch. 7]. All we need is the dot product $\langle x, y \rangle = x^{\mathsf T} y$ and one fact from calculus.

::: definition Symmetric matrix {#def:sym}
A matrix $A \in \mathbb{R}^{n \times n}$ is **symmetric** if $A^{\mathsf T} = A$, that is,
$$ \langle Ax, y \rangle = \langle x, Ay \rangle \qquad \text{for all } x, y \in \mathbb{R}^n. $$ {#eq:sym}
:::

# Three steps

::: lemma Real eigenvalues {#lem:real}
Every eigenvalue of a real symmetric matrix is real.
:::

::: proof
Let $Az = \lambda z$ with $z \in \mathbb{C}^n \setminus \{0\}$. Write $z^{*}$ for the conjugate transpose. Since $A$ is real and symmetric,

$$
\begin{aligned}
\lambda \, z^{*} z &= z^{*} (A z) \\
  &= (A z)^{*} z && \text{because } A^{*} = A \\
  &= \overline{\lambda} \, z^{*} z .
\end{aligned}
$$

As $z^{*} z = \sum_k |z_k|^2 > 0$, we may divide, and $\lambda = \overline{\lambda}$.
:::

::: lemma Orthogonal eigenvectors {#lem:orth}
Eigenvectors that belong to different eigenvalues of a symmetric matrix are orthogonal.
:::

::: proof
If $Ax = \lambda x$ and $Ay = \mu y$, then @eq:sym gives $\lambda \langle x, y \rangle = \mu \langle x, y \rangle$, so
$$ (\lambda - \mu) \langle x, y \rangle = 0. $$
The first factor is not zero.
:::

::: theorem Spectral theorem {#thm:spectral}
Let $A$ be a real symmetric $n \times n$ matrix. Then there are an orthogonal matrix $Q$ and real numbers $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n$ with

$$
A = Q \Lambda Q^{\mathsf T}
  = \left[\begin{array}{c|c|c|c} & & & \\ q_1 & q_2 & \cdots & q_n \\ & & & \end{array}\right]
    \begin{bmatrix} \lambda_1 & & & \\ & \lambda_2 & & \\ & & \ddots & \\ & & & \lambda_n \end{bmatrix}
    \left[\begin{array}{c} q_1^{\mathsf T} \\ \hline q_2^{\mathsf T} \\ \hline \vdots \\ \hline q_n^{\mathsf T} \end{array}\right]
  = \sum_{k=1}^{n} \lambda_k \, q_k q_k^{\mathsf T}. \label{eq:spectral}
$$
:::

::: proof
We use induction on $n$; for $n = 1$ there is nothing to show.

1. The function $f(x) = \langle Ax, x \rangle$ is continuous, and the unit sphere is compact. So $f$ has a maximum there, say at $q_1$.
2. For every unit vector $v \perp q_1$ the curve $x(t) = q_1 \cos t + v \sin t$ stays on the sphere. Its value $f(x(t))$ is greatest at $t = 0$, so
   $$ 0 = \left. \frac{\mathrm{d}}{\mathrm{d}t} f(x(t)) \right|_{t=0} = 2 \langle A q_1, v \rangle . $$
3. Hence $A q_1$ is orthogonal to everything that is orthogonal to $q_1$. It is a multiple of $q_1$: $A q_1 = \lambda_1 q_1$.
4. If $v \perp q_1$, then $\langle Av, q_1 \rangle = \langle v, A q_1 \rangle = \lambda_1 \langle v, q_1 \rangle = 0$. So $A$ maps the space $q_1^{\perp}$ to itself, and there the induction hypothesis applies.
:::

::: remark
The proof does not use @lem:real. It shows once more that real eigenvalues exist, and this argument is the one that survives in infinite dimensions.
:::

::: corollary Rayleigh quotient {#cor:rayleigh}
For a symmetric matrix $A$,
$$ \lambda_1 = \max_{x \neq 0} \frac{\langle Ax, x \rangle}{\langle x, x \rangle}, \qquad \lambda_n = \min_{x \neq 0} \frac{\langle Ax, x \rangle}{\langle x, x \rangle}. $$
:::

# An example by hand {#sec:example}

Take

$$
A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 1 \\ 0 & 1 & 2 \end{bmatrix},
\qquad
\det(A - \lambda I) =
\begin{vmatrix} 2-\lambda & 1 & 0 \\ 1 & 2-\lambda & 1 \\ 0 & 1 & 2-\lambda \end{vmatrix}
= (2 - \lambda)\left[(2-\lambda)^2 - 2\right].
$$ {#eq:char}

The roots of @eq:char and the eigenvectors stand in @tbl:eigen.

| $k$ | $\lambda_k$ | Eigenvector, not normalized | $\lVert\cdot\rVert$ |
|:---:|:-----------:|:---------------------------:|:---:|
| 1 | $2 + \sqrt 2$ | $(1, \sqrt 2, 1)^{\mathsf T}$ | $2$ |
| 2 | $2$ | $(1, 0, -1)^{\mathsf T}$ | $\sqrt 2$ |
| 3 | $2 - \sqrt 2$ | $(1, -\sqrt 2, 1)^{\mathsf T}$ | $2$ |

: The eigenvalues of @eq:char and one eigenvector for each {#tbl:eigen}

A quick check: the trace is $2 + 2 + 2 = 6 = \lambda_1 + \lambda_2 + \lambda_3$, and
$$ \det A = \lambda_1 \lambda_2 \lambda_3 = 2\,(2+\sqrt2)(2-\sqrt2) = 4. $$

# Exercises

::: exercise {#ex:proj}
Show that $P = q_k q_k^{\mathsf T}$ satisfies $P^2 = P = P^{\mathsf T}$. What are its eigenvalues?
:::

::: exercise {#ex:quad}
Classify the curve $5x^2 + 4xy + 2y^2 = 6$ with @thm:spectral.
:::

::: exercise
Let $A$ be symmetric with $\lambda_n > 0$. Prove that
$$
\lVert x \rVert_A = \sqrt{\langle Ax, x \rangle}, \qquad
\lVert x \rVert_A \begin{cases} \le \sqrt{\lambda_1}\, \lVert x \rVert, \\[2pt] \ge \sqrt{\lambda_n}\, \lVert x \rVert \end{cases}
$$
defines a norm. (*Hint:* use @cor:rayleigh.)
:::

# Answers {.appendix #sec:answers}

@ex:proj
: The eigenvalues are $1$, once, and $0$, exactly $n - 1$ times.

@ex:quad
: The matrix is $\left(\begin{smallmatrix} 5 & 2 \\ 2 & 2 \end{smallmatrix}\right)$ with eigenvalues $6$ and $1$. In the axes of its eigenvectors the curve is $6u^2 + v^2 = 6$: an ellipse with half-axes $1$ and $\sqrt 6$.
