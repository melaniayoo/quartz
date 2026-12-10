---
title: Covariance and Variance of Sums
---

## Expectation and Independence

If $X$ and $Y$ are independent, then:

$$
\boxed{E[g(X)h(Y)]=E[g(X)]E[h(Y)]}
$$

Also, $g(X)$ and $h(Y)$ are independent.

In particular,

$$
E[XY]=E[X]E[Y]
$$

## Covariance

Covariance measures the linear relationship between
two random variables.

### Definition

$$
\operatorname{Cov}(X,Y)
=E[(X-E[X])(Y-E[Y])]
$$

### Computational Formula

$$
\boxed{
\operatorname{Cov}(X,Y)=E[XY]-E[X]E[Y]
}
$$

If $X$ and $Y$ are independent:

$$
E[XY]=E[X]E[Y]
$$

Therefore,

$$
\operatorname{Cov}(X,Y)=0
$$

> [!important]
> Independence implies zero covariance.
> However, zero covariance does not generally
> imply independence.

### Example 31.1: Uncorrelated but Dependent

Let

$$
P(X=-1)=P(X=0)=P(X=1)=\frac13
$$

and

$$
Y=
\begin{cases}
1, & X=0\\
0, & X\neq0
\end{cases}
$$

$X$ and $Y$ are dependent because $Y$ is determined by $X$.

However, $XY=0$ and $E[X]=0$.

$$
\operatorname{Cov}(X,Y)
=E[XY]-E[X]E[Y]=0
$$

## Properties of Covariance

### Symmetry

$$
\operatorname{Cov}(X,Y)=\operatorname{Cov}(Y,X)
$$

### Covariance with Itself

$$
\boxed{\operatorname{Cov}(X,X)=\operatorname{Var}(X)}
$$

### Scaling

$$
\operatorname{Cov}(aX,bY)
=ab\operatorname{Cov}(X,Y)
$$

### Covariance of Sums

$$
\boxed{
\operatorname{Cov}
\left(\sum_{i=1}^n X_i,\sum_{j=1}^m Y_j\right)
=\sum_{i=1}^n\sum_{j=1}^m
\operatorname{Cov}(X_i,Y_j)
}
$$

## Variance of Sums

For two random variables:

$$
\boxed{
\operatorname{Var}(X+Y)
=\operatorname{Var}(X)+\operatorname{Var}(Y)
+2\operatorname{Cov}(X,Y)
}
$$

More generally,

$$
\boxed{
\operatorname{Var}(aX+bY)
=a^2\operatorname{Var}(X)
+b^2\operatorname{Var}(Y)
+2ab\operatorname{Cov}(X,Y)
}
$$

For multiple random variables:

$$
\boxed{
\operatorname{Var}\left(\sum_{i=1}^n X_i\right)
=\sum_{i=1}^n\operatorname{Var}(X_i)
+2\sum_{i<j}\operatorname{Cov}(X_i,X_j)
}
$$

If the variables are pairwise independent or
uncorrelated, the covariance terms disappear:

$$
\boxed{
\operatorname{Var}\left(\sum_{i=1}^n X_i\right)
=\sum_{i=1}^n\operatorname{Var}(X_i)
}
$$

## Example 31.2: Binomial Variance

Let $X\sim\operatorname{Binomial}(n,p)$.

Represent $X$ as a sum of iid Bernoulli variables:

$$
X=X_1+\cdots+X_n
$$

Since $\operatorname{Var}(X_i)=p(1-p)$,

$$
\operatorname{Var}(X)
=\sum_{i=1}^n\operatorname{Var}(X_i)
$$

$$
\boxed{\operatorname{Var}(X)=np(1-p)}
$$

## Example 31.3: Sample Mean and Sample Variance

Let $X_1,\ldots,X_n$ be iid with mean $\mu$
and variance $\sigma^2$, where $n\geq2$.

### Sample Mean

$$
\bar X=\frac1n\sum_{i=1}^n X_i
$$

$$
E[\bar X]=\mu
$$

Using independence:

$$
\operatorname{Var}(\bar X)
=\frac1{n^2}\sum_{i=1}^n\operatorname{Var}(X_i)
$$

$$
\boxed{\operatorname{Var}(\bar X)=\frac{\sigma^2}{n}}
$$

### Sample Variance

$$
\boxed{
S^2=\frac1{n-1}\sum_{i=1}^n(X_i-\bar X)^2
}
$$

Useful algebraic identity:

$$
(n-1)S^2
=\sum_{i=1}^n(X_i-\mu)^2-n(\bar X-\mu)^2
$$

Taking expectations:

$$
(n-1)E[S^2]
=n\sigma^2-n\frac{\sigma^2}{n}
$$

$$
=(n-1)\sigma^2
$$

Therefore,

$$
\boxed{E[S^2]=\sigma^2}
$$

Both $\bar X$ and $S^2$ are unbiased estimators
of $\mu$ and $\sigma^2$, respectively.

## Example 31.4: Covariance of Deviation and Sample Mean

The $i$th deviation is $X_i-\bar X$.

$$
\operatorname{Cov}(X_i-\bar X,\bar X)
=\operatorname{Cov}(X_i,\bar X)
-\operatorname{Var}(\bar X)
$$

Using independence:

$$
\operatorname{Cov}(X_i,\bar X)
=\frac1n\sum_{j=1}^n\operatorname{Cov}(X_i,X_j)
=\frac{\sigma^2}{n}
$$

Therefore,

$$
\operatorname{Cov}(X_i-\bar X,\bar X)
=\frac{\sigma^2}{n}-\frac{\sigma^2}{n}
$$

$$
\boxed{\operatorname{Cov}(X_i-\bar X,\bar X)=0}
$$

The sample mean and each deviation are uncorrelated.

## Exam Tips

- Covariance: $E[XY]-E[X]E[Y]$.
- Independence implies zero covariance, not vice versa.
- Expectation of sums does not require independence.
- Variance of sums requires covariance terms unless
  the variables are uncorrelated.
- Constants are squared in variance:
  $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$.
- Constants are not squared in covariance:
  $\operatorname{Cov}(aX,bY)=ab\operatorname{Cov}(X,Y)$.
- Sample mean variance: $\sigma^2/n$.
- Sample mean standard deviation: $\sigma/\sqrt n$.
- Sample variance uses $n-1$, not $n$, to be unbiased.
- For jointly Gaussian variables only, zero covariance
  implies independence.
