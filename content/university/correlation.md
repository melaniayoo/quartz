---
title: Correlation
---

## Correlation Coefficient

Correlation measures the strength and direction of
the linear relationship between two random variables.

$$
\boxed{
\rho(X,Y)=
\frac{\operatorname{Cov}(X,Y)}
{\sqrt{\operatorname{Var}(X)\operatorname{Var}(Y)}}
}
$$

Equivalently,

$$
\rho(X,Y)=\frac{\operatorname{Cov}(X,Y)}
{\sigma_X\sigma_Y}
$$

where $\sigma_X,\sigma_Y>0$.

Therefore,

$$
\boxed{\operatorname{Cov}(X,Y)=\rho\sigma_X\sigma_Y}
$$

Correlation is dimensionless, unlike covariance.

## Range of Correlation

$$
\boxed{-1\leq\rho(X,Y)\leq1}
$$

### Proof

Since variance is always non-negative,

$$
0\leq\operatorname{Var}
\left(\frac{X}{\sigma_X}-\frac{Y}{\sigma_Y}\right)
$$

Expanding:

$$
=1+1-2\rho(X,Y)
=2-2\rho(X,Y)
$$

Therefore,

$$
\rho(X,Y)\leq1
$$

Similarly,

$$
0\leq\operatorname{Var}
\left(\frac{X}{\sigma_X}+\frac{Y}{\sigma_Y}\right)
=2+2\rho(X,Y)
$$

Therefore,

$$
\rho(X,Y)\geq-1
$$

Combining both results:

$$
-1\leq\rho(X,Y)\leq1
$$

## Interpretation of Correlation

| Correlation | Interpretation |
|---|---|
| $\rho=1$ | Perfect positive linear relationship |
| $\rho>0$ | Positive correlation |
| $\rho=0$ | Uncorrelated |
| $\rho<0$ | Negative correlation |
| $\rho=-1$ | Perfect negative linear relationship |

- Positive: $Y$ tends to increase as $X$ increases.
- Negative: $Y$ tends to decrease as $X$ increases.
- The closer $\rho$ is to $\pm1$, the stronger the linear relationship.
- Zero correlation does not necessarily mean no relationship.

## Perfect Correlation

Recall that

$$
\operatorname{Var}(Z)=0
\Rightarrow P(Z=E[Z])=1
$$

### Perfect Positive Correlation

If $\rho(X,Y)=1$, then

$$
\operatorname{Var}
\left(\frac{X}{\sigma_X}-\frac{Y}{\sigma_Y}\right)=0
$$

Therefore, with probability 1,

$$
\boxed{
Y=\mu_Y+\frac{\sigma_Y}{\sigma_X}(X-\mu_X)
}
$$

### Perfect Negative Correlation

If $\rho(X,Y)=-1$, then, with probability 1,

$$
\boxed{
Y=\mu_Y-\frac{\sigma_Y}{\sigma_X}(X-\mu_X)
}
$$

When $\rho=\pm1$, all realizations lie on a straight line.

## Correlation and Independence

If $X$ and $Y$ are independent,

$$
\operatorname{Cov}(X,Y)=0
\Rightarrow\rho(X,Y)=0
$$

> [!important]
> Independence implies zero correlation, but zero
> correlation does not generally imply independence.
>
> For jointly Gaussian random variables:
>
> $$
> \rho=0\iff X,Y\text{ are independent}
> $$

## Example 32.1: Bivariate Gaussian

For jointly Gaussian random variables with zero means
and unit variances:

$$
\boldsymbol{\mu}=
\begin{bmatrix}0\\0\end{bmatrix}
$$

$$
\Sigma=
\begin{bmatrix}
1&\rho\\
\rho&1
\end{bmatrix}
$$

As $\rho$ approaches $\pm1$, the scatter plot
becomes increasingly concentrated around a straight line.

MATLAB simulation:

~~~matlab
s = 0.5;
cm = [1 s; s 1];
mu = [0 0];
x = mvnrnd(mu, cm, 1000);
plot(x(:,1), x(:,2), 'x')
~~~

## Exam Tips

- Correlation = covariance / product of standard deviations.
- Use standard deviations, not variances, in the denominator.
- $-1\leq\rho\leq1$.
- $\rho=0$ means uncorrelated, not necessarily independent.
- $\rho=\pm1$ means a perfect linear relationship.
- Correlation measures linear relationships, not nonlinear ones.
- If given correlation, substitute
  $\operatorname{Cov}(X,Y)=\rho\sigma_X\sigma_Y$
  into the variance of sums formula.

$$
\operatorname{Var}(X+Y)
=\sigma_X^2+\sigma_Y^2+2\rho\sigma_X\sigma_Y
$$
