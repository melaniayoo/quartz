---
title: Bernoulli and Binomial Random Variable
---

# Bernoulli Random Variable

A Bernoulli random variable has two outcomes:

$$
p_X(k)=
\begin{cases}
1-p, & k=0\\
p, & k=1
\end{cases}
$$

Notation:

$$
X\sim \text{Bernoulli}(p)
$$

Used for binary outcomes such as success/failure.

---

# Binomial Random Variable

Suppose there are $n$ independent Bernoulli$(p)$ trials.

Let

$$
X=\text{number of successes in the }n\text{ trials}.
$$

Then

$$
X\sim\text{Binomial}(n,p).
$$

Its PMF is

$$
P(X=k)
=
\binom{n}{k}p^k(1-p)^{n-k},
\qquad 0\le k\le n.
$$

Here,

$$
\binom{n}{k}
$$

counts the number of ways to choose which $k$ trials are successes.

---

# Binomial Mean and Variance

If

$$
X\sim\text{Binomial}(n,p),
$$

then

$$
E[X]=np
$$

and

$$
Var(X)=np(1-p).
$$

Also,

$$
E[X^2]=n(n-1)p^2+np.
$$

---

# Example: Defective Screws

If

$$
X\sim\text{Binomial}(10,0.01),
$$

and a pack is replaced if more than 1 screw is defective, then

$$
P(\text{replaced})
=
1-P(X=0)-P(X=1).
$$

This gives approximately

$$
P(\text{replaced})\approx0.004.
$$

---

# Poisson Random Variable

A Poisson random variable with parameter $\lambda>0$ has PMF

$$
P(X=k)
=
\frac{\lambda^k}{k!}e^{-\lambda},
\qquad k=0,1,2,\dots
$$

Notation:

$$
X\sim\text{Poisson}(\lambda).
$$

---

# Poisson Approximation to Binomial

Poisson can approximate

$$
Y\sim\text{Binomial}(n,p)
$$

when:

- $n$ is large
- $p$ is small
- $\lambda=np$ is fixed

Then

$$
Y\approx\text{Poisson}(\lambda).
$$

So

$$
P(Y=k)
\approx
\frac{\lambda^k}{k!}e^{-\lambda}.
$$

---

# When Poisson Is Useful

Poisson is useful for counting rare events over a fixed interval, such as:

- number of typos on a page
- number of items sold in a day
- number of radioactive emissions in a time interval
- number of failed pixels in a display

---

# Key Exam Formulas

Bernoulli:

$$
P(X=1)=p,\qquad P(X=0)=1-p
$$

Binomial:

$$
P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}
$$

$$
E[X]=np
$$

$$
Var(X)=np(1-p)
$$

Poisson:

$$
P(X=k)=\frac{\lambda^k}{k!}e^{-\lambda}
$$

Poisson approximation:

$$
\lambda=np
$$

> Binomial counts successes in a fixed number of independent trials; Poisson is often used to approximate rare-event counts when $n$ is large and $p$ is small.