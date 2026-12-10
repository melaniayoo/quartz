---
title: Contour Integration
---

## Orthogonal Level Curves

If $f(z)=u(x,y)+iv(x,y)$ is analytic, then the level
curves

$$
u(x,y)=c_1,\qquad v(x,y)=c_2
$$

intersect orthogonally wherever $f'(z)\neq0$.

### Proof Using CRE

Implicitly differentiate $u(x,y)=c_1$:

$$
u_x+u_y\frac{dy}{dx}=0
$$

Slope of the $u$ level curve:

$$
m_u=-\frac{u_x}{u_y}
$$

Similarly, for the $v$ level curve:

$$
m_v=-\frac{v_x}{v_y}
$$

Using CRE:

$$
u_x=v_y,\qquad u_y=-v_x
$$

we obtain

$$
m_v=\frac{u_y}{u_x}
$$

Therefore, when both slopes are finite,

$$
\boxed{m_um_v=-1}
$$

The slopes are negative reciprocals, so the curves
intersect at right angles.

## Orthogonal Trajectories

To find a family of curves orthogonal to $u(x,y)=C$:

1. Check whether $u$ is harmonic.
2. Find its harmonic conjugate $v$ using CRE.
3. Set $v(x,y)=K$ to obtain the orthogonal family.

### Example

Find the orthogonal trajectories of

$$
(x-1)^2-y^2=C
$$

Let

$$
u(x,y)=(x-1)^2-y^2
$$

Check harmonicity:

$$
u_{xx}+u_{yy}=2-2=0
$$

Apply CRE:

$$
v_y=u_x=2(x-1)
$$

$$
v_x=-u_y=2y
$$

Integrate with respect to $x$:

$$
v=2xy+g(y)
$$

Differentiate and compare:

$$
v_y=2x+g'(y)=2x-2
$$

$$
g'(y)=-2\implies g(y)=-2y+C_0
$$

Therefore,

$$
v(x,y)=2y(x-1)+C_0
$$

The orthogonal family is

$$
\boxed{2y(x-1)=K}
$$

Equivalently, $y(x-1)=K_1$.

## Cauchy-Riemann Equations in Polar Form

Recall:

$$
x=r\cos\theta,\qquad y=r\sin\theta
$$

Using the chain rule:

$$
u_r=u_x\cos\theta+u_y\sin\theta
$$

$$
u_\theta=-ru_x\sin\theta+ru_y\cos\theta
$$

Similarly for $v$.

The polar CRE are

$$
\boxed{
u_r=\frac1r v_\theta,\qquad
\frac1r u_\theta=-v_r
}
$$

where $r>0$.

### Cartesian vs. Polar CRE

| Cartesian | Polar |
|---|---|
| $u_x=v_y$ | $u_r=v_\theta/r$ |
| $u_y=-v_x$ | $u_\theta/r=-v_r$ |

Use polar CRE when the function is expressed in terms
of $r$ and $\theta$.

## Conformal Mapping and Electrostatics

A conformal mapping preserves local angles.

An analytic function $w=f(z)$ is conformal wherever
$f'(z)\neq0$.

In charge-free electrostatic regions, the potential
satisfies Laplace's equation:

$$
\boxed{\phi_{xx}+\phi_{yy}=0}
$$

A conformal mapping transforms a complicated domain
$D$ into a simpler domain $D'$.

$$
z=x+iy\longmapsto w=u+iv
$$

The transformed potential

$$
\Phi(u,v)=\phi(x(u,v),y(u,v))
$$

also satisfies Laplace's equation:

$$
\boxed{\Phi_{uu}+\Phi_{vv}=0}
$$

This allows electrostatic problems to be solved in
simpler geometries.

## Laplace's Equation in Polar Coordinates

$$
\boxed{
\nabla^2\Phi
=
\Phi_{rr}
+\frac1r\Phi_r
+\frac1{r^2}\Phi_{\theta\theta}
=0
}
$$

### Four Simplified Domains

| Domain | Dependence | Potential |
|---|---|---|
| Vertical strip | $\Phi(u)$ | $Au+B$ |
| Horizontal strip | $\Phi(v)$ | $Av+B$ |
| Concentric annulus | $\Phi(r)$ | $A\ln r+B$ |
| Angular wedge | $\Phi(\theta)$ | $A\theta+B$ |

The constants $A,B$ are determined by boundary conditions.

### Radial Symmetry

If there is no angular dependence:

$$
\Phi_{\theta\theta}=0
$$

Laplace's equation becomes

$$
\Phi_{rr}+\frac1r\Phi_r=0
$$

whose general solution is

$$
\boxed{\Phi(r)=A\ln r+B}
$$

### Angular Dependence Only

If there is no radial dependence:

$$
\frac1{r^2}\Phi_{\theta\theta}=0
$$

Therefore,

$$
\boxed{\Phi(\theta)=A\theta+B}
$$

## Contour Integration

A contour integral integrates a complex function along
a path $C$ in the complex plane.

$$
\int_C f(z)\,dz
$$

Let

$$
f(z)=u+iv,\qquad dz=dx+i\,dy
$$

Expanding:

$$
(u+iv)(dx+i\,dy)
=(u\,dx-v\,dy)+i(v\,dx+u\,dy)
$$

Therefore,

$$
\boxed{
\int_C f(z)\,dz
=
\int_C(u\,dx-v\,dy)
+i\int_C(v\,dx+u\,dy)
}
$$

A complex contour integral consists of two real
vector line integrals.

| Component | Corresponding vector field |
|---|---|
| Real part | $(u,-v)$ |
| Imaginary part | $(v,u)$ |

## Contour Integration by Parameterization

If

$$
z=z(t),\qquad a\leq t\leq b
$$

then

$$
dz=z'(t)\,dt
$$

and

$$
\boxed{
\int_C f(z)\,dz
=\int_a^b f(z(t))z'(t)\,dt
}
$$

## Example: Integrating $z^2$ Along Different Paths

Evaluate

$$
\int_C z^2\,dz
$$

from $z=0$ to $z=1+i$.

First,

$$
z^2=x^2-y^2+2xyi
$$

$$
u=x^2-y^2,\qquad v=2xy
$$

### Path 1: Straight Line $y=x$

Along this path:

$$
dy=dx,\qquad u=0,\qquad v=2x^2
$$

Therefore,

$$
\begin{aligned}
\int_{C_1}z^2\,dz
&=\int_0^1-2x^2\,dx
+i\int_0^1 2x^2\,dx\\
&=\boxed{-\frac23+\frac23i}
\end{aligned}
$$

### Path 2: Piecewise Path

$$
0\longrightarrow1\longrightarrow1+i
$$

First segment ($y=0$):

$$
\int_{C_3}z^2\,dz
=\int_0^1x^2\,dx=\frac13
$$

Second segment ($x=1$):

$$
u=1-y^2,\qquad v=2y,\qquad dx=0
$$

$$
\begin{aligned}
\int_{C_4}z^2\,dz
&=-\int_0^1 2y\,dy
+i\int_0^1(1-y^2)\,dy\\
&=-1+\frac23i
\end{aligned}
$$

Add both segments:

$$
\boxed{
\int_{C_2}z^2\,dz
=-\frac23+\frac23i
}
$$

Both paths give the same result.

## Contour Integration Using Antiderivatives

If $F'(z)=f(z)$ and $F$ is an antiderivative on
a domain containing the contour, then

$$
\boxed{
\int_C f(z)\,dz=F(z_2)-F(z_1)
}
$$

For the previous example:

$$
\int_0^{1+i}z^2\,dz
=\left[\frac{z^3}{3}\right]_0^{1+i}
$$

$$
=\frac{(1+i)^3}{3}
$$

$$
\boxed{-\frac23+\frac23i}
$$

This is much simpler than integrating along
each path separately.

## Contour Integration Shortcuts

| Path condition | Simplification |
|---|---|
| Horizontal line $y=c$ | $dy=0$ |
| Vertical line $x=c$ | $dx=0$ |
| Diagonal line $y=x$ | $dy=dx$ |
| Piecewise contour | Add individual integrals |
| Antiderivative exists | Evaluate endpoints only |

> [!important] Exam Tips
> - Orthogonal trajectories: find the harmonic conjugate.
> - Orthogonal slopes are negative reciprocals.
> - CRE in polar form contain factors of $1/r$.
> - Conformal mappings preserve local angles.
> - For contour integration, remember $dz=dx+i\,dy$.
> - Use antiderivatives whenever possible.
> - Path independence requires an antiderivative on
>   the relevant domain.
> - Analyticity alone does not guarantee global path
>   independence on a domain containing holes.