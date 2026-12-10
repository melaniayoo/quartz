---
title: Markov and Chebyshev Inequalities and WLLN
---

## Markov's Inequality

For a non-negative random variable $X$ and $a>0$:

$$
\boxed{P(X\geq a)\leq\frac{E[X]}{a}}
$$

Used to find an upper probability bound when only
the mean is known.

### Proof

Define an indicator variable:

$$
I=
\begin{cases}
1, & X\geq a\\
0, & \text{otherwise}
\end{cases}
$$

Since $X\geq0$:

$$
I\leq\frac{X}{a}
$$

Taking expectations:

$$
P(X\geq a)=E[I]\leq\frac{E[X]}{a}
$$

## Chebyshev's Inequality

For a random variable $X$ with mean $\mu$ and
finite variance $\sigma^2$, and any $b>0$:

$$
\boxed{
P(|X-\mu|\geq b)\leq\frac{\sigma^2}{b^2}
}
$$

Using the complement:

$$
\boxed{
P(|X-\mu|<b)\geq1-\frac{\sigma^2}{b^2}
}
$$

Equivalently,

$$
P(\mu-b<X<\mu+b)\geq1-\frac{\sigma^2}{b^2}
$$

In terms of standard deviations ($b=k\sigma$, $\sigma>0$):

$$
P(|X-\mu|\geq k\sigma)\leq\frac1{k^2}
$$

### Proof

Apply Markov's inequality to the non-negative
random variable $(X-\mu)^2$:

$$
P(|X-\mu|\geq b)
=P((X-\mu)^2\geq b^2)
$$

$$
\leq\frac{E[(X-\mu)^2]}{b^2}
=\frac{\sigma^2}{b^2}
$$

## Markov vs. Chebyshev

| Property | Markov | Chebyshev |
|---|---|---|
| Required information | Mean | Mean and variance |
| Restriction | Non-negative RV | Finite variance |
| Measures | Large values | Deviation from mean |
| Result | Upper bound | Upper bound |
| Formula | $E[X]/a$ | $\sigma^2/b^2$ |

> [!important]
> Both inequalities provide probability bounds,
> not exact probabilities.

## Example 38.1: Factory Production

Given $E[X]=50$.

### a) Probability of producing at least 75 items

Using Markov:

$$
P(X\geq75)\leq\frac{50}{75}
$$

$$
\boxed{P(X\geq75)\leq\frac23}
$$

### b) Probability of producing between 40 and 60 items

Given $\operatorname{Var}(X)=25$.

Rewrite the interval around the mean:

$$
P(40<X<60)=P(|X-50|<10)
$$

Using the complement and Chebyshev:

$$
P(|X-50|\geq10)\leq\frac{25}{10^2}
=\frac14
$$

Therefore,

$$
P(40<X<60)\geq1-\frac14
$$

$$
\boxed{P(40<X<60)\geq\frac34}
$$

## Example 38.2: Chebyshev vs. Exact Probability

Let $X\sim U(0,10)$.

$$
E[X]=5,\qquad
\operatorname{Var}(X)=\frac{100}{12}=\frac{25}{3}
$$

Using Chebyshev:

$$
P(|X-5|\geq4)
\leq\frac{25/3}{4^2}
=\frac{25}{48}\approx0.52
$$

Exact probability:

$$
P(|X-5|\geq4)
=P(X\leq1)+P(X\geq9)
$$

$$
=\frac1{10}+\frac1{10}=0.20
$$

Chebyshev provides a valid bound but may not be tight.

## Weak Law of Large Numbers (WLLN)

Let $X_1,\ldots,X_n$ be iid random variables
with finite common mean $\mu$.

Define the sample mean:

$$
\bar X_n=\frac1n\sum_{i=1}^nX_i
$$

For any $\epsilon>0$:

$$
\boxed{
\lim_{n\to\infty}
P(|\bar X_n-\mu|\geq\epsilon)=0
}
$$

Equivalently,

$$
\boxed{
\lim_{n\to\infty}
P(|\bar X_n-\mu|<\epsilon)=1
}
$$

The sample mean converges in probability to
the true mean as the sample size increases.

### Proof Using Chebyshev

Assume finite common variance $\sigma^2$.

$$
E[\bar X_n]=\mu
$$

$$
\operatorname{Var}(\bar X_n)=\frac{\sigma^2}{n}
$$

Applying Chebyshev:

$$
\boxed{
P(|\bar X_n-\mu|\geq\epsilon)
\leq\frac{\sigma^2}{n\epsilon^2}
}
$$

As $n\to\infty$:

$$
\frac{\sigma^2}{n\epsilon^2}\to0
$$

Therefore,

$$
P(|\bar X_n-\mu|\geq\epsilon)\to0
$$

## Example 38.3: Repeated Coin Flips

Let $X_i\sim\operatorname{Bernoulli}(0.5)$
be independent coin flips.

The fraction of flips resulting in 1 is

$$
Z_n=\frac{X_1+\cdots+X_n}{n}
$$

Since $E[X_i]=0.5$, by WLLN:

$$
P(0.499<Z_n<0.501)
=P(|Z_n-0.5|<0.001)
$$

$$
\boxed{
P(0.499<Z_n<0.501)\to1
\quad\text{as }n\to\infty
}
$$

## Exam Tips

- Only mean given and $X\geq0$: use Markov.
- Mean and variance given: consider Chebyshev.
- Probability outside an interval: upper bound.
- Probability inside an interval: use complement
  to obtain a lower bound.
- Rewrite symmetric intervals using $|X-\mu|$.
- In Chebyshev, $b$ is the distance from the mean,
  not the endpoint of the interval.
- Sample mean variance: $\sigma^2/n$.
- WLLN concerns convergence of the sample mean,
  not individual observations.
- Probability bounds must remain between 0 and 1.