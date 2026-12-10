---
title: Joint Distribution of Functions of Random Variables
---

## Transformation of Two Random Variables

Given the joint PDF $f_{X_1X_2}(x_1,x_2)$, define

$$
Y_1=g_1(X_1,X_2)
$$

$$
Y_2=g_2(X_1,X_2)
$$

We want to find $f_{Y_1Y_2}(y_1,y_2)$.

### Conditions

- The transformation must be uniquely invertible.
- The functions must have continuous partial derivatives.
- The Jacobian determinant must be nonzero.

## Jacobian Transformation

### Step 1: Find the inverse transformation

Solve for the original variables:

$$
x_1=h_1(y_1,y_2)
$$

$$
x_2=h_2(y_1,y_2)
$$

### Step 2: Calculate the Jacobian determinant

$$
J(x_1,x_2)=
\begin{vmatrix}
\frac{\partial y_1}{\partial x_1} &
\frac{\partial y_1}{\partial x_2}\\
\frac{\partial y_2}{\partial x_1} &
\frac{\partial y_2}{\partial x_2}
\end{vmatrix}
$$

Recall:

$$
\det\begin{pmatrix}a&b\\c&d\end{pmatrix}
=ad-bc
$$

### Step 3: Find the new joint PDF

$$
\boxed{
f_{Y_1Y_2}(y_1,y_2)
=\frac{f_{X_1X_2}(x_1,x_2)}{|J(x_1,x_2)|}
}
$$

Substitute the inverse expressions for $x_1,x_2$.

Alternatively, using the inverse Jacobian:

$$
\boxed{
f_{Y_1Y_2}(y_1,y_2)
=f_{X_1X_2}(x_1,x_2)
\left|
\det\frac{\partial(x_1,x_2)}
{\partial(y_1,y_2)}
\right|
}
$$

The new PDF is zero outside the transformed support.

## Example 29.1: Sum and Difference

Given:

$$
Y_1=X_1+X_2,\qquad Y_2=X_1-X_2
$$

Inverse transformation:

$$
x_1=\frac{y_1+y_2}{2}
$$

$$
x_2=\frac{y_1-y_2}{2}
$$

Jacobian:

$$
J=
\begin{vmatrix}
1&1\\
1&-1
\end{vmatrix}
=-2
$$

Therefore, $|J|=2$.

$$
\boxed{
f_{Y_1Y_2}(y_1,y_2)
=\frac12 f_{X_1X_2}
\left(
\frac{y_1+y_2}{2},
\frac{y_1-y_2}{2}
\right)
}
$$

## Example 29.2: Polar Coordinate Transformation

Cartesian coordinates:

$$
X=R\cos\Theta,\qquad Y=R\sin\Theta
$$

Inverse transformation:

$$
R=\sqrt{X^2+Y^2}
$$

$$
\Theta=\operatorname{atan2}(Y,X)
$$

Use a single angular interval of length $2\pi$
to ensure a unique representation for $r>0$.

### Jacobian

$$
J(r,\theta)=
\begin{vmatrix}
\cos\theta&-r\sin\theta\\
\sin\theta&r\cos\theta
\end{vmatrix}
$$

$$
=r\cos^2\theta+r\sin^2\theta=r
$$

### Cartesian to Polar PDF

$$
\boxed{
f_{R\Theta}(r,\theta)
=r f_{XY}(r\cos\theta,r\sin\theta)
}
$$

### Polar to Cartesian PDF

For $r>0$:

$$
\boxed{
f_{XY}(x,y)=\frac{f_{R\Theta}(r,\theta)}{r}
}
$$

### Probability in Polar Coordinates

$$
P((R,\Theta)\in A)
=\iint_A f_{R\Theta}(r,\theta)\,dr\,d\theta
$$

$$
=\iint_A
f_{XY}(r\cos\theta,r\sin\theta)
r\,dr\,d\theta
$$

Recall the polar integration rule:

$$
\boxed{dx\,dy=r\,dr\,d\theta}
$$

## Exam Tips

- First solve for the original variables.
- Calculate the Jacobian determinant.
- Always take the absolute value of the determinant.
- Transform the support as well as the PDF.
- Independence is not required for the Jacobian method.

> [!important]
> Forward Jacobian (new variables with respect to old):
> divide by its absolute determinant.
>
> Inverse Jacobian (old variables with respect to new):
> multiply by its absolute determinant.
>
> Do not confuse the two.
