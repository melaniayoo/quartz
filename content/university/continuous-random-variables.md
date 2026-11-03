---
title: Continuous Random Variables
---

# Continuous Random Variables

A **continuous random variable** can take values over a continuum, such as:

- lifetime of a device
- voltage
- rainfall
- angle

Its probabilities are described by a **probability density function (pdf)** $f_X(x)$.

For a set $B$,

$$
P(X\in B)=\int_B f_X(x)\,dx.
$$

A valid pdf must satisfy

$$
f_X(x)\ge0
$$

and

$$
\int_{-\infty}^{\infty}f_X(x)\,dx=1.
$$

---

# Probabilities from a PDF

For an interval,

$$
P(a\le X\le b)
=
\int_a^b f_X(x)\,dx.
$$

For a continuous random variable,

$$
P(X=a)=0.
$$

So endpoint inclusion does not matter:

$$
P(a<X<b)=P(a\le X\le b).
$$

---

# CDF and PDF

The CDF is

$$
F_X(a)=P(X\le a)
=
\int_{-\infty}^{a}f_X(x)\,dx.
$$

If differentiable,

$$
f_X(a)=\frac{d}{da}F_X(a).
$$

So:

- PDF → integrate to get probabilities/CDF
- CDF → differentiate to get PDF

---

# Example: Exponential-Type PDF

Suppose

$$
f_X(x)=
\begin{cases}
\lambda e^{-x/100}, & x\ge0\\
0, & x<0
\end{cases}
$$

Since the pdf must integrate to 1,

$$
\lambda=\frac1{100}.
$$

Thus,

$$
P(50<X<150)
=
\int_{50}^{150}\frac1{100}e^{-x/100}\,dx
$$

$$
=
e^{-1/2}-e^{-3/2}
\approx0.383.
$$

Also,

$$
P(X<100)
=
1-e^{-1}
\approx0.632.
$$

---

# Transformation of a Continuous Random Variable

If

$$
Y=2X,
$$

then

$$
F_Y(a)
=
P(Y\le a)
=
P\left(X\le\frac a2\right)
=
F_X\left(\frac a2\right).
$$

Differentiating,

$$
f_Y(a)
=
\frac12 f_X\left(\frac a2\right).
$$

> When scaling a continuous random variable, the pdf must also scale so that its total area remains 1.

---

# Key Exam Formulas

$$
P(a\le X\le b)
=
\int_a^b f_X(x)\,dx
$$

$$
P(X=a)=0
$$

$$
F_X(x)=\int_{-\infty}^{x}f_X(u)\,du
$$

$$
f_X(x)=F_X'(x)
$$

$$
\int_{-\infty}^{\infty}f_X(x)\,dx=1
$$