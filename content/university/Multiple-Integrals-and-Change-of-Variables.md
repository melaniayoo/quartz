---
title: Multiple Integrals and Change of Variables
---

## Double Integrals

### Rectangular Regions

For $D=[x_1,x_2]\times[y_1,y_2]$:

$$
\iint_D f(x,y)\,dA
=\int_{x_1}^{x_2}\int_{y_1}^{y_2}
f(x,y)\,dy\,dx
$$

$$
=\int_{y_1}^{y_2}\int_{x_1}^{x_2}
f(x,y)\,dx\,dy
$$

Switching the integration order is straightforward because all bounds are constant.

### Separable Functions

If $f(x,y)=g(x)h(y)$ and $D$ is rectangular:

$$
\boxed{
\iint_D f(x,y)\,dA
=\left(\int_{x_1}^{x_2}g(x)\,dx\right)
\left(\int_{y_1}^{y_2}h(y)\,dy\right)
}
$$

Example:

$$
\int_0^1\int_2^4xy^2\,dy\,dx
=\left(\int_0^1x\,dx\right)
\left(\int_2^4y^2\,dy\right)
=\frac{28}{3}
$$

## Non-Rectangular Regions

### Type I: Vertical Slices

$$
x_l\leq x\leq x_u,\qquad
y_l(x)\leq y\leq y_u(x)
$$

$$
\boxed{
\iint_D f\,dA
=\int_{x_l}^{x_u}
\int_{y_l(x)}^{y_u(x)}
f(x,y)\,dy\,dx
}
$$

### Type II: Horizontal Slices

$$
y_l\leq y\leq y_u,\qquad
x_l(y)\leq x\leq x_u(y)
$$

$$
\boxed{
\iint_D f\,dA
=\int_{y_l}^{y_u}
\int_{x_l(y)}^{x_u(y)}
f(x,y)\,dx\,dy
}
$$

| Order | Inner bounds | Outer bounds |
|---|---|---|
| $dy\,dx$ | Bottom to top | Left to right |
| $dx\,dy$ | Left to right | Bottom to top |

## Switching Order of Integration

1. Sketch the region.
2. Identify its boundaries.
3. Determine the new constant outer bounds.
4. Rewrite the inner bounds in terms of the outer variable.

### Example: Parabolic Region

Region bounded by $y=4-x^2$ and $y=0$.

$$
-2\leq x\leq2,\qquad 0\leq y\leq4-x^2
$$

Solving for $x$:

$$
x=\pm\sqrt{4-y}
$$

Equivalent bounds:

$$
0\leq y\leq4,\qquad
-\sqrt{4-y}\leq x\leq\sqrt{4-y}
$$

Therefore,

$$
\int_{-2}^{2}\int_0^{4-x^2}f\,dy\,dx
=
\int_0^4\int_{-\sqrt{4-y}}^{\sqrt{4-y}}
f\,dx\,dy
$$

### Example: Switching to Simplify Integration

$$
I=\int_0^1\int_x^1 e^{-y^2}\,dy\,dx
$$

Since $e^{-y^2}$ has no elementary antiderivative, switch the order:

$$
0\leq x\leq y\leq1
$$

$$
I=\int_0^1\int_0^y e^{-y^2}\,dx\,dy
$$

$$
=\int_0^1 ye^{-y^2}\,dy
=\boxed{\frac{1-e^{-1}}{2}}
$$

> [!important]
> When switching integration order, do not simply exchange $dx$ and $dy$. Recalculate the bounds to preserve the same region.

## Change of Variables

Used when the integrand or integration region is complicated.

Define a mapping:

$$
u=f(x,y),\qquad v=g(x,y)
$$

$$
F:\mathbb R^2\rightarrow\mathbb R^2
$$

The goal is to transform $D_{xy}$ into a simpler region $D_{uv}$.

### Jacobian

The Jacobian represents the local area scaling of a transformation.

$$
\boxed{
\frac{\partial(u,v)}{\partial(x,y)}
=
\begin{vmatrix}
u_x&u_y\\
v_x&v_y
\end{vmatrix}
=u_xv_y-u_yv_x
}
$$

Inverse Jacobian:

$$
\boxed{
\frac{\partial(x,y)}{\partial(u,v)}
=
\frac{1}{
\frac{\partial(u,v)}{\partial(x,y)}
}
}
$$

This reciprocal property applies at corresponding points where the inverse exists and the Jacobian is nonzero.

### Change of Variables Theorem

For a suitable differentiable, one-to-one mapping:

$$
\boxed{
\iint_{D_{xy}}G(x,y)\,dx\,dy
=
\iint_{D_{uv}}
G(x(u,v),y(u,v))
\left|\frac{\partial(x,y)}{\partial(u,v)}\right|
du\,dv
}
$$

### Procedure

1. Choose $u$ and $v$ to simplify the boundaries or integrand.
2. Determine the new region $D_{uv}$.
3. Calculate the Jacobian or inverse Jacobian.
4. Express everything in terms of $u,v$.
5. Evaluate the transformed integral.

### Example: Area Using a Mapping

Region bounded by

$$
y=\frac1x,\qquad y=\frac2x,\qquad
y=x^2,\qquad y=2x^2
$$

Rewrite the boundaries:

$$
xy=1,\quad xy=2,\quad
\frac{y}{x^2}=1,\quad\frac{y}{x^2}=2
$$

Choose

$$
u=xy,\qquad v=\frac{y}{x^2}
$$

New rectangular region:

$$
1\leq u\leq2,\qquad1\leq v\leq2
$$

Calculate the Jacobian:

$$
\frac{\partial(u,v)}{\partial(x,y)}
=
\begin{vmatrix}
y&x\\
-\frac{2y}{x^3}&\frac1{x^2}
\end{vmatrix}
=\frac{3y}{x^2}=3v
$$

Therefore,

$$
\left|\frac{\partial(x,y)}{\partial(u,v)}\right|
=\frac1{3v}
$$

Area:

$$
A=\int_1^2\int_1^2\frac1{3v}\,du\,dv
$$

$$
\boxed{A=\frac13\ln2}
$$

## Polar Coordinates

Useful for circular regions, annuli, sectors, and expressions involving $x^2+y^2$.

$$
x=r\cos\theta,\qquad y=r\sin\theta
$$

$$
x^2+y^2=r^2
$$

Jacobian:

$$
\frac{\partial(x,y)}{\partial(r,\theta)}=r
$$

$$
\boxed{dA=r\,dr\,d\theta}
$$

Therefore,

$$
\boxed{
\iint_DG(x,y)\,dA
=
\iint_{D_{r\theta}}
G(r\cos\theta,r\sin\theta)
r\,dr\,d\theta
}
$$

### Common Angular Bounds

| Region | $\theta$ |
|---|---|
| Full circle | $0\leq\theta\leq2\pi$ |
| Upper half-plane | $0\leq\theta\leq\pi$ |
| Quadrant I | $0\leq\theta\leq\pi/2$ |
| Quadrant II | $\pi/2\leq\theta\leq\pi$ |
| Quadrant III | $\pi\leq\theta\leq3\pi/2$ |
| Quadrant IV | $3\pi/2\leq\theta\leq2\pi$ |

### Example

$$
\iint_Dxy\,dA
$$

where

$$
D:\quad1\leq x^2+y^2\leq4,\quad
x\geq0,\quad y\geq0,\quad y\leq x
$$

Polar bounds:

$$
1\leq r\leq2,\qquad
0\leq\theta\leq\frac{\pi}{4}
$$

Since $xy=r^2\cos\theta\sin\theta$:

$$
\boxed{
\int_0^{\pi/4}\int_1^2
r^3\cos\theta\sin\theta\,dr\,d\theta
}
$$

> [!warning]
> Always include the additional Jacobian factor $r$ when converting to polar coordinates.

## Triple Integrals

For a region $D\subseteq\mathbb R^3$:

$$
\iiint_D f(x,y,z)\,dV
$$

Cartesian volume element:

$$
\boxed{dV=dx\,dy\,dz}
$$

### Physical Interpretations

| Integrand | Result |
|---|---|
| $f=1$ | Volume |
| Mass density ($\mathrm{kg/m^3}$) | Total mass |
| Charge density ($\mathrm{C/m^3}$) | Total charge |

$$
V=\iiint_D1\,dV
$$

$$
M=\iiint_D\rho_m(x,y,z)\,dV
$$

$$
Q=\iiint_D\rho_q(x,y,z)\,dV
$$

### Order of Integration

A double integral has $2!=2$ possible orders.

A triple integral has $3!=6$ possible orders.

For example:

$$
\int_a^b
\int_{y_l(x)}^{y_u(x)}
\int_{z_l(x,y)}^{z_u(x,y)}
f(x,y,z)\,dz\,dy\,dx
$$

| Variable | Bounds may depend on |
|---|---|
| Inner: $z$ | $x,y$ |
| Middle: $y$ | $x$ |
| Outer: $x$ | Constants only |

> [!important] Integration Bound Rules
> - Outermost bounds must be constant.
> - Middle bounds may depend on the outer variable.
> - Innermost bounds may depend on both outer variables.
> - Bounds cannot depend on variables already integrated out.

## Formula Summary

| Quantity | Formula |
|---|---|
| Area | $\iint_D1\,dA$ |
| Volume under $z=f(x,y)\geq0$ | $\iint_Df(x,y)\,dA$ |
| Volume of a 3D region | $\iiint_D1\,dV$ |
| Cartesian area element | $dx\,dy$ |
| Polar area element | $r\,dr\,d\theta$ |
| Cartesian volume element | $dx\,dy\,dz$ |
| Transformed area element | $\left\lvert\frac{\partial(x,y)}{\partial(u,v)}\right\rvert du\,dv$ |