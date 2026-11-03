---
title: Uniform and Normal Random Variables
---

# Uniform Random Variable

If

$$
X\sim U(a,b),
$$

then

$$
f_X(x)=
\begin{cases}
\frac{1}{b-a}, & a<x<b\\
0, & \text{else}
\end{cases}
$$

and

$$
F_X(x)=
\begin{cases}
0, & x<a\\
\frac{x-a}{b-a}, & a\le x\le b\\
1, & x\ge b.
\end{cases}
$$

For a uniform random variable,

$$
E[X]=\frac{a+b}{2}
$$

and

$$
Var(X)=\frac{(b-a)^2}{12}.
$$

---

# Uniform Example

If arrival time is uniform on $[0,30]$, then probability is proportional to interval length.

Example:

$$
P(\text{wait less than 5 min})=\frac{10}{30}=\frac13.
$$

> For uniform distributions, equal-length intervals have equal probability.

---

# Normal (Gaussian) Random Variable

A normal random variable is denoted

$$
X\sim N(\mu,\sigma^2).
$$

Its pdf is

$$
f_X(x)
=
\frac{1}{\sqrt{2\pi}\sigma}
e^{-\frac{(x-\mu)^2}{2\sigma^2}}.
$$

Here:

- $\mu$ = mean / center
- $\sigma^2$ = variance
- $\sigma$ = standard deviation

The distribution is symmetric about $\mu$.

---

# Linear Transformation of a Normal RV

If

$$
X\sim N(\mu,\sigma^2)
$$

and

$$
Y=aX+b,
$$

then

$$
Y\sim N(a\mu+b,\ a^2\sigma^2).
$$

So:

$$
E[Y]=a\mu+b
$$

and

$$
Var(Y)=a^2\sigma^2.
$$

---

# Key Exam Formulas

Uniform:

$$
E[X]=\frac{a+b}{2}
$$

$$
Var(X)=\frac{(b-a)^2}{12}
$$

Normal:

$$
X\sim N(\mu,\sigma^2)
$$

Linear transform:

$$
aX+b\sim N(a\mu+b,\ a^2\sigma^2)
$$