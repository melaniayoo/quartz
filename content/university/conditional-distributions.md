---
title: Conditional Distributions
---

## Conditional Distributions

Recall conditional probability:

$$
P(E\mid F)=\frac{P(E\cap F)}{P(F)}
$$

The same concept extends to random variables.

## Discrete Case: Conditional PMF

For $p_Y(y)>0$:

$$
\boxed{
p_{X|Y}(x|y)
=P(X=x\mid Y=y)
=\frac{p_{XY}(x,y)}{p_Y(y)}
}
$$

The marginal PMF is

$$
p_Y(y)=\sum_x p_{XY}(x,y)
$$

### Conditional CDF

$$
\boxed{
F_{X|Y}(x|y)
=P(X\leq x\mid Y=y)
=\sum_{a\leq x}p_{X|Y}(a|y)
}
$$

### Independence

If $X$ and $Y$ are independent:

$$
p_{X|Y}(x|y)
=\frac{p_X(x)p_Y(y)}{p_Y(y)}
=p_X(x)
$$

Knowing $Y$ does not change the distribution of $X$.

## Example 27.1: Conditional Poisson Distribution

Let independent random variables satisfy

$$
X\sim\operatorname{Poisson}(\lambda_1),
\qquad
Y\sim\operatorname{Poisson}(\lambda_2)
$$

Find the conditional PMF of $X$ given $X+Y=n$.

$$
P(X=k\mid X+Y=n)
=\frac{P(X=k,Y=n-k)}{P(X+Y=n)}
$$

By independence:

$$
=\frac{P(X=k)P(Y=n-k)}{P(X+Y=n)}
$$

Since

$$
X+Y\sim\operatorname{Poisson}(\lambda_1+\lambda_2)
$$

substituting and simplifying gives

$$
\boxed{
P(X=k\mid X+Y=n)
=\binom nk
\left(\frac{\lambda_1}{\lambda_1+\lambda_2}\right)^k
\left(\frac{\lambda_2}{\lambda_1+\lambda_2}\right)^{n-k}
}
$$

for $k=0,1,\ldots,n$, and zero otherwise.

Therefore,

$$
\boxed{
X\mid(X+Y=n)
\sim\operatorname{Binomial}
\left(n,\frac{\lambda_1}{\lambda_1+\lambda_2}\right)
}
$$

## Continuous Case: Conditional PDF

For $f_Y(y)>0$:

$$
\boxed{
f_{X|Y}(x|y)=\frac{f_{XY}(x,y)}{f_Y(y)}
}
$$

where

$$
f_Y(y)=\int_{-\infty}^{\infty}f_{XY}(x,y)\,dx
$$

### Conditional Probability

$$
P(X\in A\mid Y=y)=\int_A f_{X|Y}(x|y)\,dx
$$

### Conditional CDF

$$
\boxed{
F_{X|Y}(a|y)
=P(X\leq a\mid Y=y)
=\int_{-\infty}^{a}f_{X|Y}(x|y)\,dx
}
$$

### Law of Total Probability

$$
\boxed{
P(X\in A)=\int_{-\infty}^{\infty}
P(X\in A\mid Y=y)f_Y(y)\,dy
}
$$

### Independence

If $X$ and $Y$ are independent:

$$
f_{X|Y}(x|y)
=\frac{f_X(x)f_Y(y)}{f_Y(y)}
=f_X(x)
$$

## Example 27.2: Conditional Exponential Distribution

Given:

$$
f_{XY}(x,y)=
\begin{cases}
\frac{1}{y}e^{-x/y}e^{-y}, & x>0,\ y>0\\
0, & \text{otherwise}
\end{cases}
$$

Find $P(X>1\mid Y=1)$.

### Step 1: Find the marginal PDF of Y

For $y>0$:

$$
f_Y(y)=\int_0^\infty
\frac{1}{y}e^{-x/y}e^{-y}\,dx
=e^{-y}
$$

### Step 2: Find the conditional PDF

$$
f_{X|Y}(x|y)
=\frac{f_{XY}(x,y)}{f_Y(y)}
$$

$$
=\frac{\frac1y e^{-x/y}e^{-y}}{e^{-y}}
=\frac1y e^{-x/y},\quad x>0
$$

Recognize the exponential distribution:

$$
X\mid Y=y\sim\operatorname{Exp}\left(\frac1y\right)
$$

### Step 3: Calculate the probability

$$
P(X>1\mid Y=y)
=\int_1^\infty\frac1y e^{-x/y}\,dx
=e^{-1/y}
$$

Substitute $y=1$:

$$
\boxed{P(X>1\mid Y=1)=e^{-1}\approx0.3679}
$$

## Summary

| Property | Discrete | Continuous |
|---|---|---|
| Conditional distribution | $p_{XY}(x,y)/p_Y(y)$ | $f_{XY}(x,y)/f_Y(y)$ |
| Conditional CDF | Sum conditional PMF | Integrate conditional PDF |
| Normalization | $\sum_x p_{X \mid Y}(x \mid y)=1$ | $\int f_{X \mid Y}(x \mid y)dx=1$ |
| Independence | $p_{X \mid Y}=p_X$ | $f_{X \mid Y}=f_X$ |

## Exam Tips

- Conditional distribution = joint / marginal.
- The variable after the vertical bar determines
  the denominator.
- Treat the conditioning variable $y$ as a constant.
- Find the marginal before calculating the
  conditional distribution.
- Discrete: sum conditional probabilities.
- Continuous: integrate conditional densities.
- Independent Poisson variables conditioned on
  their sum produce a binomial distribution.
