---
title: Bivariate Normal Distribution
---

## Bivariate Normal Distribution

Two random variables $X$ and $Y$ are jointly Gaussian
(bivariate normal) with parameters:

- Means: $\mu_X,\mu_Y$
- Standard deviations: $\sigma_X,\sigma_Y>0$
- Correlation coefficient: $-1<\rho<1$

### Joint PDF

$$
f_{XY}(x,y)=
\frac{1}{2\pi\sigma_X\sigma_Y\sqrt{1-\rho^2}}
\exp\left[
-\frac{1}{2(1-\rho^2)}
\left(
\frac{(x-\mu_X)^2}{\sigma_X^2}
+\frac{(y-\mu_Y)^2}{\sigma_Y^2}
-\frac{2\rho(x-\mu_X)(y-\mu_Y)}
{\sigma_X\sigma_Y}
\right)
\right]
$$

## Matrix Representation

$$
\begin{bmatrix}X\\Y\end{bmatrix}
\sim\mathcal{N}(\boldsymbol{\mu},\Sigma)
$$

Mean vector:

$$
\boldsymbol{\mu}=
\begin{bmatrix}
\mu_X\\
\mu_Y
\end{bmatrix}
$$

Covariance matrix:

$$
\Sigma=
\begin{bmatrix}
\sigma_X^2 & \rho\sigma_X\sigma_Y\\
\rho\sigma_X\sigma_Y & \sigma_Y^2
\end{bmatrix}
$$

- Diagonal entries: variances.
- Off-diagonal entries: covariance.
- $\Sigma$ is symmetric and positive definite.

$$
\operatorname{Cov}(X,Y)=\rho\sigma_X\sigma_Y
$$

$$
\rho=\frac{\operatorname{Cov}(X,Y)}
{\sigma_X\sigma_Y}
$$

The joint PDF in matrix form is

$$
f_{XY}(x,y)=
\frac{1}{2\pi\sqrt{\det(\Sigma)}}
\exp\left[
-\frac12
(\mathbf{x}-\boldsymbol{\mu})^T
\Sigma^{-1}
(\mathbf{x}-\boldsymbol{\mu})
\right]
$$

## Marginal Distributions

The marginal distributions of jointly Gaussian
random variables are also Gaussian.

$$
\boxed{X\sim\mathcal{N}(\mu_X,\sigma_X^2)}
$$

$$
\boxed{Y\sim\mathcal{N}(\mu_Y,\sigma_Y^2)}
$$

The means and variances can be read directly
from the mean vector and covariance matrix.

## Conditional Distribution

Starting from

$$
f_{X\mid Y}(x\mid y)
=\frac{f_{XY}(x,y)}{f_Y(y)}
$$

The conditional distribution is also Gaussian:

$$
\boxed{
X\mid Y=y\sim\mathcal{N}
\left(
\mu_X+\rho\frac{\sigma_X}{\sigma_Y}(y-\mu_Y),
\sigma_X^2(1-\rho^2)
\right)
}
$$

### Conditional Mean

$$
\boxed{
E[X\mid Y=y]
=\mu_X+\rho\frac{\sigma_X}{\sigma_Y}(y-\mu_Y)
}
$$

### Conditional Variance

$$
\boxed{
\operatorname{Var}(X\mid Y=y)
=\sigma_X^2(1-\rho^2)
}
$$

Equivalently, using covariance directly:

$$
E[X\mid Y=y]
=\mu_X+
\frac{\operatorname{Cov}(X,Y)}
{\operatorname{Var}(Y)}
(y-\mu_Y)
$$

$$
\operatorname{Var}(X\mid Y=y)
=\sigma_X^2-
\frac{\operatorname{Cov}(X,Y)^2}{\sigma_Y^2}
$$

> [!tip]
> The conditional mean depends on the observed
> value $y$, but the conditional variance does not.

## Independence and Correlation

If $X$ and $Y$ are jointly Gaussian:

$$
\boxed{
X,Y\text{ independent}\iff\rho=0
}
$$

When $\rho=0$:

$$
f_{XY}(x,y)=f_X(x)f_Y(y)
$$

$$
f_{X\mid Y}(x\mid y)=f_X(x)
$$

> [!important]
> Zero correlation implies independence for jointly
> Gaussian random variables, but not necessarily
> for general random variables.

## Exam Tips

- Read marginal means from $\boldsymbol{\mu}$.
- Read marginal variances from the diagonal of $\Sigma$.
- Read covariance from the off-diagonal entries.
- Conditional distributions remain Gaussian.
- Conditional standard deviation is
  $\sigma_X\sqrt{1-\rho^2}$.
- When standardizing, divide by standard deviation,
  not variance.
- To find $Y\mid X=x$, interchange $X$ and $Y$
  in the conditional distribution formulas.

