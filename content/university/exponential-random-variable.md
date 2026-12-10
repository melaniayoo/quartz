---
title: Exponential Random Variable
---

## Exponential Distribution

$X\sim\operatorname{Exp}(\lambda)$, where $\lambda>0$ is the rate parameter.

Used to model waiting times, service times, and device lifetimes.

### PDF

$$
f_X(x)=
\begin{cases}
\lambda e^{-\lambda x}, & x\geq0\\
0, & \text{otherwise}
\end{cases}
$$

### CDF

$$
F_X(x)=
\begin{cases}
1-e^{-\lambda x}, & x\geq0\\
0, & x<0
\end{cases}
$$

### Probability Formulas

For $0\leq a<b$:

- Within time $a$: $P(X\leq a)=1-e^{-\lambda a}$
- More than time $a$: $P(X>a)=e^{-\lambda a}$
- Between $a$ and $b$:

$$
P(a<X<b)=e^{-\lambda a}-e^{-\lambda b}
$$

## Moments, Mean and Variance

Using integration by parts:

$$
E[X^n]=\frac{n}{\lambda}E[X^{n-1}]
$$

Since $E[X^0]=1$:

$$
E[X^n]=\frac{n!}{\lambda^n}
$$

Therefore,

$$
\boxed{E[X]=\frac{1}{\lambda}}
$$

$$
E[X^2]=\frac{2}{\lambda^2}
$$

$$
\boxed{\operatorname{Var}(X)=\frac{1}{\lambda^2}}
$$

If the mean is given, $\lambda=1/E[X]$.

## Memoryless Property

The exponential distribution is memoryless:

$$
\boxed{P(X>s+t\mid X>t)=P(X>s)}
$$

Proof:

$$
P(X>s+t\mid X>t)
=\frac{P(X>s+t)}{P(X>t)}
=\frac{e^{-\lambda(s+t)}}{e^{-\lambda t}}
=e^{-\lambda s}
$$

The remaining waiting time does not depend on how
long you have already waited.

> [!important]
> For a non-memoryless distribution, use the general
> conditional probability formula:
>
> $$
> P(X>s+t\mid X>t)
> =\frac{1-F_X(s+t)}{1-F_X(t)}
> $$

## Examples

### ATM Waiting Time

$X\sim\operatorname{Exp}(1/3)$.

$$
P(X>3)=e^{-1}\approx0.3679
$$

$$
P(3<X<6)=e^{-1}-e^{-2}\approx0.2325
$$

### Battery Lifetime

Mean lifetime = 10,000 km.

$$
\lambda=\frac{1}{10000}
$$

Probability of surviving another 5000 km,
regardless of previous usage:

$$
P(X>d+5000\mid X>d)
=e^{-5000/10000}\approx0.607
$$

### Two Bank Tellers

A and B are being served, while C waits.

Once either A or B finishes, C and the remaining
person have identically distributed remaining
service times by the memoryless property.

Assuming independent service times, by symmetry:

$$
P(\text{C leaves last})=\frac12
$$

## Applications

- Service times in queuing systems
- Time between radioactive decays
- Device failure times
- Credit risk modelling

## Exam Tips

- Waiting time → Exponential distribution.
- Number of occurrences → Poisson distribution.
- "Within" → Use CDF.
- "More than" → Use $1-\text{CDF}$.
- "Already waited" → Check memoryless property.
- $\lambda$ is the rate, not the mean.