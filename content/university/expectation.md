---
title: Expectation
---

# Expected Value

For a continuous random variable $X$,

$$
E[X]=\int_{-\infty}^{\infty}x f_X(x)\,dx.
$$

More generally, for a function $g(X)$,

$$
E[g(X)]
=
\int_{-\infty}^{\infty} g(x)f_X(x)\,dx.
$$

## Example

If

$$
f_X(x)=
\begin{cases}
2x, & 0\le x\le1\\
0, & \text{else}
\end{cases}
$$

then

$$
E[X]
=
\int_0^1 x(2x)\,dx
=
\frac23.
$$

---

# Expectation of a Function

Instead of finding the distribution of $Y=g(X)$ first, use

$$
E[g(X)]
=
\int g(x)f_X(x)\,dx.
$$

Example: if $X\sim U(0,1)$,

$$
E[e^X]
=
\int_0^1 e^x dx
=
e-1.
$$

---

# Tail Expectation Formula

For a nonnegative random variable,

$$
E[X]
=
\int_0^\infty P(X>x)\,dx.
$$

---

# Linearity of Expectation

For constants $a,b$,

$$
E[aX+b]
=
aE[X]+b.
$$

---

# Variance

For a continuous random variable,

$$
Var(X)
=
E[(X-E[X])^2].
$$

Equivalent formula:

$$
Var(X)
=
E[X^2]-(E[X])^2.
$$

where

$$
E[X^2]
=
\int_{-\infty}^{\infty}x^2f_X(x)\,dx.
$$

For constants $a,b$,

$$
Var(aX+b)
=
a^2Var(X).
$$

---

# Example

For

$$
f_X(x)=2x,\qquad 0\le x\le1,
$$

we have

$$
E[X]=\frac23
$$

and

$$
E[X^2]
=
\int_0^1 x^2(2x)\,dx
=
\frac12.
$$

Therefore,

$$
Var(X)
=
\frac12-\left(\frac23\right)^2.
$$

---

# Key Exam Formulas

$$
E[X]
=
\int x f_X(x)\,dx
$$

$$
E[g(X)]
=
\int g(x)f_X(x)\,dx
$$

$$
Var(X)
=
E[X^2]-(E[X])^2
$$

$$
E[aX+b]=aE[X]+b
$$

$$
Var(aX+b)=a^2Var(X)
$$