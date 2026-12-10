---
title: Properties of Expectations
---

## Expectation of a Random Variable

Discrete:

$$
E[X]=\sum_x xp_X(x)
$$

Continuous:

$$
E[X]=\int_{-\infty}^{\infty}xf_X(x)\,dx
$$

## Expectation of a Function of Two Random Variables

For a function $g(X,Y)$:

**Discrete:**

$$
\boxed{
E[g(X,Y)]=\sum_y\sum_x g(x,y)p_{XY}(x,y)
}
$$

**Continuous:**

$$
\boxed{
E[g(X,Y)]=\int_{-\infty}^{\infty}
\int_{-\infty}^{\infty}
g(x,y)f_{XY}(x,y)\,dx\,dy
}
$$

There is no need to find the distribution of
$g(X,Y)$ before computing its expectation.

## Example 30.1: Expected Distance

Let $X,Y\sim U(0,L)$ be independent.

The distance between two people is $|X-Y|$.

By independence:

$$
f_{XY}(x,y)=\frac{1}{L^2},
\quad 0<x,y<L
$$

Therefore,

$$
E[|X-Y|]=\frac{1}{L^2}
\int_0^L\int_0^L|x-y|\,dx\,dy
$$

Split the integral at $x=y$:

$$
\int_0^L|x-y|\,dx
=\int_0^y(y-x)\,dx+\int_y^L(x-y)\,dx
$$

$$
=\frac{L^2}{2}+y^2-yL
$$

Hence,

$$
E[|X-Y|]=\frac{1}{L^2}
\int_0^L\left(\frac{L^2}{2}+y^2-yL\right)dy
$$

$$
\boxed{E[|X-Y|]=\frac{L}{3}}
$$

## Linearity of Expectation

$$
\boxed{E[X+Y]=E[X]+E[Y]}
$$

More generally,

$$
\boxed{
E\left[\sum_{i=1}^n X_i\right]
=\sum_{i=1}^n E[X_i]
}
$$

For constants $a,b,c$:

$$
E[aX+bY+c]=aE[X]+bE[Y]+c
$$

> [!important]
> Linearity of expectation does not require
> independence between random variables.

## Example 30.3: Sample Mean

Let $X_1,\ldots,X_n$ be iid with common mean $\mu$.

The sample mean is

$$
\boxed{\bar{X}=\frac{1}{n}\sum_{i=1}^n X_i}
$$

Using linearity:

$$
E[\bar{X}]
=\frac{1}{n}\sum_{i=1}^n E[X_i]
=\frac{n\mu}{n}
$$

$$
\boxed{E[\bar{X}]=\mu}
$$

Since the expected sample mean equals the true mean,
$\bar{X}$ is an **unbiased estimator** of $\mu$.

## Indicator Random Variables

An indicator random variable for an event $A$ is

$$
I_A=
\begin{cases}
1, & A\text{ occurs}\\
0, & \text{otherwise}
\end{cases}
$$

Its expectation is

$$
E[I_A]=1\cdot P(A)+0\cdot P(A^c)
$$

$$
\boxed{E[I_A]=P(A)}
$$

Indicators simplify problems involving the expected
number of occurrences.

## Example 30.4: Expected Number of Targets Not Hit

12 friends independently choose one of 10 targets
uniformly. Each hits their chosen target with
probability $p$, with independent hit outcomes.

Define

$$
X_i=
\begin{cases}
1, & \text{target }i\text{ is not hit}\\
0, & \text{otherwise}
\end{cases}
$$

The total number of targets not hit is

$$
X=\sum_{i=1}^{10}X_i
$$

Probability that one person hits target $i$:

$$
\frac{1}{10}p=\frac{p}{10}
$$

Probability that none of the 12 people hits target $i$:

$$
P(X_i=1)=\left(1-\frac{p}{10}\right)^{12}
$$

Since $X_i$ is an indicator:

$$
E[X_i]=\left(1-\frac{p}{10}\right)^{12}
$$

By linearity of expectation:

$$
E[X]=\sum_{i=1}^{10}E[X_i]
$$

$$
\boxed{
E[X]=10\left(1-\frac{p}{10}\right)^{12}
}
$$

## Exam Tips

- Given $E[g(X,Y)]$: multiply the function by the
  joint PMF/PDF, then sum/integrate.
- Absolute value $|x-y|$: split at $x=y$.
- Expectation of a sum: add individual expectations.
- Linearity of expectation does not require independence.
- Expected number of objects satisfying a condition:
  define indicator random variables.
- Indicator expectation: $E[I_A]=P(A)$.
- Unbiased estimator: expected value equals the
  true parameter.
- In general, $E[g(X)]\neq g(E[X])$.
