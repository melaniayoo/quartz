---
title: Discrete Random Variables
---

# Discrete Random Variables

A **discrete random variable** takes at most a countable number of possible values.

If $X$ can take values in

$$
\mathcal{X}=\{x_1,x_2,\dots\},
$$

its **probability mass function (PMF)** is

$$
p_X(x)=P(X=x).
$$

A valid PMF must satisfy

$$
p_X(x)\ge0
$$

and

$$
\sum_{x\in\mathcal X}p_X(x)=1.
$$

---

# Example: Finding a PMF Constant

If

$$
p_X(k)=C\frac{\lambda^k}{k!},
\qquad k=0,1,2,\dots
$$

then use

$$
\sum_{k=0}^{\infty}p_X(k)=1.
$$

Since

$$
\sum_{k=0}^{\infty}\frac{\lambda^k}{k!}=e^\lambda,
$$

we get

$$
C=e^{-\lambda}.
$$

Thus

$$
P(X=0)=e^{-\lambda}.
$$

Also,

$$
P(X>1)
=
1-P(X=0)-P(X=1).
$$

---

# Cumulative Distribution Function

The **CDF** is

$$
F_X(x)=P(X\le x).
$$

For a discrete random variable, the CDF is a **step function**.

Important facts:

- the jump at $x=a$ has size
  $$
  P(X=a)
  $$
- the CDF is closed on the right side of each jump
- $F_X(x)$ eventually approaches 1

Example:

If

$$
P(X=1)=\frac13,\qquad
P(X=2)=\frac12,\qquad
P(X=3)=\frac16,
$$

then

$$
F_X(x)=
\begin{cases}
0, & x<1\\
\frac13, & 1\le x<2\\
\frac56, & 2\le x<3\\
1, & x\ge3
\end{cases}
$$

---

# Expected Value

The expected value or mean is

$$
E[X]
=
\sum_{x\in\mathcal X}x\,p_X(x).
$$

It is a **probability-weighted average** of the possible values of $X$.

---

# Indicator Random Variable

For an event $A$, define

$$
I_A=
\begin{cases}
1, & A\text{ occurs}\\
0, & A\text{ does not occur}
\end{cases}
$$

Then

$$
E[I_A]=P(A).
$$

This is a very useful identity.

---

# Key Ideas

- PMF gives
  $$
  P(X=x)
  $$
- CDF gives
  $$
  P(X\le x)
  $$
- PMF values must add to 1.
- CDF jumps by exactly the PMF value at that point.
- Expected value is
  $$
  E[X]=\sum_x x\,p_X(x)
  $$
- For an indicator variable,
  $$
  E[I_A]=P(A).
  $$