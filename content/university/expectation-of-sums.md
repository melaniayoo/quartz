---
title: Expectation of Sums
---

# Expectation of Sums

If

$$
Z=X+Y,
$$

then

$$
E[Z]=E[X]+E[Y].
$$

More generally,

$$
E[X_1+\cdots+X_n]
=
E[X_1]+\cdots+E[X_n].
$$

This is **linearity of expectation** and does **not require independence**.

---

# Example: Binomial Mean

Let

$$
X=X_1+\cdots+X_n
$$

where each $X_i$ is an independent Bernoulli$(p)$ trial.

Then

$$
E[X]
=
E[X_1]+\cdots+E[X_n]
=
np.
$$

Also,

$$
E[X^2]
=
np+n(n-1)p^2.
$$

---

# CDF

The cumulative distribution function is

$$
F_X(x)=P(X\le x).
$$

Important properties:

$$
0\le F_X(x)\le1
$$

$F_X(x)$ is non-decreasing.

$$
\lim_{x\to\infty}F_X(x)=1
$$

$$
\lim_{x\to-\infty}F_X(x)=0
$$

The CDF is **right-continuous**:

$$
\lim_{x\to a^+}F_X(x)=F_X(a).
$$

A left-hand limit also exists:

$$
\lim_{x\to a^-}F_X(x).
$$

A jump at $x=a$ corresponds to probability mass at $a$.
![CDF](./images/cdf.png)

---

# Key Exam Ideas

- Linearity:
  $$
  E\left[\sum_i X_i\right]=\sum_i E[X_i]
  $$

- For $X\sim\text{Binomial}(n,p)$:
  $$
  E[X]=np
  $$

- CDF:
  $$
  F_X(x)=P(X\le x)
  $$

- CDFs are non-decreasing, right-continuous, approach $0$ on the left and $1$ on the right.