---
title: Standard Normal Distribution
---

# Standard Normal Distribution

If

$$
X\sim N(\mu,\sigma^2),
$$

then standardizing gives

$$
Z=\frac{X-\mu}{\sigma}.
$$

Therefore,

$$
Z\sim N(0,1).
$$

The standard normal pdf is

$$
f_Z(z)=\frac{1}{\sqrt{2\pi}}e^{-z^2/2}.
$$

---

# Mean and Variance of Normal RV

For

$$
X\sim N(\mu,\sigma^2),
$$

$$
E[X]=\mu
$$

and

$$
Var(X)=\sigma^2.
$$

---

# Standard Normal CDF

Define

$$
\Phi(z)=P(Z\le z)
$$

and the upper-tail probability

$$
Q(z)=P(Z>z).
$$

Thus,

$$
\Phi(z)+Q(z)=1.
$$

By symmetry,

$$
\Phi(-z)=1-\Phi(z)=Q(z).
$$

---

# Z-Score

For

$$
X\sim N(\mu,\sigma^2),
$$

the z-score of a value $x$ is

$$
z=\frac{x-\mu}{\sigma}.
$$

It tells how many standard deviations $x$ is from the mean.

To compute probabilities,

$$
P(a<X<b)
=
P\left(
\frac{a-\mu}{\sigma}
<
Z
<
\frac{b-\mu}{\sigma}
\right).
$$

Then use the standard normal CDF:

$$
P(a<X<b)
=
\Phi\left(\frac{b-\mu}{\sigma}\right)
-
\Phi\left(\frac{a-\mu}{\sigma}\right).
$$

---

# Example

If

$$
X\sim N(3,9),
$$

then

$$
\mu=3,\qquad \sigma=3.
$$

To find

$$
P(2<X<5),
$$

standardize:

$$
P\left(
-\frac13<Z<\frac23
\right).
$$

So

$$
P(2<X<5)
=
\Phi\left(\frac23\right)
-
\Phi\left(-\frac13\right)
\approx0.378.
$$

---

# Critical Z-Value

Define $z_\alpha$ such that

$$
P(Z>z_\alpha)=\alpha.
$$

Then

$$
z_\alpha
=
\Phi^{-1}(1-\alpha).
$$

By symmetry,

$$
-z_\alpha=\Phi^{-1}(\alpha).
$$

---

# Key Exam Formulas

Standardize:

$$
Z=\frac{X-\mu}{\sigma}
$$

Standard normal:

$$
Z\sim N(0,1)
$$

CDF:

$$
\Phi(z)=P(Z\le z)
$$

Tail:

$$
Q(z)=1-\Phi(z)
$$

Symmetry:

$$
\Phi(-z)=1-\Phi(z)
$$

Interval probability:

$$
P(a<X<b)
=
\Phi\left(\frac{b-\mu}{\sigma}\right)
-
\Phi\left(\frac{a-\mu}{\sigma}\right).
$$

> Most normal-distribution problems reduce to: **standardize → use $\Phi$ table → convert back if needed.**