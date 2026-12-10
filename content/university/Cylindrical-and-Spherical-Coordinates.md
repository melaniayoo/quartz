---
title: Cylindrical and Spherical Coordinates
---

## Triple Integrals

For a solid region $D\subseteq\mathbb R^3$:

$$
\iiint_D f(x,y,z)\,dV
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
M=\iiint_D\rho_m\,dV,\qquad
Q=\iiint_D\rho_q\,dV
$$

## Iterated Triple Integrals

For a rectangular box, all bounds are constant.

For nonrectangular regions, project the solid onto a coordinate plane.

If $z$ is the innermost variable:

$$
z_l(x,y)\leq z\leq z_u(x,y)
$$

$$
\boxed{
\iiint_D f\,dV
=
\iint_{D_{xy}}
\int_{z_l(x,y)}^{z_u(x,y)}
f(x,y,z)\,dz\,dA
}
$$

where $D_{xy}$ is the projection of the solid onto the $xy$-plane.

There are $3!=6$ possible integration orders.

| Integration order: $dz\,dy\,dx$ | Bounds |
|---|---|
| Inner ($z$) | May depend on $x,y$ |
| Middle ($y$) | May depend on $x$ |
| Outer ($x$) | Constants |

### Example: Tetrahedron

Vertices:

$$
(0,0,0),\quad(a,0,0),\quad(0,b,0),\quad(0,0,c)
$$

Boundary plane:

$$
\frac{x}{a}+\frac{y}{b}+\frac{z}{c}=1
$$

Solve for the upper surface:

$$
z=c\left(1-\frac{x}{a}-\frac{y}{b}\right)
$$

Project onto the $xy$-plane by setting $z=0$:

$$
\frac{x}{a}+\frac{y}{b}=1
$$

Integration bounds:

$$
0\leq x\leq a
$$

$$
0\leq y\leq b\left(1-\frac{x}{a}\right)
$$

$$
0\leq z\leq c\left(1-\frac{x}{a}-\frac{y}{b}\right)
$$

Therefore,

$$
\iiint_D z\,dV
=
\int_0^a
\int_0^{b(1-x/a)}
\int_0^{c(1-x/a-y/b)}
z\,dz\,dy\,dx
$$

$$
\boxed{\iiint_D z\,dV=\frac{abc^2}{24}}
$$

## Change of Variables in 3D

Given a transformation:

$$
x=f(u,v,w),\quad
y=g(u,v,w),\quad
z=h(u,v,w)
$$

The Jacobian is

$$
J=\frac{\partial(x,y,z)}{\partial(u,v,w)}
=
\begin{vmatrix}
x_u&x_v&x_w\\
y_u&y_v&y_w\\
z_u&z_v&z_w
\end{vmatrix}
$$

Change of variables theorem:

$$
\boxed{
\iiint_{D_{xyz}}G(x,y,z)\,dV
=
\iiint_{D_{uvw}}G(f,g,h)
\lvert J\rvert\,du\,dv\,dw
}
$$

The absolute value of the Jacobian represents the volume scaling factor.

## Cylindrical Coordinates

Useful for regions with symmetry about the $z$-axis.

### Conversion

$$
\boxed{
\begin{aligned}
x&=r\cos\theta\\
y&=r\sin\theta\\
z&=z
\end{aligned}
}
$$

$$
r=\sqrt{x^2+y^2},\qquad
x^2+y^2=r^2
$$

$$
\tan\theta=\frac{y}{x}
$$

Choose $\theta$ according to the correct quadrant.

### Jacobian

$$
\frac{\partial(x,y,z)}{\partial(r,\theta,z)}=r
$$

$$
\boxed{dV=r\,dr\,d\theta\,dz}
$$

### Common Surfaces

| Equation | Surface |
|---|---|
| $r=R$ | Cylinder |
| $z=c$ | Horizontal plane |
| $z=r$ | Cone |
| $z=r^2$ | Paraboloid |
| $\theta=c$ | Vertical half-plane |

### Example: Volume Between Paraboloids

Given:

$$
z=2-x^2-y^2
$$

$$
z=\frac12(x^2+y^2)-1
$$

Convert to cylindrical coordinates:

$$
z_u=2-r^2,\qquad z_l=\frac12r^2-1
$$

Find the intersection:

$$
2-r^2=\frac12r^2-1
$$

$$
r^2=2\implies r=\sqrt2
$$

Bounds:

$$
0\leq r\leq\sqrt2,\qquad
0\leq\theta\leq2\pi
$$

$$
\frac12r^2-1\leq z\leq2-r^2
$$

Volume:

$$
\boxed{
V=\int_0^{2\pi}
\int_0^{\sqrt2}
\int_{\frac12r^2-1}^{2-r^2}
r\,dz\,dr\,d\theta
}
$$

Evaluating gives:

$$
V=3\pi
$$

## Spherical Coordinates

Useful for regions with spherical symmetry about the origin.

### Parameters

- $\rho$: distance from the origin.
- $\theta$: angle in the $xy$-plane from the positive $x$-axis.
- $\phi$: angle measured from the positive $z$-axis.

### Conversion

$$
\boxed{
\begin{aligned}
x&=\rho\sin\phi\cos\theta\\
y&=\rho\sin\phi\sin\theta\\
z&=\rho\cos\phi
\end{aligned}
}
$$

$$
\rho=\sqrt{x^2+y^2+z^2}
$$

$$
x^2+y^2+z^2=\rho^2
$$

Relationship to cylindrical coordinates:

$$
\boxed{
r=\rho\sin\phi,\qquad
z=\rho\cos\phi
}
$$

$$
\cos\phi=\frac{z}{\rho}
$$

### General Bounds

$$
\rho\geq0,\qquad
0\leq\theta\leq2\pi,\qquad
0\leq\phi\leq\pi
$$

### Jacobian

$$
\boxed{dV=\rho^2\sin\phi\,d\rho\,d\phi\,d\theta}
$$

### Common Surfaces

| Equation | Surface |
|---|---|
| $\rho=R$ | Sphere |
| $\phi=c$ | Cone (generally) |
| $\phi=\pi/2$ | $xy$-plane |
| $\theta=c$ | Vertical half-plane |

### Common Angular Bounds

| Region | $\phi$ bounds |
|---|---|
| Full sphere | $0\leq\phi\leq\pi$ |
| Upper hemisphere | $0\leq\phi\leq\pi/2$ |
| Lower hemisphere | $\pi/2\leq\phi\leq\pi$ |

## Choosing Coordinate Systems

| Coordinate system | Best used for |
|---|---|
| Cartesian | Planes, rectangular boxes, tetrahedra |
| Cylindrical | Cylinders, cones, paraboloids |
| Spherical | Spheres, hemispheres, spherical shells |

### Key Relationships

| Expression | Cylindrical | Spherical |
|---|---|---|
| $x^2+y^2$ | $r^2$ | $\rho^2\sin^2\phi$ |
| $x^2+y^2+z^2$ | $r^2+z^2$ | $\rho^2$ |
| $z$ | $z$ | $\rho\cos\phi$ |
| Jacobian factor | $r$ | $\rho^2\sin\phi$ |

## Volume Element Summary

| Coordinates | $dV$ |
|---|---|
| Cartesian | $dx\,dy\,dz$ |
| Cylindrical | $r\,dr\,d\theta\,dz$ |
| Spherical | $\rho^2\sin\phi\,d\rho\,d\phi\,d\theta$ |

> [!important] Exam Tips
> - Integrate the innermost variable first.
> - Find surface intersections to determine bounds.
> - Cylindrical coordinates are useful for symmetry about the $z$-axis.
> - Spherical coordinates are useful for spherical symmetry.
> - $r$ is distance from the $z$-axis.
> - $\rho$ is distance from the origin.
> - $\phi$ is measured from the positive $z$-axis, not the $xy$-plane.
> - Never forget the Jacobian factor.