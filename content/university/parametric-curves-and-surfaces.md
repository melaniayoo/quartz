---
title: Parametric Curves and Surfaces
---

## Parametric Curves

A parametric curve represents the position and orientation of a moving particle.

$$
\boxed{\mathbf g(t)=(x(t),y(t),z(t)),\quad a\leq t\leq b}
$$

$$
\mathbf g:[a,b]\subseteq\mathbb R\rightarrow\mathbb R^3
$$

- One input, three outputs.
- Increasing $t$ determines the orientation.
- Parameterization is not unique.

### Common Parameterizations

| Curve | Parameterization |
|---|---|
| Circle | $(R\cos t,R\sin t)$ |
| Ellipse | $(a\cos t,b\sin t)$ |
| Helix | $(b\cos t,b\sin t,kt)$ |
| Explicit curve $y=f(x)$ | $(t,f(t))$ |

For a circle or ellipse traced once:

$$
0\leq t\leq2\pi
$$

### Ellipse

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}=1
$$

Let

$$
x=a\cos t,\qquad y=b\sin t
$$

Then the equation is satisfied since

$$
\cos^2t+\sin^2t=1
$$

### Helix

$$
\mathbf g(t)=(b\cos t,b\sin t,kt)
$$

- $x^2+y^2=b^2$: cylinder of radius $b$.
- $z=kt$: height increases with $t$ for $k>0$.
- The curve winds around the cylinder.

## Intersection of Surfaces

To parameterize the intersection of two surfaces:

1. Substitute one surface equation into the other.
2. Parameterize the resulting equation.
3. Recover the remaining coordinate.

### Example

Sphere and plane:

$$
x^2+y^2+z^2=1,\qquad z=\sqrt3y
$$

Substitute:

$$
x^2+y^2+3y^2=1
$$

$$
x^2+4y^2=1
$$

The projection onto the $xy$-plane is an ellipse.

$$
x=\cos t,\qquad y=\frac12\sin t
$$

$$
z=\sqrt3y=\frac{\sqrt3}{2}\sin t
$$

Therefore,

$$
\boxed{
\mathbf g(t)=
\left(\cos t,\frac12\sin t,\frac{\sqrt3}{2}\sin t\right)
}
$$

where $0\leq t\leq2\pi$.

## Non-Unique Parameterization

For $y=x^2$, where $0\leq x\leq4$:

| Parameterization | Domain |
|---|---|
| $(t,t^2)$ | $0\leq t\leq4$ |
| $(5t,25t^2)$ | $0\leq t\leq4/5$ |
| $(\sqrt t,t)$ | $0\leq t\leq16$ |
| $(4\sin t,16\sin^2t)$ | $0\leq t\leq\pi/2$ |

All describe the same geometric curve.

## Physical Interpretation

| Quantity | Formula |
|---|---|
| Position | $\mathbf g(t)$ |
| Velocity / tangent vector | $\mathbf g'(t)$ |
| Speed | $\|\mathbf g'(t)\|$ |

$$
\mathbf g'(t)=(x'(t),y'(t),z'(t))
$$

$$
\boxed{
\|\mathbf g'(t)\|=
\sqrt{x'(t)^2+y'(t)^2+z'(t)^2}
}
$$

## Arc Length

For a parametric curve $\mathbf g(t)$:

$$
ds=\|\mathbf g'(t)\|dt
$$

$$
\boxed{
s=\int_a^b\|\mathbf g'(t)\|dt
}
$$

Interpretation: distance is the integral of speed.

### Example: Helix

$$
\mathbf g(t)=(b\cos t,b\sin t,kt),
\quad 0\leq t\leq4\pi
$$

$$
\mathbf g'(t)=(-b\sin t,b\cos t,k)
$$

$$
\|\mathbf g'(t)\|
=\sqrt{b^2\sin^2t+b^2\cos^2t+k^2}
=\sqrt{b^2+k^2}
$$

Therefore,

$$
\boxed{
s=\int_0^{4\pi}\sqrt{b^2+k^2}\,dt
=4\pi\sqrt{b^2+k^2}
}
$$

## Parametric Surfaces

A surface requires two independent parameters.

$$
\boxed{
\mathbf g(u,v)=(x(u,v),y(u,v),z(u,v))
}
$$

$$
\mathbf g:D_{uv}\subseteq\mathbb R^2\rightarrow\mathbb R^3
$$

- Two inputs, three outputs.
- $(u,v)$ belongs to the parameter domain $D_{uv}$.

### Sphere

For a sphere of radius $R$:

$$
x^2+y^2+z^2=R^2
$$

Using spherical coordinates with constant $\rho=R$:

$$
\boxed{
\mathbf g(\phi,\theta)=
(R\sin\phi\cos\theta,
R\sin\phi\sin\theta,
R\cos\phi)
}
$$

$$
0\leq\phi\leq\pi,\qquad
0\leq\theta\leq2\pi
$$

- $\phi$: angle measured from the positive $z$-axis.
- $\theta$: angle measured from the positive $x$-axis in the $xy$-plane.

### Cylinder

For a cylinder along the $y$-axis:

$$
x^2+z^2=b^2,\qquad -l\leq y\leq l
$$

$$
\boxed{\mathbf g(u,v)=(b\cos u,v,b\sin u)}
$$

$$
0\leq u\leq2\pi,\qquad -l\leq v\leq l
$$

## Grid Curves

Grid curves are obtained by holding one parameter constant while varying the other.

$$
\boxed{
\mathbf g(u_0,v),\qquad
\mathbf g(u,v_0)
}
$$

| Surface | First grid curve | Second grid curve |
|---|---|---|
| Sphere | Latitude circles | Meridians |
| Cylinder | Straight lines | Circles |

For the cylinder above:

- $u$ constant: straight line parallel to the $y$-axis.
- $v$ constant: circle parallel to the $xz$-plane.

## Curves vs. Surfaces

| Property | Curve | Surface |
|---|---|---|
| Parameters | One ($t$) | Two ($u,v$) |
| Dimension | 1D | 2D |
| Mapping | $\mathbb R\to\mathbb R^3$ | $\mathbb R^2\to\mathbb R^3$ |
| Example | Helix | Cylinder |

> [!important] Key Takeaways
> - Parameterizations are not unique.
> - Differentiate position to obtain the tangent vector.
> - Integrate speed to obtain arc length.
> - A curve requires one parameter; a surface requires two.
> - Fix one parameter to obtain a grid curve.
> - Always check the axis of a cylinder before parameterizing.