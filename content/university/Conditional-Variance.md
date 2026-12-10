---
title: Conditional Variance
---

## Conditional Variance

Similar to ordinary variance:

$$
\operatorname{Var}(X)=E[X^2]-(E[X])^2
$$

The conditional variance is defined as

$$
\boxed{
\operatorname{Var}(X\mid Y)
=E[X^2\mid Y]-(E[X\mid Y])^2
}
$$

Both $E[X\mid Y]$ and $\operatorname{Var}(X\mid Y)$
are functions of the random variable $Y$.

## Law of Total Variance

Also called the **conditional variance formula**.

$$
\boxed{
\operatorname{Var}(X)
=E[\operatorname{Var}(X\mid Y)]
+\operatorname{Var}(E[X\mid Y])
}
$$

Interpretation:

- $E[\operatorname{Var}(X\mid Y)]$: average variance within each conditional distribution.
- $\operatorname{Var}(E[X\mid Y])$: variance between the conditional means.

### Proof

From the definition of conditional variance:

$$
E[\operatorname{Var}(X\mid Y)]
=E[X^2]-E[(E[X\mid Y])^2]
$$

Using the law of total expectation:

$$
E[E[X\mid Y]]=E[X]
$$

Therefore,

$$
\operatorname{Var}(E[X\mid Y])
=E[(E[X\mid Y])^2]-(E[X])^2
$$

Adding the two expressions:

$$
E[\operatorname{Var}(X\mid Y)]
+\operatorname{Var}(E[X\mid Y])
$$

$$
=E[X^2]-(E[X])^2
=\operatorname{Var}(X)
$$

## Example 35.1: Variance of a Random Sum

Let

$$
S=\sum_{i=1}^{N}X_i
$$

where $X_i$ are iid, and $N$ is a non-negative
integer random variable independent of the $X_i$.

Let

$$
\mu=E[X_1],\qquad
\sigma^2=\operatorname{Var}(X_1)
$$

### Step 1: Conditional Expectation

Condition on $N=n$:

$$
E[S\mid N=n]
=E\left[\sum_{i=1}^nX_i\right]
=n\mu
$$

Therefore,

$$
\boxed{E[S\mid N]=N\mu}
$$

### Step 2: Conditional Variance

Since the $X_i$ are independent:

$$
\operatorname{Var}(S\mid N=n)
=\sum_{i=1}^n\operatorname{Var}(X_i)
=n\sigma^2
$$

Therefore,

$$
\boxed{\operatorname{Var}(S\mid N)=N\sigma^2}
$$

### Step 3: Apply the Law of Total Variance

$$
\operatorname{Var}(S)
=E[N\sigma^2]+\operatorname{Var}(N\mu)
$$

Using linearity of expectation and the scaling
property of variance:

$$
=E[N]\sigma^2+\mu^2\operatorname{Var}(N)
$$

Hence,

$$
\boxed{
\operatorname{Var}\left(\sum_{i=1}^{N}X_i\right)
=E[N]\operatorname{Var}(X_1)
+(E[X_1])^2\operatorname{Var}(N)
}
$$

## Random Sum: Summary

For iid $X_i$ and independent $N$,
with finite moments:

$$
\boxed{E[S]=E[N]\mu}
$$

$$
\boxed{
\operatorname{Var}(S)
=E[N]\sigma^2+\operatorname{Var}(N)\mu^2
}
$$

> [!important]
> When $N$ is random, there are two sources of
> variability: the individual random variables
> and the number of summands.

If $N=n$ is fixed, then $\operatorname{Var}(N)=0$:

$$
\operatorname{Var}(S)=n\sigma^2
$$

## Exam Tips

- Conditional variance:
  $E[X^2\mid Y]-(E[X\mid Y])^2$.
- Total variance: expectation of conditional variance
  + variance of conditional expectation.
- Random number of summands: condition on $N$ first.
- Remember $\operatorname{Var}(aX)=a^2\operatorname{Var}(X)$.
- Do not confuse the following two terms:

$$
E[\operatorname{Var}(X\mid Y)]
$$

$$
\operatorname{Var}(E[X\mid Y])
$$

- Both terms are needed to calculate the total variance.
