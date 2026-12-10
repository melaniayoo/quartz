---
title: Multivariate Normal Random Variables
---

## Multivariate Normal Distribution

Let $Z_1,\ldots,Z_n$ be independent standard normal
random variables:

$$
Z_i\sim\mathcal{N}(0,1)
$$

Define:

$$
X_1=a_{11}Z_1+\cdots+a_{1n}Z_n+\mu_1
$$

$$
X_2=a_{21}Z_1+\cdots+a_{2n}Z_n+\mu_2
$$

$$
\vdots
$$

$$
X_m=a_{m1}Z_1+\cdots+a_{mn}Z_n+\mu_m
$$

Then $X_1,\ldots,X_m$ are called **multivariate normal**
or **jointly Gaussian** random variables.

### Vector Representation

$$
\boxed{\mathbf{X}=A\mathbf{Z}+\boldsymbol{\mu}}
$$

where:

- $\mathbf{X}$: $m\times1$ random vector
- $A$: $m\times n$ transformation matrix
- $\mathbf{Z}$: $n\times1$ standard normal vector
- $\boldsymbol{\mu}$: $m\times1$ mean vector

## Affine Transformation

Let $\mathbf{X}$ be multivariate Gaussian:

$$
\mathbf{X}=A\mathbf{Z}+\boldsymbol{\mu}
$$

Let $B$ be a $k\times m$ matrix and
$\boldsymbol{\nu}$ be a constant $k\times1$ vector.

Define

$$
\mathbf{Y}=B\mathbf{X}+\boldsymbol{\nu}
$$

Substituting:

$$
\mathbf{Y}
=B(A\mathbf{Z}+\boldsymbol{\mu})+\boldsymbol{\nu}
$$

$$
=(BA)\mathbf{Z}+(B\boldsymbol{\mu}+\boldsymbol{\nu})
$$

This is another affine transformation of
independent standard normal random variables.

Therefore, $\mathbf{Y}$ is also multivariate Gaussian.

> [!important]
> An affine transformation of a multivariate
> Gaussian remains multivariate Gaussian.

## Marginal Distribution of X_i

Each component is a linear combination of
independent Gaussian random variables:

$$
X_i=\sum_{j=1}^n a_{ij}Z_j+\mu_i
$$

Therefore, each $X_i$ is Gaussian.

### Mean

Since $E[Z_j]=0$:

$$
E[X_i]
=\sum_{j=1}^n a_{ij}E[Z_j]+\mu_i
$$

$$
\boxed{E[X_i]=\mu_i}
$$

### Variance

Since the $Z_j$ are independent:

$$
\operatorname{Var}(X_i)
=\sum_{j=1}^n a_{ij}^2\operatorname{Var}(Z_j)
$$

Since $\operatorname{Var}(Z_j)=1$:

$$
\boxed{
\operatorname{Var}(X_i)=\sum_{j=1}^n a_{ij}^2
}
$$

### Resulting Distribution

$$
\boxed{
X_i\sim\mathcal{N}
\left(\mu_i,\sum_{j=1}^n a_{ij}^2\right)
}
$$

## Example

Let $Z_1,Z_2\sim\mathcal{N}(0,1)$ be independent.

Suppose

$$
X_1=2Z_1+3Z_2+5
$$

Then

$$
E[X_1]=5
$$

$$
\operatorname{Var}(X_1)=2^2+3^2=13
$$

Therefore,

$$
\boxed{X_1\sim\mathcal{N}(5,13)}
$$

## Characterizing Gaussian Distributions

A single Gaussian random variable is uniquely
determined by:

- Mean: $E[X]$
- Variance: $\operatorname{Var}(X)$

Similarly, a multivariate Gaussian distribution
is uniquely determined by:

- All means $E[X_i]$
- All covariances $\operatorname{Cov}(X_i,X_j)$

The variances are already included because

$$
\operatorname{Cov}(X_i,X_i)
=\operatorname{Var}(X_i)
$$

## Key Formulas

| Property | Formula |
|---|---|
| Multivariate Gaussian | $\mathbf{X}=A\mathbf{Z}+\boldsymbol{\mu}$ |
| Standard normal mean | $E[Z_i]=0$ |
| Standard normal variance | $\operatorname{Var}(Z_i)=1$ |
| Marginal mean | $E[X_i]=\mu_i$ |
| Marginal variance | $\operatorname{Var}(X_i)=\sum_j a_{ij}^2$ |
| Affine transformation | $\mathbf{Y}=B\mathbf{X}+\boldsymbol{\nu}$ |

## Exam Tips

- Linear combinations of independent Gaussian
  random variables are Gaussian.
- Affine transformations preserve joint Gaussianity.
- Constants affect the mean but not the variance.
- Square the coefficients when calculating variance.
- Read the mean directly from the constant term.
- The second parameter of $\mathcal{N}(\mu,\sigma^2)$
  is variance, not standard deviation.
- A multivariate Gaussian distribution is uniquely
  determined by its means and covariances.

