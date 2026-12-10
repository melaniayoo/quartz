---
title: Moment Generating Functions
---

## Moment Generating Function (MGF)

The moment generating function of a random variable $X$ is

$$
\boxed{M_X(t)=E[e^{tX}]}
$$

### Discrete Case

$$
M_X(t)=\sum_x e^{tx}p_X(x)
$$

### Continuous Case

$$
M_X(t)=\int_{-\infty}^{\infty}e^{tx}f_X(x)\,dx
$$

Related concept: characteristic function.

$$
\phi_X(t)=E[e^{itX}],\qquad i=\sqrt{-1}
$$

## Finding Moments Using MGF

Differentiating with respect to $t$:

$$
M_X'(t)=E[Xe^{tX}]
$$

$$
M_X''(t)=E[X^2e^{tX}]
$$

More generally,

$$
M_X^{(n)}(t)=E[X^ne^{tX}]
$$

Setting $t=0$:

$$
\boxed{E[X^n]=M_X^{(n)}(0)}
$$

Therefore,

$$
\boxed{E[X]=M_X'(0)}
$$

$$
\boxed{E[X^2]=M_X''(0)}
$$

$$
\boxed{
\operatorname{Var}(X)=M_X''(0)-(M_X'(0))^2
}
$$

Also, $M_X(0)=1$.

## Example 36.1: Poisson MGF

Let $X\sim\operatorname{Poisson}(\lambda)$.

$$
M_X(t)=\sum_{n=0}^{\infty}
e^{tn}\frac{\lambda^ne^{-\lambda}}{n!}
$$

$$
=e^{-\lambda}\sum_{n=0}^{\infty}
\frac{(\lambda e^t)^n}{n!}
$$

Using the exponential series:

$$
e^x=\sum_{n=0}^{\infty}\frac{x^n}{n!}
$$

we obtain

$$
\boxed{M_X(t)=e^{\lambda(e^t-1)}}
$$

Differentiating and evaluating at $t=0$:

$$
E[X]=M_X'(0)=\lambda
$$

$$
E[X^2]=M_X''(0)=\lambda^2+\lambda
$$

$$
\boxed{\operatorname{Var}(X)=\lambda}
$$

## Example 36.2: Normal MGF

For a standard normal random variable:

$$
Z\sim\mathcal{N}(0,1)
$$

Using completing the square:

$$
M_Z(t)=\frac1{\sqrt{2\pi}}
\int_{-\infty}^{\infty}e^{tz-z^2/2}\,dz
$$

$$
=e^{t^2/2}
\int_{-\infty}^{\infty}
\frac1{\sqrt{2\pi}}e^{-(z-t)^2/2}\,dz
$$

Since the integral equals 1:

$$
\boxed{M_Z(t)=e^{t^2/2}}
$$

For $X\sim\mathcal{N}(\mu,\sigma^2)$:

$$
X=\mu+\sigma Z
$$

$$
M_X(t)=e^{\mu t}M_Z(\sigma t)
$$

Therefore,

$$
\boxed{
M_X(t)=e^{\mu t+\frac12\sigma^2t^2}
}
$$

Using derivatives:

$$
E[X]=\mu
$$

$$
E[X^2]=\mu^2+\sigma^2
$$

$$
\boxed{\operatorname{Var}(X)=\sigma^2}
$$

## MGF of Sums of Independent Random Variables

If $X$ and $Y$ are independent:

$$
M_{X+Y}(t)=E[e^{t(X+Y)}]
$$

$$
=E[e^{tX}]E[e^{tY}]
$$

$$
\boxed{M_{X+Y}(t)=M_X(t)M_Y(t)}
$$

More generally, for mutually independent variables:

$$
\boxed{
M_{\sum_{i=1}^nX_i}(t)=\prod_{i=1}^nM_{X_i}(t)
}
$$

For iid random variables:

$$
M_{\sum_{i=1}^nX_i}(t)=[M_X(t)]^n
$$

> [!important]
> The MGF uniquely determines the distribution,
> provided it exists in a neighborhood of $t=0$.
> Therefore, MGFs can identify the distribution of sums
> without calculating convolution.

## Example 36.3: Sum of Poisson Variables

Let $X\sim\operatorname{Poisson}(\lambda_1)$
and $Y\sim\operatorname{Poisson}(\lambda_2)$
be independent.

$$
M_{X+Y}(t)
=e^{\lambda_1(e^t-1)}e^{\lambda_2(e^t-1)}
$$

$$
=e^{(\lambda_1+\lambda_2)(e^t-1)}
$$

Recognize the Poisson MGF:

$$
\boxed{
X+Y\sim\operatorname{Poisson}(\lambda_1+\lambda_2)
}
$$

## Example 36.4: Sum of Normal Variables

Let independent random variables satisfy

$$
X\sim\mathcal{N}(\mu_X,\sigma_X^2)
$$

$$
Y\sim\mathcal{N}(\mu_Y,\sigma_Y^2)
$$

Multiplying their MGFs:

$$
M_{X+Y}(t)
=\exp\left[
(\mu_X+\mu_Y)t
+\frac{\sigma_X^2+\sigma_Y^2}{2}t^2
\right]
$$

Therefore,

$$
\boxed{
X+Y\sim\mathcal{N}
(\mu_X+\mu_Y,\sigma_X^2+\sigma_Y^2)
}
$$

## MGF Summary

| Distribution | MGF |
|---|---|
| Poisson | $e^{\lambda(e^t-1)}$ |
| Standard normal | $e^{t^2/2}$ |
| Normal | $e^{\mu t+\sigma^2t^2/2}$ |

## Key Formulas

| Quantity | Formula |
|---|---|
| MGF | $M_X(t)=E[e^{tX}]$ |
| Mean | $M_X'(0)$ |
| Second moment | $M_X''(0)$ |
| nth moment | $M_X^{(n)}(0)$ |
| Variance | $M_X''(0)-(M_X'(0))^2$ |
| Linear transformation | $e^{bt}M_X(at)$ |
| Independent sum | $M_X(t)M_Y(t)$ |
| Sum of n iid RVs | $[M_X(t)]^n$ |

## Exam Tips

- Find MGF: calculate $E[e^{tX}]$.
- Discrete: sum. Continuous: integrate.
- First derivative at zero: mean.
- Second derivative at zero: second moment.
- Second moment is not the variance.
- Differentiate first, then substitute $t=0$.
- Sum of independent RVs: multiply MGFs.
- Identify the resulting distribution by matching its MGF.
- Normal MGF derivation: complete the square.
- Poisson MGF derivation: use the exponential series.
- Sum of independent Poisson RVs: add rate parameters.
- Sum of independent normal RVs: add means and variances.