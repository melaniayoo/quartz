---
title: Functions of a Random Variable and Variance
---

# Functions of a Random Variable

If $X$ is a random variable and

$$
Y=g(X),
$$

then $Y$ is also a random variable.

For discrete $X$,

$$
E[g(X)]
=
\sum_x g(x)p_X(x)
$$

> In general,
> $$
> E[g(X)]\neq g(E[X]).
> $$

---

# Linearity of Expectation

For constants $a,b$,

$$
E[aX+b]
=
aE[X]+b.
$$

Also,

$$
E[X^n]
$$

is called the **$n$-th moment** of $X$.

---

# Example: $Y=X^2$

Suppose

$$
P(X=-1)=0.1,\qquad
P(X=0)=0.3,\qquad
P(X=1)=0.6.
$$

Then

$$
E[X]
=
(-1)(0.1)+0(0.3)+1(0.6)
=
0.5.
$$

Since $Y=X^2$,

$$
P(Y=0)=0.3,\qquad
P(Y=1)=0.7,
$$

so

$$
E[Y]=E[X^2]=0.7.
$$

Notice

$$
(E[X])^2=0.25\neq0.7=E[X^2].
$$

---

# Variance

Variance measures the **spread of a random variable around its mean**.

Let

$$
\mu_X=E[X].
$$

Then

$$
Var(X)
=
E[(X-\mu_X)^2].
$$

Equivalent and often easier formula:

$$
Var(X)
=
E[X^2]-(E[X])^2.
$$

Variance is always nonnegative:

$$
Var(X)\ge0.
$$

Therefore,

$$
E[X^2]\ge(E[X])^2.
$$

---

# Example: Fair Die

For a fair 6-sided die,

$$
E[X]=\frac72
$$

and

$$
E[X^2]=\frac{91}{6}.
$$

Therefore,

$$
Var(X)
=
\frac{91}{6}
-
\left(\frac72\right)^2
=
\frac{35}{12}.
$$

---

# Important Expectation Idea

If

$$
Y=g(X),
$$

find the expectation using

$$
E[Y]
=
E[g(X)]
=
\sum_x g(x)p_X(x).
$$

Do **not** generally substitute the mean into the function.

For example, if flight time is

$$
T=\frac{3500}{V},
$$

then

$$
E[T]\neq\frac{3500}{E[V]}.
$$

---

# Key Exam Formulas

$$
E[g(X)]
=
\sum_x g(x)p_X(x)
$$

$$
E[aX+b]
=
aE[X]+b
$$

$$
Var(X)
=
E[(X-E[X])^2]
$$

$$
Var(X)
=
E[X^2]-(E[X])^2
$$

> Mean describes the **center** of a distribution; variance describes its **spread**.