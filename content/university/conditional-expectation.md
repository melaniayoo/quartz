---
title: Conditional Expectation
---

## Conditional Expectation

The expected value of $X$ given that $Y=y$.

### Discrete Case

$$
\boxed{
E[X\mid Y=y]=\sum_x xp_{X\mid Y}(x\mid y)
}
$$

where

$$
p_{X\mid Y}(x\mid y)
=\frac{p_{XY}(x,y)}{p_Y(y)}
$$

### Continuous Case

$$
\boxed{
E[X\mid Y=y]
=\int_{-\infty}^{\infty}xf_{X\mid Y}(x\mid y)\,dx
}
$$

where

$$
f_{X\mid Y}(x\mid y)
=\frac{f_{XY}(x,y)}{f_Y(y)}
$$

The marginal in the denominator must be positive.

## Properties of Conditional Expectation

For a function $g(X)$:

**Discrete:**

$$
E[g(X)\mid Y=y]
=\sum_x g(x)p_{X\mid Y}(x\mid y)
$$

**Continuous:**

$$
E[g(X)\mid Y=y]
=\int_{-\infty}^{\infty}
g(x)f_{X\mid Y}(x\mid y)\,dx
$$

Linearity:

$$
E\left[\sum_{i=1}^n X_i\mid Y=y\right]
=\sum_{i=1}^n E[X_i\mid Y=y]
$$

## Example 33.1: Conditional Exponential Distribution

Given:

$$
f_{XY}(x,y)=\frac1y e^{-x/y}e^{-y},
\quad x,y>0
$$

From marginalization:

$$
f_Y(y)=e^{-y},\quad y>0
$$

Therefore,

$$
f_{X\mid Y}(x\mid y)=\frac1y e^{-x/y}
$$

Recognize:

$$
X\mid Y=y\sim\operatorname{Exp}\left(\frac1y\right)
$$

Since the exponential mean is $1/\lambda$:

$$
\boxed{E[X\mid Y=y]=y}
$$

Equivalently,

$$
E[X\mid Y]=Y
$$

> [!note]
> $E[X\mid Y=y]$ is a function of a fixed value $y$,
> while $E[X\mid Y]$ is itself a random variable.

## Law of Total Expectation

Also called the **tower property** or **iterated expectation**.

$$
\boxed{E[X]=E[E[X\mid Y]]}
$$

### Discrete Conditioning Variable

$$
E[X]=\sum_y E[X\mid Y=y]p_Y(y)
$$

### Continuous Conditioning Variable

$$
E[X]=\int_{-\infty}^{\infty}
E[X\mid Y=y]f_Y(y)\,dy
$$

> [!tip]
> First calculate the expected value for a fixed
> value of $Y$, then average over all possible
> values of $Y$.

## Example 33.2: Three Doors Problem

Three doors are selected with equal probability:

- Door 1: exits after 3 minutes.
- Door 2: returns to the room after 5 minutes.
- Door 3: returns to the room after 7 minutes.

Let $X$ be the total time until exiting,
and $Y$ be the first door selected.

$$
E[X\mid Y=1]=3
$$

$$
E[X\mid Y=2]=5+E[X]
$$

$$
E[X\mid Y=3]=7+E[X]
$$

Using the law of total expectation:

$$
E[X]=\frac13(3+5+E[X]+7+E[X])
$$

$$
3E[X]=15+2E[X]
$$

$$
\boxed{E[X]=15\text{ min}}
$$

Returning to the room restarts the experiment,
which is why another $E[X]$ is added.

## Example 33.3: Expectation of a Random Sum

Let

$$
S=\sum_{i=1}^{N}X_i
$$

where $X_i$ are iid and $N$ is independent of
the $X_i$ and takes non-negative integer values.

Condition on $N=n$:

$$
E[S\mid N=n]
=E\left[\sum_{i=1}^nX_i\right]
=nE[X_1]
$$

Therefore,

$$
E[S\mid N]=NE[X_1]
$$

Using the law of total expectation:

$$
E[S]=E[NE[X_1]]
$$

$$
\boxed{
E\left[\sum_{i=1}^{N}X_i\right]
=E[N]E[X_1]
}
$$

### Store Example

- Expected number of customers: $E[N]=50$.
- Expected spending per customer: $E[X_i]=8$.

$$
E[S]=50\times8
$$

$$
\boxed{E[S]=400\text{ dollars}}
$$

## Exam Tips

- Conditional expectation: use conditional PMF/PDF
  instead of ordinary PMF/PDF.
- Treat $y$ as a constant when calculating
  $E[X\mid Y=y]$.
- Recognize standard conditional distributions
  to avoid unnecessary integration.
- Conditioning on another random variable:
  use $E[X]=E[E[X\mid Y]]$.
- Restarting experiments: write a recursive
  equation for $E[X]$.
- Random number of summands: condition on $N$ first.
- Linearity of conditional expectation does not
  require independence.
