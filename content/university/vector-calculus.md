---
title: Vector Calculus
---

## Introduction

Vector calculus combines linear algebra and calculus to study vector functions, derivatives, and integrals.

### Laws of Electromagnetism

- **Gauss's Law:** Electric flux through a closed surface is proportional to the enclosed charge.
- **Faraday's Law:** Electric field circulation equals the negative time rate of change of magnetic flux.
- **Gauss's Law for Magnetism:** Magnetic flux through any closed surface is zero.
- **Ampère-Maxwell Law:** Magnetic field circulation depends on electric current and changing electric flux.

These laws are expressed mathematically using **Maxwell's equations**.

## Linear Algebra Review

### Dot Product

$$
\mathbf a\cdot\mathbf b
=a_1b_1+a_2b_2+a_3b_3
=\|\mathbf a\|\|\mathbf b\|\cos\theta
$$

- Output: scalar
- $\mathbf a\cdot\mathbf a=\|\mathbf a\|^2$
- $\mathbf a\cdot\mathbf b=0$ for orthogonal vectors
- Positive for acute angles
- Negative for obtuse angles

### Cross Product

$$
\mathbf a\times\mathbf b=
\begin{vmatrix}
\mathbf i&\mathbf j&\mathbf k\\
a_1&a_2&a_3\\
b_1&b_2&b_3
\end{vmatrix}
$$

$$
\|\mathbf a\times\mathbf b\|
=\|\mathbf a\|\|\mathbf b\|\sin\theta
$$

- Output: vector perpendicular to both vectors
- $\mathbf a\times\mathbf a=\mathbf 0$
- $\mathbf a\times\mathbf b=-\mathbf b\times\mathbf a$
- $(c\mathbf a)\times(d\mathbf b)=cd(\mathbf a\times\mathbf b)$
- $\mathbf a\cdot(\mathbf a\times\mathbf b)=0$
- Area of parallelogram: $A=\|\mathbf a\times\mathbf b\|$

### Valid Vector Operations

| Operation | Output |
|---|---|
| $(\mathbf a\times\mathbf b)\cdot\mathbf c$ | Scalar |
| $(\mathbf a\cdot\mathbf b)\mathbf c$ | Vector |
| $(\mathbf a\cdot\mathbf b)\times\mathbf c$ | Undefined |
| $\mathbf a\cdot\mathbf b\cdot\mathbf c$ | Undefined |
| $\mathbf a\times\mathbf b\times\mathbf c$ | Requires brackets |
| $\mathbf a\cdot\mathbf b\times\mathbf c$ | Use brackets |

### Equation of a Plane

A plane passing through $\mathbf x_0$ with normal vector $\mathbf n$:

$$
\boxed{\mathbf n\cdot(\mathbf x-\mathbf x_0)=0}
$$

For the plane

$$
ax+by+cz=d
$$

Normal vector:

$$
\mathbf n=(a,b,c)
$$

Unit normal vector:

$$
\boxed{
\hat{\mathbf n}=
\frac{(a,b,c)}{\sqrt{a^2+b^2+c^2}}
}
$$

## Parametric Curves

A curve can be represented in three forms.

| Form | Unit circle example |
|---|---|
| Explicit | $y=\pm\sqrt{1-x^2}$ |
| Implicit | $x^2+y^2=1$ |
| Parametric | $x=\cos t,\ y=\sin t$ |

### General Parametric Curve

$$
\boxed{
\mathbf g(t)=(x(t),y(t),z(t)),
\quad a\leq t\leq b
}
$$

$$
\mathbf g:\mathbb R\rightarrow\mathbb R^3
$$

- One input: parameter $t$
- Three outputs: $x(t),y(t),z(t)$
- Represents the path of a particle.
- Increasing $t$ determines the orientation.

### Example: Unit Circle

$$
\mathbf g(t)=(\cos t,\sin t),
\quad 0\leq t\leq2\pi
$$

| $t$ | $(x,y)$ |
|---|---|
| $0$ | $(1,0)$ |
| $\pi/2$ | $(0,1)$ |
| $\pi$ | $(-1,0)$ |
| $3\pi/2$ | $(0,-1)$ |
| $2\pi$ | $(1,0)$ |

Orientation: **Counterclockwise (CCW)**.

Verification:

$$
x^2+y^2=\cos^2t+\sin^2t=1
$$

> [!important] Key Takeaways
> - Dot product produces a scalar.
> - Cross product produces a perpendicular vector.
> - A normal vector is not necessarily a unit normal vector.
> - Parametric curves describe both position and orientation.
> - Cross products are not associative; use brackets.