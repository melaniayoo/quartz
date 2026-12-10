---
title: Normal Vectors and Surface Area
---

## Parametric Surfaces

A parametric surface requires two independent parameters.

$$
\boxed{\mathbf g(u,v)=(x(u,v),y(u,v),z(u,v))}
$$

$$
\mathbf g:D_{uv}\subseteq\mathbb R^2\rightarrow\mathbb R^3
$$

- Two inputs, three outputs.
- $(u,v)$ belongs to the parameter domain $D_{uv}$.

### Common Parameterizations

| Surface | Cartesian equation | Parameterization |
|---|---|---|
| Sphere | $x^2+y^2+z^2=R^2$ | $(R\sin\phi\cos\theta,R\sin\phi\sin\theta,R\cos\phi)$ |
| Cylinder ($z$-axis) | $x^2+y^2=b^2$ | $(b\cos u,b\sin u,v)$ |
| Cylinder ($y$-axis) | $x^2+z^2=b^2$ | $(b\cos u,v,b\sin u)$ |
| Cone | $z^2=x^2+y^2$ | $(u\cos v,u\sin v,u)$ |
| Paraboloid | $z=x^2+y^2$ | $(u\cos v,u\sin v,u^2)$ |

For a sphere:

$$
0\leq\phi\leq\pi,\qquad 0\leq\theta\leq2\pi
$$

### Axisymmetric Surfaces

For surfaces symmetric about the $z$-axis, use:

$$
x=u\cos v,\qquad y=u\sin v
$$

Then

$$
\boxed{x^2+y^2=u^2}
$$

Example:

$$
z=4-\frac12(x^2+y^2)
$$

$$
\boxed{
\mathbf g(u,v)=
\left(u\cos v,u\sin v,4-\frac12u^2\right)
}
$$

## Grid Curves

Obtained by holding one parameter constant while varying the other.

$$
\mathbf g(u_0,v),\qquad \mathbf g(u,v_0)
$$

### Example: Cylinder

$$
\mathbf g(u,v)=(b\cos u,v,b\sin u)
$$

$$
0\leq u\leq2\pi,\qquad -l\leq v\leq l
$$

| Fixed parameter | Grid curve |
|---|---|
| $u=u_0$ | Straight line parallel to the $y$-axis |
| $v=v_0$ | Circle of radius $b$ in the plane $y=v_0$ |

## Normal Vector

The partial derivatives of a parametric surface give two tangent vectors.

$$
\mathbf g_u=\frac{\partial\mathbf g}{\partial u}
=(x_u,y_u,z_u)
$$

$$
\mathbf g_v=\frac{\partial\mathbf g}{\partial v}
=(x_v,y_v,z_v)
$$

### Normal and Unit Normal

$$
\boxed{\mathbf n=\mathbf g_u\times\mathbf g_v}
$$

$$
\boxed{
\hat{\mathbf n}=
\frac{\mathbf g_u\times\mathbf g_v}
{\|\mathbf g_u\times\mathbf g_v\|}
}
$$

- Normal vector is perpendicular to both tangent vectors.
- Generally depends on position: $\mathbf n=\mathbf n(u,v)$.
- Reversing the cross product reverses the orientation.
- A nonzero cross product is required.

### Example

$$
\mathbf g(u,v)=(v\cos u,v\sin u,u)
$$

$$
\mathbf g_u=(-v\sin u,v\cos u,1)
$$

$$
\mathbf g_v=(\cos u,\sin u,0)
$$

Therefore,

$$
\boxed{
\mathbf n=\mathbf g_u\times\mathbf g_v
=(-\sin u,\cos u,-v)
}
$$

## Tangent Plane

For a surface $\mathbf g(u,v)$ at the point

$$
\mathbf a=\mathbf g(u_0,v_0)
$$

the tangent plane equation is

$$
\boxed{
\mathbf n(u_0,v_0)\cdot(\mathbf x-\mathbf a)=0
}
$$

Equivalently, if $\mathbf n=(A,B,C)$:

$$
\boxed{
A(x-x_0)+B(y-y_0)+C(z-z_0)=0
}
$$

### Procedure

1. Find $(u_0,v_0)$ corresponding to the given Cartesian point.
2. Calculate $\mathbf g_u\times\mathbf g_v$.
3. Evaluate the normal vector at $(u_0,v_0)$.
4. Substitute into the tangent plane equation.

### Example

Given

$$
\mathbf g(u,v)=(v\cos u,v\sin u,u)
$$

at $\mathbf a=(-3,0,\pi)$:

$$
u=\pi,\qquad v=3
$$

$$
\mathbf n(\pi,3)=(0,-1,-3)
$$

Therefore,

$$
(0,-1,-3)\cdot(x+3,y,z-\pi)=0
$$

$$
\boxed{-y-3(z-\pi)=0}
$$

## Surface Area

A small surface element is approximated by a parallelogram formed by

$$
\mathbf A\approx\mathbf g_u\Delta u,
\qquad
\mathbf B\approx\mathbf g_v\Delta v
$$

Its area is

$$
\Delta S\approx
\|\mathbf g_u\times\mathbf g_v\|\Delta u\Delta v
$$

### Surface Area Formula

$$
\boxed{
dS=\|\mathbf g_u\times\mathbf g_v\|du\,dv
}
$$

$$
\boxed{
S=\iint_{D_{uv}}
\|\mathbf g_u\times\mathbf g_v\|du\,dv
}
$$

### Example: Cone

$$
\mathbf g(u,v)=(u\cos v,u\sin v,u)
$$

$$
0\leq u\leq1,\qquad 0\leq v\leq2\pi
$$

$$
\mathbf g_u=(\cos v,\sin v,1)
$$

$$
\mathbf g_v=(-u\sin v,u\cos v,0)
$$

$$
\mathbf g_u\times\mathbf g_v
=(-u\cos v,-u\sin v,u)
$$

$$
\|\mathbf g_u\times\mathbf g_v\|=\sqrt2u
$$

Therefore,

$$
S=\int_0^{2\pi}\int_0^1\sqrt2u\,du\,dv
$$

$$
\boxed{S=\sqrt2\pi}
$$

## Double Integrals

$$
\boxed{\iint_D f(x,y)\,dA}
$$

### Physical Interpretations

| Integrand | Interpretation |
|---|---|
| $f(x,y)=1$ | Area of $D$ |
| $f(x,y)\geq0$ representing height | Volume under the surface |
| Mass density ($\mathrm{kg/m^2}$) | Total mass |
| Charge density ($\mathrm{C/m^2}$) | Total charge |

Area:

$$
A=\iint_D1\,dA
$$

Volume:

$$
V=\iint_Df(x,y)\,dA
$$

## Iterated Integrals

For a rectangular domain

$$
D=[x_1,x_2]\times[y_1,y_2]
$$

$$
\boxed{
\iint_Df(x,y)\,dA
=\int_{y_1}^{y_2}\int_{x_1}^{x_2}
f(x,y)\,dx\,dy
}
$$

Equivalently,

$$
\boxed{
\iint_Df(x,y)\,dA
=\int_{x_1}^{x_2}\int_{y_1}^{y_2}
f(x,y)\,dy\,dx
}
$$

- Evaluate the inner integral first.
- Treat the other variable as constant.
- Switching integration order is straightforward for rectangular domains.
- For nonrectangular domains, the bounds must be reconsidered.

## Important Formula Summary

| Quantity | Formula |
|---|---|
| Curve tangent vector | $\mathbf g'(t)$ |
| Arc length element | $ds=\|\mathbf g'(t)\|dt$ |
| Surface tangent vectors | $\mathbf g_u,\mathbf g_v$ |
| Normal vector | $\mathbf g_u\times\mathbf g_v$ |
| Unit normal vector | $\mathbf n/\|\mathbf n\|$ |
| Tangent plane | $\mathbf n\cdot(\mathbf x-\mathbf a)=0$ |
| Surface area element | $dS=\|\mathbf g_u\times\mathbf g_v\|du\,dv$ |
| Surface area | $\iint_{D_{uv}}\|\mathbf g_u\times\mathbf g_v\|du\,dv$ |
| Planar area | $\iint_D1\,dA$ |

> [!important] Exam Tips
> - Use a cross product to obtain the surface normal.
> - Normalize only when a unit normal is required.
> - For surface area, use the magnitude of the cross product.
> - For a tangent plane, evaluate the normal at the given point.
> - Do not confuse $dA$ (planar area) with $dS$ (surface area).
> - Always check parameter bounds and surface orientation.