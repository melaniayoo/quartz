---
title: Divergence, Curl and Radial Fields
---

## Generalizing Green's Theorem

Green's theorem generalizes to 3D in two ways:

| Theorem | Relationship |
|---|---|
| Green's Theorem | Closed line integral ↔ Double integral |
| Divergence Theorem | Closed surface integral ↔ Triple integral |
| Stokes' Theorem | Closed line integral ↔ Surface integral |

These generalizations introduce two derivatives of vector fields:
**divergence** and **curl**.

## Nabla Operator

The vector differential operator $\nabla$ (nabla or del):

$$
\nabla=
\left(
\frac{\partial}{\partial x},
\frac{\partial}{\partial y},
\frac{\partial}{\partial z}
\right)
$$

For a scalar field $f$, the gradient is

$$
\boxed{
\nabla f=(f_x,f_y,f_z)
}
$$

For a vector field $\mathbf F=(P,Q,R)$, there are
nine first-order partial derivatives.

## Divergence

The divergence is obtained using the dot product:

$$
\boxed{
\nabla\cdot\mathbf F
=
\frac{\partial P}{\partial x}
+\frac{\partial Q}{\partial y}
+\frac{\partial R}{\partial z}
}
$$

- Input: vector field.
- Output: scalar field.
- Measures local net outward flow per unit volume.

If

$$
\nabla\cdot\mathbf F=0
$$

the field is called **incompressible** or **solenoidal**.

## Curl

The curl is obtained using the cross product:

$$
\nabla\times\mathbf F=
\begin{vmatrix}
\mathbf i&\mathbf j&\mathbf k\\
\frac{\partial}{\partial x}&
\frac{\partial}{\partial y}&
\frac{\partial}{\partial z}\\
P&Q&R
\end{vmatrix}
$$

$$
\boxed{
\nabla\times\mathbf F=
(R_y-Q_z,\ P_z-R_x,\ Q_x-P_y)
}
$$

- Input: vector field.
- Output: vector field.
- Measures local circulation (rotation).

If

$$
\nabla\times\mathbf F=\mathbf0
$$

the field is called **irrotational**.

### Curl in 2D

For $\mathbf F=(P(x,y),Q(x,y),0)$:

$$
\boxed{
\nabla\times\mathbf F=(0,0,Q_x-P_y)
}
$$

The $z$-component is the vorticity from Green's theorem.

| Vorticity | Rotation |
|---|---|
| $Q_x-P_y>0$ | CCW |
| $Q_x-P_y<0$ | CW |
| $Q_x-P_y=0$ | No local rotation |

## Gradient vs. Divergence vs. Curl

| Operation | Input | Output |
|---|---|---|
| $\nabla f$ | Scalar | Vector |
| $\nabla\cdot\mathbf F$ | Vector | Scalar |
| $\nabla\times\mathbf F$ | Vector | Vector |

> [!warning]
> Divergence and curl cannot be applied directly to
> scalar fields. The nabla operator must act on a function.

## Example: Computing Divergence and Curl

Given

$$
\mathbf F=(xy,y^2+z,x^2)
$$

Divergence:

$$
\nabla\cdot\mathbf F=y+2y+0
$$

$$
\boxed{\nabla\cdot\mathbf F=3y}
$$

Curl:

$$
\begin{aligned}
\nabla\times\mathbf F
&=(0-1,\ 0-2x,\ 0-x)\\
&=\boxed{(-1,-2x,-x)}
\end{aligned}
$$

## Radial Fields

Define the position vector and its magnitude:

$$
\mathbf r=(x,y,z)
$$

$$
r=\lVert\mathbf r\rVert=\sqrt{x^2+y^2+z^2}
$$

A radial field has the form

$$
\boxed{\mathbf F=f(r)\mathbf r}
$$

Properties:
- Points directly toward or away from the origin.
- Magnitude depends only on distance from the origin.
- $f(r)>0$: outward field.
- $f(r)<0$: inward field.

Example: normalized electric field of a point charge.

$$
\mathbf F=\frac{\mathbf r}{r^3}
=\frac{(x,y,z)}{(x^2+y^2+z^2)^{3/2}}
$$

Here,

$$
f(r)=\frac1{r^3}
$$

The field is undefined at $r=0$.

## Product Rules for Divergence and Curl

Let $f$ be a scalar field and $\mathbf G$ be a vector field.

### Divergence Product Rule

$$
\boxed{
\nabla\cdot(f\mathbf G)
=\nabla f\cdot\mathbf G
+f(\nabla\cdot\mathbf G)
}
$$

### Curl Product Rule

$$
\boxed{
\nabla\times(f\mathbf G)
=\nabla f\times\mathbf G
+f(\nabla\times\mathbf G)
}
$$

## Useful Radial Field Identities

For $r>0$:

$$
\nabla r=\frac{\mathbf r}{r}
$$

$$
\nabla f(r)=f'(r)\frac{\mathbf r}{r}
$$

$$
\nabla\cdot\mathbf r=3,
\qquad
\nabla\times\mathbf r=\mathbf0
$$

### Divergence of a Radial Field

Using the product rule:

$$
\begin{aligned}
\nabla\cdot(f(r)\mathbf r)
&=\nabla f(r)\cdot\mathbf r
+f(r)(\nabla\cdot\mathbf r)\\
&=rf'(r)+3f(r)
\end{aligned}
$$

$$
\boxed{\nabla\cdot(f(r)\mathbf r)=rf'(r)+3f(r)}
$$

### Curl of a Radial Field

$$
\begin{aligned}
\nabla\times(f(r)\mathbf r)
&=\nabla f(r)\times\mathbf r
+f(r)(\nabla\times\mathbf r)\\
&=\mathbf0
\end{aligned}
$$

$$
\boxed{\nabla\times(f(r)\mathbf r)=\mathbf0}
$$

### Common Radial Fields

For $r>0$:

| Field | Divergence | Curl |
|---|---|---|
| $\mathbf r$ | $3$ | $\mathbf0$ |
| $\mathbf r/r$ | $2/r$ | $\mathbf0$ |
| $\mathbf r/r^2$ | $1/r^2$ | $\mathbf0$ |
| $\mathbf r/r^3$ | $0$ | $\mathbf0$ |
| $r^n\mathbf r$ | $(n+3)r^n$ | $\mathbf0$ |

> [!important] Exam Tips
> - Gradient: scalar → vector.
> - Divergence: vector → scalar.
> - Curl: vector → vector.
> - Divergence measures local net outward flow.
> - Curl measures local rotation.
> - Zero divergence means solenoidal.
> - Zero curl means irrotational.
> - Distinguish $\mathbf r$ (vector) from $r$ (scalar).
> - Use product rules to simplify radial field calculations.
> - Always check for singularities at the origin.