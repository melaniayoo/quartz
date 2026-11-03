---
title: Random Variables Variances and Examples
---

# Friendship Paradox

Let $f(i)$ be the number of friends person $i$ has.

If $Z$ is the number of friends of a uniformly random person, then

$$
E[Z]=\frac{1}{n}\sum_{i=1}^n f(i)
$$

and

$$
E[Z^2]=\frac{1}{n}\sum_{i=1}^n f(i)^2.
$$

If instead we choose a random person's **friend**, people with more friends are more likely to be chosen.

The expected number of friends of a random friend is

$$
E[W]=\frac{E[Z^2]}{E[Z]}.
$$

Since

$$
E[Z^2]\ge (E[Z])^2,
$$

we get

$$
E[W]\ge E[Z].
$$

> On average, your friends tend to have more friends than you do.

---

# Same-Birthday Events

Suppose person $i$ is born on day $r$ with probability $p_r$.

Let

$$
A_{i,j}=\{\text{persons }i\text{ and }j\text{ have the same birthday}\}.
$$

Then

$$
P(A_{1,3})
=
\sum_r p_r^2.
$$

Also,

$$
P(A_{1,3}\mid A_{1,2})
=
\frac{\sum_r p_r^3}{\sum_r p_r^2}.
$$

---

# Variance Under Linear Transformation

For constants $a,b$,

$$
Var(aX+b)=a^2Var(X).
$$

Adding $b$ does not change the spread, while multiplying by $a$ scales the variance by $a^2$.

---

# Standard Deviation

Variance has squared units.

If $X$ is measured in kg, then

$$
Var(X)
$$

has units of $\text{kg}^2$.

The **standard deviation** is

$$
SD(X)=\sqrt{Var(X)}.
$$

It has the same units as $X$.

---

# Key Exam Formulas

$$
E[Z^2]\ge(E[Z])^2
$$

$$
Var(aX+b)=a^2Var(X)
$$

$$
SD(X)=\sqrt{Var(X)}
$$

> Mean measures center, variance measures squared spread, and standard deviation measures spread in the original units.