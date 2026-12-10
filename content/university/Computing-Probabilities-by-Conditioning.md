---
title: Computing Probabilities by Conditioning
---

## Law of Total Probability

Conditioning allows us to calculate probabilities
by considering all possible values of another
random variable $Y$.

### Discrete Case

$$
\boxed{
P(A)=\sum_y P(A\mid Y=y)p_Y(y)
}
$$

### Continuous Case

$$
\boxed{
P(A)=\int_{-\infty}^{\infty}
P(A\mid Y=y)f_Y(y)\,dy
}
$$

> [!tip]
> Fix the value of $Y=y$, calculate the conditional
> probability, then average over all possible values of $Y$.

## Example 34.1: Finding P(X < Y)

Let $X$ and $Y$ be independent continuous random variables.

Condition on $Y=y$:

$$
P(X<Y)=\int_{-\infty}^{\infty}
P(X<Y\mid Y=y)f_Y(y)\,dy
$$

Since $Y=y$ is fixed,

$$
=\int_{-\infty}^{\infty}
P(X<y\mid Y=y)f_Y(y)\,dy
$$

By independence:

$$
P(X<y\mid Y=y)=P(X<y)=F_X(y)
$$

Therefore,

$$
\boxed{
P(X<Y)=\int_{-\infty}^{\infty}
F_X(y)f_Y(y)\,dy
}
$$

Alternatively, using the joint PDF:

$$
P(X<Y)=\int_{-\infty}^{\infty}
\int_{-\infty}^{y}
f_X(x)f_Y(y)\,dx\,dy
$$

Both methods give the same result.

## Example 34.2: Distribution of X + Y

Let $Z=X+Y$, where $X$ and $Y$ are independent
continuous random variables.

### CDF

Condition on $Y=y$:

$$
F_Z(a)=P(X+Y\leq a)
$$

$$
=\int_{-\infty}^{\infty}
P(X+y\leq a\mid Y=y)f_Y(y)\,dy
$$

By independence:

$$
=\int_{-\infty}^{\infty}
P(X\leq a-y)f_Y(y)\,dy
$$

Therefore,

$$
\boxed{
F_Z(a)=\int_{-\infty}^{\infty}
F_X(a-y)f_Y(y)\,dy
}
$$

### PDF

Differentiate the CDF with respect to $a$:

$$
f_Z(a)=\frac{d}{da}F_Z(a)
$$

$$
\boxed{
f_Z(a)=\int_{-\infty}^{\infty}
f_X(a-y)f_Y(y)\,dy
}
$$

This is the convolution formula for the sum
of independent continuous random variables.

## Exam Tips

- Discrete conditioning variable: sum.
- Continuous conditioning variable: integrate.
- Treat $Y=y$ as a fixed constant.
- Independence allows us to remove conditioning:

$$
P(X\leq a\mid Y=y)=P(X\leq a)
$$

- Comparing independent random variables:
  use the CDF of one and PDF of the other.
- For the distribution of a sum:
  find the CDF by conditioning, then differentiate.