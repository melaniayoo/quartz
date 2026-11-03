---
title: Poisson and Geometric Random Variables
---

# Poisson Mean and Variance

If

$$
X\sim \text{Poisson}(\lambda),
$$

then

$$
E[X]=\lambda
$$

and

$$
Var(X)=\lambda.
$$

Also,

$$
E[X^2]=\lambda(1+\lambda).
$$

---

# Poisson Example

If a sample emits on average $3.2$ particles per second, then

$$
X\sim\text{Poisson}(3.2).
$$

The probability of at most 2 particles is

$$
P(X\le2)
=
P(X=0)+P(X=1)+P(X=2).
$$

Using

$$
P(X=k)=\frac{\lambda^k}{k!}e^{-\lambda},
$$

$$
P(X\le2)
=
e^{-3.2}
+
3.2e^{-3.2}
+
\frac{(3.2)^2}{2!}e^{-3.2}
\approx0.3799.
$$

---

# Geometric Random Variable

Consider repeated independent Bernoulli$(p)$ trials.

Let

$$
X=\text{trial number of the first success}.
$$

Then

$$
X\sim\text{Geometric}(p).
$$

Its PMF is

$$
P(X=k)
=
(1-p)^{k-1}p,
\qquad k=1,2,\dots
$$

Interpretation:

- first $k-1$ trials are failures
- trial $k$ is the first success

---

# Geometric Tail Probability

For

$$
X\sim\text{Geometric}(p),
$$

$$
P(X\ge k)
=
(1-p)^{k-1}.
$$

This means the first $k-1$ trials must all be failures.

---

# Example: Drawing Balls

A bag has 2 white and 3 black balls, with replacement.

Let

$$
X=\text{number of draws until the first black ball}.
$$

Since

$$
P(\text{black})=\frac35,
$$

we have

$$
X\sim\text{Geometric}\left(\frac35\right).
$$

Thus,

$$
P(X=n)
=
\left(\frac25\right)^{n-1}\frac35.
$$

Also,

$$
P(X\ge k)
=
\left(\frac25\right)^{k-1}.
$$

---

# Geometric Mean and Variance

If

$$
X\sim\text{Geometric}(p),
$$

then

$$
E[X]=\frac1p
$$

$$
E[X^2]=\frac{2-p}{p^2}
$$

and

$$
Var(X)=\frac{1-p}{p^2}.
$$

---

# Key Exam Formulas

Poisson:

$$
P(X=k)=\frac{\lambda^k}{k!}e^{-\lambda}
$$

$$
E[X]=Var(X)=\lambda
$$

Geometric:

$$
P(X=k)=(1-p)^{k-1}p
$$

$$
P(X\ge k)=(1-p)^{k-1}
$$

$$
E[X]=\frac1p
$$

$$
Var(X)=\frac{1-p}{p^2}
$$