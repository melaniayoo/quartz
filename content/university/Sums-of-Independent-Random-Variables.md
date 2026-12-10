---
title: Sums of Independent Random Variables
---

## Sum of Independent Random Variables

Let $Z=X+Y$, where $X$ and $Y$ are independent.

### Continuous Case: Convolution

Using independence:

$$
f_{XY}(x,y)=f_X(x)f_Y(y)
$$

The CDF of $Z$ is

$$
F_Z(z)=P(X+Y\leq z)
$$

$$
=\int_{-\infty}^{\infty}f_Y(y)F_X(z-y)\,dy
$$

Differentiating gives the convolution formula:

$$
\boxed{
f_Z(z)=\int_{-\infty}^{\infty}
f_X(z-y)f_Y(y)\,dy
}
$$

Equivalently,

$$
f_Z(z)=\int_{-\infty}^{\infty}
f_X(x)f_Y(z-x)\,dx
$$

### Discrete Case: Convolution

$$
\boxed{
p_Z(n)=\sum_{k=-\infty}^{\infty}
p_X(k)p_Y(n-k)
}
$$

> [!tip]
> Sum of independent random variables:
> - Continuous: convolution integral.
> - Discrete: convolution sum.

## Example 26.1: Sum of Uniform Random Variables

Let $X,Y\sim U(0,1)$ be independent.

$$
Z=X+Y,\qquad 0\leq Z\leq2
$$

Using convolution, the overlapping interval is

$$
\max(0,z-1)\leq y\leq\min(1,z)
$$

Therefore,

$$
f_Z(z)=
\begin{cases}
\displaystyle\int_0^z 1\,dy, & 0\leq z\leq1\\
\displaystyle\int_{z-1}^{1}1\,dy, & 1<z\leq2\\
0, & \text{otherwise}
\end{cases}
$$

$$
\boxed{
f_Z(z)=
\begin{cases}
z, & 0\leq z\leq1\\
2-z, & 1<z\leq2\\
0, & \text{otherwise}
\end{cases}
}
$$

The resulting PDF is triangular, not uniform.

## Sum of Normal Random Variables

Let independent random variables satisfy

$$
X_i\sim\mathcal{N}(\mu_i,\sigma_i^2)
$$

Then

$$
Z=\sum_{i=1}^{n}X_i
$$

is also normally distributed:

$$
\boxed{
Z\sim\mathcal{N}
\left(\sum_{i=1}^{n}\mu_i,
\sum_{i=1}^{n}\sigma_i^2\right)
}
$$

- Means add: $\mu_Z=\sum_i\mu_i$
- Variances add: $\sigma_Z^2=\sum_i\sigma_i^2$
- Standard deviation: $\sigma_Z=\sqrt{\sum_i\sigma_i^2}$

## IID Random Variables

IID = Independent and Identically Distributed.

- Independent: variables do not affect each other's distribution.
- Identically distributed: all variables follow the same distribution.

## Lognormal Distribution

$Y$ is lognormally distributed if

$$
\ln Y\sim\mathcal{N}(\mu,\sigma^2)
$$

Equivalently,

$$
Y=e^X,\qquad X\sim\mathcal{N}(\mu,\sigma^2)
$$

Taking logarithms converts products into sums.

$$
\ln(XY)=\ln X+\ln Y
$$

## Example 26.2: Investment Value

Suppose weekly growth ratios

$$
\frac{S(n)}{S(n-1)}
$$

are iid lognormal random variables.

Let

$$
U_i=\ln\frac{S(i)}{S(i-1)}
\sim\mathcal{N}(\mu,\sigma^2)
$$

### a) Value increases in both weeks

$$
P(U_1>0,U_2>0)
=P(U_1>0)P(U_2>0)
$$

$$
\boxed{
P=\left[1-\Phi\left(-\frac{\mu}{\sigma}\right)\right]^2
}
$$

### b) Value increases overall after two weeks

$$
P(S(2)>S(0))=P(U_1+U_2>0)
$$

Since

$$
U_1+U_2\sim\mathcal{N}(2\mu,2\sigma^2)
$$

$$
\boxed{
P=1-\Phi\left(-\frac{2\mu}{\sqrt{2\sigma^2}}\right)
}
$$

> [!important]
> Increasing every week is different from increasing
> overall. An overall increase can occur even if
> the value decreases during one week.

## Example 26.3: Sum of Poisson Random Variables

Let independent random variables satisfy

$$
X\sim\operatorname{Poisson}(\lambda_1)
$$

$$
Y\sim\operatorname{Poisson}(\lambda_2)
$$

For $Z=X+Y$, use discrete convolution:

$$
P(Z=n)=\sum_{k=0}^{n}P(X=k)P(Y=n-k)
$$

Substituting the Poisson PMFs:

$$
P(Z=n)=\frac{e^{-(\lambda_1+\lambda_2)}}{n!}
\sum_{k=0}^{n}
\binom nk\lambda_1^k\lambda_2^{n-k}
$$

Using the binomial theorem:

$$
P(Z=n)=
\frac{e^{-(\lambda_1+\lambda_2)}
(\lambda_1+\lambda_2)^n}{n!}
$$

Therefore,

$$
\boxed{
X+Y\sim\operatorname{Poisson}(\lambda_1+\lambda_2)
}
$$

## Exam Tips

- Sum of independent continuous RVs: convolution integral.
- Sum of independent discrete RVs: convolution sum.
- Sum of independent normal RVs: add means and variances.
- Sum of independent Poisson RVs: add rate parameters.
- Do not add standard deviations directly.
- Lognormal products: take logarithms to obtain normal sums.
- Determine the support before setting convolution bounds.
- Check independence before using convolution of marginals.
