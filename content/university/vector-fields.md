---
title: Vector Fields
---

## Spherical Coordinates

$$
\boxed{
\begin{aligned}
x&=\rho\sin\phi\cos\theta\\
y&=\rho\sin\phi\sin\theta\\
z&=\rho\cos\phi
\end{aligned}
}
$$

- $\rho$: distance from the origin.
- $\phi$: angle from the positive $z$-axis.
- $\theta$: angle from the positive $x$-axis in the $xy$-plane.

$$
\rho=\sqrt{x^2+y^2+z^2}
$$

Relationship to cylindrical coordinates:

$$
\boxed{
r=\rho\sin\phi,\qquad z=\rho\cos\phi
}
$$

$$
\tan\phi=\frac{r}{z},\qquad
\cos\phi=\frac{z}{\rho}
$$

### Standard Bounds

$$
\rho\geq0,\qquad
0\leq\phi\leq\pi,\qquad
0\leq\theta\leq2\pi
$$

### Constant Coordinate Surfaces

| Condition | Surface |
|---|---|
| $\rho=R$ | Sphere |
| $\phi=0$ | Positive $z$-axis |
| $0<\phi<\pi/2$, fixed $\phi$ | Upward cone |
| $\phi=\pi/2$ | $xy$-plane |
| $\pi/2<\phi<\pi$, fixed $\phi$ | Downward cone |
| $\phi=\pi$ | Negative $z$-axis |
| $\theta=c$ | Vertical half-plane |

## Triple Integrals in Spherical Coordinates

Jacobian:

$$
\frac{\partial(x,y,z)}{\partial(\rho,\phi,\theta)}
=\rho^2\sin\phi
$$

Volume element:

$$
\boxed{
dV=\rho^2\sin\phi\,d\rho\,d\phi\,d\theta
}
$$

## Common Surfaces in Three Coordinate Systems

| Surface | Cartesian | Cylindrical | Spherical |
|---|---|---|---|
| Cone | $z=\sqrt{x^2+y^2}$ | $z=r$ | $\phi=\pi/4$ |
| Cylinder | $x^2+y^2=a^2$ | $r=a$ | $\rho=a/\sin\phi$ |
| Sphere | $x^2+y^2+z^2=b^2$ | $r^2+z^2=b^2$ | $\rho=b$ |
| Horizontal plane | $z=c$ | $z=c$ | $\rho\cos\phi=c$ |

Useful conversions:

$$
r=\rho\sin\phi=a
\implies \rho=\frac{a}{\sin\phi}
$$

$$
z=\rho\cos\phi=c
\implies \rho=\frac{c}{\cos\phi}
$$

The second expression requires $\cos\phi\neq0$.

## Special Angle Cones

For an upward cone:

$$
z=kr
$$

Using $r=\rho\sin\phi$ and $z=\rho\cos\phi$:

$$
\rho\cos\phi=k\rho\sin\phi
$$

$$
\boxed{
\tan\phi=\frac{1}{k}
}
$$

| Cartesian | Cylindrical | Spherical |
|---|---|---|
| $z=\sqrt{x^2+y^2}$ | $z=r$ | $\phi=\pi/4$ |
| $z=\sqrt{3(x^2+y^2)}$ | $z=\sqrt3r$ | $\phi=\pi/6$ |
| $z=\sqrt{(x^2+y^2)/3}$ | $z=r/\sqrt3$ | $\phi=\pi/3$ |

> [!important]
> A smaller $\phi$ produces a narrower upward cone because $\phi$ is measured from the positive $z$-axis.

## Example: Hemisphere with Cone Removed

Given the upper hemisphere:

$$
z=\sqrt{1-x^2-y^2}
$$

with the cone removed:

$$
z=\sqrt{x^2+y^2}
$$

### Method 1: Spherical Coordinates

Sphere:

$$
\rho=1
$$

Cone:

$$
\phi=\frac{\pi}{4}
$$

The region outside the cone and inside the hemisphere has bounds:

$$
0\leq\rho\leq1
$$

$$
\frac{\pi}{4}\leq\phi\leq\frac{\pi}{2}
$$

$$
0\leq\theta\leq2\pi
$$

Therefore,

$$
V=\int_0^{2\pi}
\int_{\pi/4}^{\pi/2}
\int_0^1
\rho^2\sin\phi\,d\rho\,d\phi\,d\theta
$$

$$
\boxed{V=\frac{\sqrt2\pi}{3}}
$$

### Method 2: Cylindrical Coordinates ($r$ Inner)

Cone and sphere:

$$
z=r,\qquad r^2+z^2=1
$$

Intersection:

$$
r=z=\frac{1}{\sqrt2}
$$

Bounds:

$$
0\leq z\leq\frac{1}{\sqrt2}
$$

$$
z\leq r\leq\sqrt{1-z^2}
$$

Therefore,

$$
\boxed{
V=\int_0^{2\pi}
\int_0^{1/\sqrt2}
\int_z^{\sqrt{1-z^2}}
r\,dr\,dz\,d\theta
}
$$

### Method 3: Cylindrical Coordinates ($z$ Inner)

The upper bound changes at $r=1/\sqrt2$.

Region 1 (bounded above by cone):

$$
0\leq r\leq\frac1{\sqrt2},
\qquad 0\leq z\leq r
$$

Region 2 (bounded above by sphere):

$$
\frac1{\sqrt2}\leq r\leq1,
\qquad 0\leq z\leq\sqrt{1-r^2}
$$

Therefore,

$$
\begin{aligned}
V={}&\int_0^{2\pi}
\int_0^{1/\sqrt2}
\int_0^r r\,dz\,dr\,d\theta\\
&+\int_0^{2\pi}
\int_{1/\sqrt2}^1
\int_0^{\sqrt{1-r^2}}
r\,dz\,dr\,d\theta
\end{aligned}
$$

> [!tip]
> Choose the coordinate system and integration order that produce the simplest bounds. Spherical coordinates are easiest for this example.

## Scalar and Vector Fields

### Scalar Field

Associates a scalar with each point in space.

$$
f:\mathbb R^n\rightarrow\mathbb R
$$

Example:

$$
f(x,y,z)=xy+z
$$

Physical examples:
- Temperature
- Pressure
- Concentration
- Mass or charge density

### Vector Field

Associates a vector with each point in space.

$$
\mathbf F:\mathbb R^n\rightarrow\mathbb R^n
$$

In 3D:

$$
\boxed{
\mathbf F(x,y,z)=(P(x,y,z),Q(x,y,z),R(x,y,z))
}
$$

Example:

$$
\mathbf F(x,y,z)=(xy,z+2xe^y,z^2-y)
$$

Physical examples:
- Electric field
- Magnetic field
- Gravitational field
- Fluid velocity field

## Gradient Vector

The gradient of a differentiable scalar field produces a vector field.

$$
\boxed{
\nabla f=
\left(
\frac{\partial f}{\partial x},
\frac{\partial f}{\partial y},
\frac{\partial f}{\partial z}
\right)
}
$$

Example:

$$
f(x,y)=x^2y^3
$$

$$
\boxed{
\nabla f=(2xy^3,3x^2y^2)
}
$$

Gradients drive physical flows.

| Scalar field gradient | Physical phenomenon |
|---|---|
| Temperature gradient | Heat flow |
| Pressure gradient | Fluid flow |
| Concentration gradient | Diffusion |

## Scalar vs. Vector Field Summary

| Property | Scalar field | Vector field |
|---|---|---|
| Output | Number | Vector |
| 2D mapping | $\mathbb R^2\to\mathbb R$ | $\mathbb R^2\to\mathbb R^2$ |
| 3D mapping | $\mathbb R^3\to\mathbb R$ | $\mathbb R^3\to\mathbb R^3$ |
| Example | Temperature | Wind velocity |

> [!important] Key Takeaways
> - $\rho$ is distance from the origin.
> - $r$ is distance from the $z$-axis.
> - $\phi$ is measured from the positive $z$-axis.
> - Constant $\rho$ describes a sphere.
> - Constant $\phi$ generally describes a cone.
> - Always include the appropriate Jacobian.
> - Scalar fields output numbers; vector fields output vectors.
> - The gradient transforms a scalar field into a vector field.