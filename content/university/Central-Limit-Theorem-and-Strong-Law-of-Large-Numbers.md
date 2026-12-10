---
title: Central Limit Theorem and Strong Law of Large Numbers
---

## Central Limit Theorem (CLT)

Let $X_1,\ldots,X_n$ be iid random variables with
mean $\mu$ and finite variance $\sigma^2>0$.

Define the sample mean:

$$
\bar X=\frac1n\sum_{i=1}^n X_i
$$

Recall:

$$
E[\bar X]=\mu,\qquad
\operatorname{Var}(\bar X)=\frac{\sigma^2}{n}
$$

By the CLT, as $n\to\infty$:

$$
\boxed{
Z_n=\frac{\bar X-\mu}{\sigma/\sqrt n}
\xrightarrow{d}\mathcal{N}(0,1)
}
$$

Equivalently, using the sum:

$$
\boxed{
Z_n=\frac{\sum_{i=1}^nX_i-n\mu}{\sigma\sqrt n}
}
$$

For sufficiently large $n$:

$$
P(Z_n\leq a)\approx\Phi(a)
$$

### Normal Approximations

Sample mean:

$$
\boxed{
\bar X\approx\mathcal{N}
\left(\mu,\frac{\sigma^2}{n}\right)
}
$$

Sum:

$$
\boxed{
\sum_{i=1}^nX_i
\approx\mathcal{N}(n\mu,n\sigma^2)
}
$$

> [!important]
> The original random variables do not need to be
> normally distributed for the CLT to apply.
> However, the approximation requires sufficiently
> large $n$.

## Example 39.1: Required Sample Size

An astronomer takes iid measurements with
mean $\mu$ and variance $\sigma^2=4$.

Find the number of measurements needed so that

$$
P(|\bar X-\mu|\leq0.5)\geq0.95
$$

### Method 1: CLT

Since $\sigma=2$:

$$
P(|\bar X-\mu|\leq0.5)
=P(-0.5\leq\bar X-\mu\leq0.5)
$$

Standardize:

$$
=P\left(
-\frac{\sqrt n}{4}\leq Z_n
\leq\frac{\sqrt n}{4}
\right)
$$

Using the CLT and normal symmetry:

$$
\approx2\Phi\left(\frac{\sqrt n}{4}\right)-1
$$

Require:

$$
2\Phi\left(\frac{\sqrt n}{4}\right)-1
\geq0.95
$$

$$
\Phi\left(\frac{\sqrt n}{4}\right)\geq0.975
$$

From the standard normal table:

$$
\frac{\sqrt n}{4}\geq1.96
$$

$$
n\geq(4\times1.96)^2=61.4656
$$

Round up:

$$
\boxed{n=62}
$$

This result is approximate.

### Method 2: Chebyshev's Inequality

$$
P(|\bar X-\mu|\geq0.5)
\leq\frac{\sigma^2/n}{0.5^2}
=\frac{16}{n}
$$

To ensure at least 95% probability:

$$
\frac{16}{n}\leq0.05
$$

$$
\boxed{n\geq320}
$$

### CLT vs. Chebyshev

| Method | Required sample size | Result |
|---|---|---|
| CLT | 62 | Approximation |
| Chebyshev | 320 | Guaranteed bound |

Chebyshev is more conservative but does not
require a normal approximation.

## Confidence Interval: Known Variance

For confidence level $1-\alpha$:

$$
P\left(
-z_{\alpha/2}
\leq\frac{\bar X-\mu}{\sigma/\sqrt n}
\leq z_{\alpha/2}
\right)\approx1-\alpha
$$

Therefore, the confidence interval for $\mu$ is

$$
\boxed{
\bar X\pm z_{\alpha/2}\frac{\sigma}{\sqrt n}
}
$$

Common critical values:

| Confidence Level | $\alpha$ | $z_{\alpha/2}$ |
|---|---|---|
| 90% | 0.10 | 1.645 |
| 95% | 0.05 | 1.960 |
| 99% | 0.01 | 2.576 |

For a desired margin of error $\epsilon$:

$$
\boxed{
n\geq
\left(\frac{z_{\alpha/2}\sigma}{\epsilon}\right)^2
}
$$

Always round the required sample size up.

## Unknown Variance: Student-t Distribution

If population variance $\sigma^2$ is unknown,
use the sample variance:

$$
S^2=\frac1{n-1}\sum_{i=1}^n(X_i-\bar X)^2
$$

Define the t-statistic:

$$
\boxed{
T_n=\frac{\bar X-\mu}{S/\sqrt n}
}
$$

If $X_i$ are iid Gaussian, then

$$
\boxed{T_n\sim t_{n-1}}
$$

Degrees of freedom:

$$
df=n-1
$$

Properties of Student-t distribution:

- Symmetric around zero.
- Heavier tails than the standard normal distribution.
- Depends on degrees of freedom.
- Approaches $\mathcal{N}(0,1)$ as $n\to\infty$.

### Confidence Interval

Define $t_\alpha$ such that

$$
P(T_n\geq t_\alpha)=\alpha
$$

Then

$$
P(-t_{\alpha/2}<T_n<t_{\alpha/2})=1-\alpha
$$

Therefore, the confidence interval for $\mu$ is

$$
\boxed{
\bar X\pm t_{\alpha/2}\frac{S}{\sqrt n}
}
$$

The interval width is random because it depends on $S$.

### 95% Confidence Critical Values

| Sample size $n$ | $t_{\alpha/2}$ |
|---|---|
| 16 | 2.131 |
| 30 | 2.045 |
| 40 | 2.023 |
| 61 | 2.000 |
| 120 | 1.980 |
| 1000 | 1.962 |
| $\infty$ | 1.960 |

## Large Sample Confidence Interval

For sufficiently large $n$, even if the original
distribution is not Gaussian and $\sigma$ is unknown,
use the approximation:

$$
\boxed{
\bar X\pm z_{\alpha/2}\frac{S}{\sqrt n}
}
$$

## Strong Law of Large Numbers (SLLN)

Let $X_1,X_2,\ldots$ be iid random variables
with finite common mean $\mu$.

Then

$$
\boxed{
P\left(
\lim_{n\to\infty}
\frac{X_1+\cdots+X_n}{n}=\mu
\right)=1
}
$$

The sample mean converges to the true mean
almost surely.

## WLLN vs. SLLN vs. CLT

### Weak Law of Large Numbers

$$
P(|\bar X_n-\mu|\geq\epsilon)\to0
$$

Convergence in probability.

### Strong Law of Large Numbers

$$
P\left(\lim_{n\to\infty}\bar X_n=\mu\right)=1
$$

Almost sure convergence.

### Central Limit Theorem

$$
\frac{\bar X_n-\mu}{\sigma/\sqrt n}
\xrightarrow{d}\mathcal{N}(0,1)
$$

Convergence in distribution.

| Theorem | Main Purpose |
|---|---|
| WLLN | Sample mean becomes close to true mean |
| SLLN | Sample mean converges almost surely |
| CLT | Approximates the distribution of sums and means |

## Exam Tips

- Sum: standardize using $\sigma\sqrt n$.
- Sample mean: standardize using $\sigma/\sqrt n$.
- CLT provides approximate probabilities.
- Chebyshev provides guaranteed probability bounds.
- 95% confidence: $\alpha=0.05$, $\alpha/2=0.025$.
- Known $\sigma$: use standard normal critical value.
- Unknown $\sigma$ with Gaussian samples: use Student-t.
- Unknown $\sigma$ with sufficiently large samples:
  use $S$ and the normal approximation.
- Student-t degrees of freedom: $n-1$.
- Always round required sample size up.
- LLN describes convergence of the sample mean.
- CLT describes the distribution of its standardized error.