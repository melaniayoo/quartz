---
title: Distribution of Function of Random Variable
---

## Transformation of Random Variables

Given a continuous random variable $X$ and $Y=g(X)$,
we want to find the PDF of $Y$.

### CDF Method

1. Determine the range (support) of $Y$.
2. Find the CDF:

$$
F_Y(y)=P(Y\leq y)=P(g(X)\leq y)
$$

3. Rewrite the inequality in terms of $X$.
4. Differentiate:

$$
\boxed{f_Y(y)=\frac{d}{dy}F_Y(y)}
$$

## Example 1: Square Root Transformation

Let $X\sim U(0,1)$ and $Y=\sqrt{X}$.

Since $0\leq Y\leq1$,

$$
F_Y(y)=P(\sqrt{X}\leq y)
=P(X\leq y^2)=F_X(y^2)
$$

Therefore,

$$
F_Y(y)=
\begin{cases}
0, & y<0\\
y^2, & 0\leq y\leq1\\
1, & y>1
\end{cases}
$$

Differentiating:

$$
f_Y(y)=
\begin{cases}
2y, & 0<y<1\\
0, & \text{otherwise}
\end{cases}
$$

## Example 2: Square Transformation

Let $Y=X^2$.

For $y\geq0$,

$$
F_Y(y)=P(X^2\leq y)
$$

$$
=P(-\sqrt{y}\leq X\leq\sqrt{y})
$$

$$
=F_X(\sqrt{y})-F_X(-\sqrt{y})
$$

Using the chain rule:

$$
\boxed{
f_Y(y)=
\frac{f_X(\sqrt{y})+f_X(-\sqrt{y})}
{2\sqrt{y}}
}
$$

for $y>0$, and zero for $y<0$.

> [!important]
> Squaring is not strictly monotonic over all real
> numbers. Both $x=\sqrt{y}$ and $x=-\sqrt{y}$
> must be considered.

## Example 3: Linear Transformation

Let $Y=aX+b$, where $a\neq0$.

### If $a>0$

$$
F_Y(y)=F_X\left(\frac{y-b}{a}\right)
$$

### If $a<0$

The inequality reverses:

$$
F_Y(y)=1-F_X\left(\frac{y-b}{a}\right)
$$

Combining both cases:

$$
\boxed{
f_Y(y)=\frac{1}{|a|}
f_X\left(\frac{y-b}{a}\right)
}
$$

## General Transformation Formula

If $Y=g(X)$ and $g$ is strictly increasing or
strictly decreasing with a differentiable inverse:

$$
\boxed{
f_Y(y)=f_X(g^{-1}(y))
\left|\frac{d}{dy}g^{-1}(y)\right|
}
$$

Equivalently, solve $y=g(x)$ for $x$:

$$
\boxed{
f_Y(y)=f_X(x)\left|\frac{dx}{dy}\right|
}
$$

The PDF is zero outside the support of $Y$.

## Exam Tips

- Always determine the support of $Y$ first.
- Strictly increasing or decreasing function:
  use the inverse transformation formula.
- Non-monotonic function (e.g. $X^2$):
  use the CDF method.
- Dividing by a negative number reverses inequalities.
- Remember the chain rule when differentiating a CDF.
- Use absolute values in the inverse derivative
  because a PDF cannot be negative.
- Below the minimum possible value: $F_Y(y)=0$.
- Above the maximum possible value: $F_Y(y)=1$.

## Related Notes

- [[Continuous Random Variables]]
- [[Uniform Random Variable]]
- [[Exponential Random Variable]]