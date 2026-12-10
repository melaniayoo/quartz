---
title: Circulation and Surface Integrals
---

## Green's Theorem

For a vector field $\mathbf F=(P,Q)$ and a closed
counterclockwise boundary $C=\partial D$:

$$
\boxed{
\oint_C\mathbf F\cdot d\mathbf x
=\iint_D\left(
\frac{\partial Q}{\partial x}
-\frac{\partial P}{\partial y}
\right)dA
}
$$

Conditions:
- $C$ is a simple, closed, piecewise smooth planar curve.
- $\mathbf F$ has continuous first partial derivatives
  on a region containing $D$ and its boundary.
- Positive orientation is counterclockwise (CCW).
- For clockwise (CW), multiply the result by $-1$.

## Circulation and Vorticity

The line integral around a closed curve is called
**circulation**.

$$
\text{Circulation}=\oint_C\mathbf F\cdot d\mathbf x
$$

Vorticity measures local circulation per unit area:

$$
\boxed{\omega=Q_x-P_y}
$$

| Vorticity | Local rotation |
|---|---|
| $\omega>0$ | Counterclockwise (CCW) |
| $\omega<0$ | Clockwise (CW) |
| $\omega=0$ | No local rotation |

Green's theorem connects global circulation to the
sum of local circulation elements:

$$
\boxed{
\text{Circulation}=\iint_D\omega\,dA
}
$$

If vorticity is constant:

$$
\text{Circulation}=\omega\,A(D)
$$

### Example 1: Variable Vorticity

Given

$$
\mathbf F=(y^2,0)
$$

$$
\omega=Q_x-P_y=-2y
$$

| Region | Sign of vorticity | Rotation |
|---|---|---|
| Quadrants I and II | Negative | CW |
| Quadrants III and IV | Positive | CCW |
| $x$-axis | Zero | No local rotation |

For a region symmetric about the $x$-axis:

$$
\iint_D-2y\,dA=0
$$

because positive and negative contributions cancel.

The same vorticity is obtained for $\mathbf F=(y^2,-y)$.

### Example 2: Constant Vorticity

Given

$$
\mathbf F=(y,0)
$$

$$
\omega=Q_x-P_y=-1
$$

Therefore, for a CCW boundary,

$$
\boxed{
\oint_C\mathbf F\cdot d\mathbf x=-A(D)
}
$$

The local rotation is clockwise everywhere.

> [!important]
> Zero total circulation does not necessarily mean
> zero local rotation. Positive and negative vorticity
> can cancel.

## Green's Theorem for Area

Choose a vector field satisfying

$$
Q_x-P_y=1
$$

For example, $\mathbf F=(0,x)$:

$$
\boxed{
A(D)=\oint_C x\,dy
}
$$

Other equivalent area formulas:

$$
\boxed{
A(D)=-\oint_C y\,dx
=\frac12\oint_C(x\,dy-y\,dx)
}
$$

All formulas assume CCW orientation.

### Example: Area of an Ellipse

Given

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}=1
$$

Parameterize:

$$
\mathbf g(t)=(a\cos t,b\sin t),
\quad 0\leq t\leq2\pi
$$

Since $dy=b\cos t\,dt$,

$$
A=\oint_C x\,dy
=ab\int_0^{2\pi}\cos^2t\,dt
$$

$$
\boxed{A=\pi ab}
$$

Application: a planimeter measures the area enclosed
by a curve by tracing its boundary.

## Vector Line Integral Methods

| Situation | Method |
|---|---|
| General curve and field | Direct parameterization |
| Conservative field | Fundamental Theorem for Line Integrals |
| Conservative field with closed curve | Integral equals zero |
| Closed planar curve | Green's theorem |

Direct parameterization:

$$
\int_C\mathbf F\cdot d\mathbf x
=\int_a^b\mathbf F(\mathbf g(t))
\cdot\mathbf g'(t)\,dt
$$

Fundamental Theorem:

$$
\mathbf F=\nabla\phi
\implies
\int_C\mathbf F\cdot d\mathbf x
=\phi(B)-\phi(A)
$$

## Surface Integrals of Scalar Fields

Let a surface $\Sigma$ be parameterized by

$$
\mathbf x=\mathbf g(u,v),
\qquad (u,v)\in D_{uv}
$$

Tangent vectors:

$$
\mathbf g_u=\frac{\partial\mathbf g}{\partial u},
\qquad
\mathbf g_v=\frac{\partial\mathbf g}{\partial v}
$$

Surface area element:

$$
\boxed{
dS=\lVert\mathbf g_u\times\mathbf g_v\rVert\,du\,dv
}
$$

Scalar surface integral:

$$
\boxed{
\iint_\Sigma f\,dS
=
\iint_{D_{uv}}f(\mathbf g(u,v))
\lVert\mathbf g_u\times\mathbf g_v\rVert\,du\,dv
}
$$

| Scalar field $f$ | Integral represents |
|---|---|
| $f=1$ | Surface area |
| Surface mass density | Total mass |
| Surface charge density | Total charge |

## Surface Integrals of Vector Fields (Flux)

Flux measures the transport of a physical quantity
across a surface.

$$
\boxed{
\text{Flux}=\iint_\Sigma\mathbf F\cdot\hat{\mathbf n}\,dS
}
$$

where $\hat{\mathbf n}$ is the chosen unit normal.

$$
\hat{\mathbf n}
=
\frac{\mathbf g_u\times\mathbf g_v}
{\lVert\mathbf g_u\times\mathbf g_v\rVert}
$$

Substituting the normal and surface area element:

$$
\boxed{
\iint_\Sigma\mathbf F\cdot d\mathbf S
=
\iint_{D_{uv}}
\mathbf F(\mathbf g(u,v))
\cdot(\mathbf g_u\times\mathbf g_v)\,du\,dv
}
$$

The cross product must point in the required orientation.

### Physical Interpretation

| Field relative to normal | Flux contribution |
|---|---|
| Same direction | Positive |
| Opposite direction | Negative |
| Perpendicular to normal | Zero |
| Tangent to surface | Zero |

### Physical Examples

Mass flux vector:

$$
\boxed{\mathbf F=\rho\mathbf v}
$$

- $\rho$: mass density.
- $\mathbf v$: fluid velocity.

Heat flux vector:

$$
\boxed{\mathbf F=-k\nabla T}
$$

- $k$: thermal conductivity.
- $T$: temperature.
- Negative sign indicates heat flows from hot to cold.

Other examples include electric flux, magnetic flux,
and mass flux due to diffusion.

## Computing Flux

1. Parameterize the surface $\mathbf g(u,v)$.
2. Determine the parameter bounds.
3. Compute $\mathbf g_u$ and $\mathbf g_v$.
4. Compute $\mathbf g_u\times\mathbf g_v$.
5. Check the normal orientation.
6. Substitute $\mathbf g(u,v)$ into $\mathbf F$.
7. Calculate the dot product and double integral.

## Example: Cylinder Normal Vector

Given the lateral cylinder

$$
x^2+z^2=b^2,\qquad -l\leq y\leq l
$$

Parameterize:

$$
\mathbf g(u,v)=(b\cos u,v,b\sin u)
$$

$$
0\leq u\leq2\pi,\qquad -l\leq v\leq l
$$

Tangent vectors:

$$
\mathbf g_u=(-b\sin u,0,b\cos u)
$$

$$
\mathbf g_v=(0,1,0)
$$

Cross product:

$$
\mathbf g_u\times\mathbf g_v
=(-b\cos u,0,-b\sin u)
$$

This points toward the cylinder axis, so it is inward.

For outward orientation, reverse the cross product:

$$
\boxed{
\mathbf N_{\text{out}}
=\mathbf g_v\times\mathbf g_u
=(b\cos u,0,b\sin u)
}
$$

Outward unit normal:

$$
\hat{\mathbf n}_{\text{out}}
=(\cos u,0,\sin u)
$$

Surface area element:

$$
dS=b\,du\,dv
$$

> [!warning]
> The cross product does not automatically point outward.
> Always check the orientation.
>
> $\mathbf g_u\times\mathbf g_v
> =-(\mathbf g_v\times\mathbf g_u)$

## Integral Formula Summary

| Integral | Geometric factor |
|---|---|
| Scalar line integral | $\lVert\mathbf g'(t)\rVert$ |
| Vector line integral | $\mathbf g'(t)$ |
| Scalar surface integral | $\lVert\mathbf g_u\times\mathbf g_v\rVert$ |
| Vector surface integral | $\mathbf g_u\times\mathbf g_v$ |

### Orientation Dependence

| Integral | Reversing orientation |
|---|---|
| Scalar line integral | No change |
| Vector line integral | Changes sign |
| Scalar surface integral | No change |
| Vector surface integral | Changes sign |

> [!important] Exam Tips
> - Circulation measures the tangential component.
> - Flux measures the normal component.
> - Vorticity is $Q_x-P_y$.
> - Positive vorticity means CCW rotation.
> - Negative vorticity means CW rotation.
> - Check symmetry before evaluating circulation.
> - Scalar integrals use the magnitude.
> - Vector integrals use the dot product.
> - Always check the direction of the normal vector.