---
title: Jointly Distributed Random Variables
---

## Joint CDF

The joint cumulative distribution function describes
the probability involving two random variables.

$$
\boxed{F_{XY}(a,b)=P(X\leq a,Y\leq b)}
$$

## Discrete Case: Joint PMF

$$
\boxed{p_{XY}(x,y)=P(X=x,Y=y)}
$$

Properties:

- $p_{XY}(x,y)\geq0$
- The total probability must equal 1:

$$
\sum_x\sum_y p_{XY}(x,y)=1
$$

Probability over a region $C$:

$$
P((X,Y)\in C)=\sum_{(x,y)\in C}p_{XY}(x,y)
$$

### Marginal PMF

Marginalization obtains the distribution of one
random variable from the joint distribution.

$$
\boxed{p_X(x)=\sum_y p_{XY}(x,y)}
$$

$$
\boxed{p_Y(y)=\sum_x p_{XY}(x,y)}
$$

To find the marginal of $X$, sum over $Y$, and vice versa.

### Example: Drawing Balls

An urn contains 3 red, 4 white, and 5 blue balls.
Three balls are randomly selected without replacement.

- $X=i$: number of red balls.
- $Y=j$: number of white balls.
- $3-i-j$: number of blue balls.

$$
\boxed{
p_{XY}(i,j)=
\frac{\binom{3}{i}\binom{4}{j}
\binom{5}{3-i-j}}{\binom{12}{3}}
}
$$

Valid outcomes satisfy $i,j\geq0$ and $i+j\leq3$,
where $i,j$ are integers.

## Continuous Case: Joint PDF

The joint probability density function satisfies:

$$
f_{XY}(x,y)\geq0
$$

$$
\boxed{
\int_{-\infty}^{\infty}
\int_{-\infty}^{\infty}
f_{XY}(x,y)\,dx\,dy=1
}
$$

Probability over a region $C$:

$$
\boxed{
P((X,Y)\in C)=
\iint_C f_{XY}(x,y)\,dx\,dy
}
$$

For a rectangular region:

$$
P(X\in A,Y\in B)
=\int_B\int_A f_{XY}(x,y)\,dx\,dy
$$

### Joint CDF and PDF Relationship

$$
\boxed{
F_{XY}(a,b)=
\int_{-\infty}^{b}
\int_{-\infty}^{a}
f_{XY}(x,y)\,dx\,dy
}
$$

Taking partial derivatives:

$$
\boxed{
f_{XY}(a,b)=
\frac{\partial^2}{\partial a\partial b}
F_{XY}(a,b)
}
$$

### Marginal PDF

Integrate out the unwanted random variable.

$$
\boxed{
f_X(x)=\int_{-\infty}^{\infty}
f_{XY}(x,y)\,dy
}
$$

$$
\boxed{
f_Y(y)=\int_{-\infty}^{\infty}
f_{XY}(x,y)\,dx
}
$$

## Discrete vs. Continuous

| Property | Discrete | Continuous |
|---|---|---|
| Joint distribution | $p_{XY}(x,y)$ | $f_{XY}(x,y)$ |
| Probability | Double sum | Double integral |
| Marginalization | Sum | Integrate |
| Normalization | $\sum_x\sum_y p_{XY}=1$ | $\iint f_{XY}=1$ |

## Exam Tips

- Unknown constant $c$: normalize the joint distribution to 1.
- Find marginal of $X$: eliminate $Y$.
- Find marginal of $Y$: eliminate $X$.
- Sketch the support before setting integration bounds.
- Split the integral when the boundary changes.
- Joint CDF to PDF: differentiate with respect to both variables.
- Joint PDF to CDF: integrate with respect to both variables.

## Related Notes

- [[Continuous Random Variables]]
- [[Discrete Random Variables]]
- [[Distribution of a Function of a Random Variable]]