---
title: Field Lines and Line Integrals
---

## Field Lines

Field lines are curves that are tangent to a vector field $\mathbf F$ at every point.

For a parametric curve $\mathbf g(t)$:

$$
\boxed{\mathbf g'(t)=\mathbf F(\mathbf g(t))}
$$

### Field Lines in 2D

Given

$$
\mathbf F(x,y)=(F_1(x,y),F_2(x,y))
$$

the components satisfy

$$
\frac{dx}{dt}=F_1,\qquad
\frac{dy}{dt}=F_2
$$

Using the chain rule:

$$
\boxed{
\frac{dy}{dx}
=\frac{dy/dt}{dx/dt}
=\frac{F_2}{F_1}
}
$$

where $F_1\neq0$.

Solve this differential equation to obtain the field lines.

### Example

Given

$$
\mathbf F=(y,-x)
$$

$$
\frac{dy}{dx}=-\frac{x}{y}
$$

Separate variables and integrate:

$$
y\,dy=-x\,dx
$$

$$
\frac{y^2}{2}=-\frac{x^2}{2}+C
$$

Therefore,

$$
\boxed{x^2+y^2=D}
$$

The field lines are circles centered at the origin.

To determine orientation, evaluate the vector field at a convenient point:

$$
\mathbf F(1,0)=(0,-1)
$$

The vector points downward on the right side of the circle.

**Orientation: Clockwise (CW).**

## Visualizing Vector Fields

For $\mathbf F=(F_1,F_2)$:

| Condition | Direction |
|---|---|
| $F_1>0$ | Right |
| $F_1<0$ | Left |
| $F_2>0$ | Up |
| $F_2<0$ | Down |
| $F_1=0$ | No horizontal component |
| $F_2=0$ | No vertical component |

Magnitude:

$$
\boxed{\lVert\mathbf F\rVert=\sqrt{F_1^2+F_2^2}}
$$

### Common Vector Fields

| Vector field | Behaviour |
|---|---|
| $(x,y)$ | Source: outward flow |
| $(-x,-y)$ | Sink: inward flow |
| $(y,-x)$ | Clockwise rotation |
| $(-y,x)$ | Counterclockwise rotation |
| $(x,-y)$ | Saddle field |
| $(y,0)$ | Horizontal shear flow |

For $\mathbf F=(y,0)$:

- No vertical component.
- Flow speed increases with distance from the $x$-axis.
- Flow is rightward for $y>0$ and leftward for $y<0$.
- A small floating object tends to rotate clockwise.

## Line Integrals

Also called **path integrals**.

Two types:
- Line integral of a scalar field.
- Line integral of a vector field.

## Line Integral of a Scalar Field

Given a curve

$$
C:\mathbf x=\mathbf g(t),\qquad a\leq t\leq b
$$

the arc length element is

$$
ds=\lVert\mathbf g'(t)\rVert dt
$$

### Formula

$$
\boxed{
\int_C f\,ds
=\int_a^b f(\mathbf g(t))
\lVert\mathbf g'(t)\rVert dt
}
$$

### Physical Interpretation

| Scalar field $f$ | Integral represents |
|---|---|
| $f=1$ | Arc length |
| Linear mass density ($\mathrm{kg/m}$) | Total mass |
| Linear charge density ($\mathrm{C/m}$) | Total charge |

### Example: Mass of a Quarter-Circle Wire

Given

$$
x^2+y^2=a^2,\qquad f(x,y)=x+y
$$

Parameterize the first-quadrant arc:

$$
\mathbf g(t)=(a\cos t,a\sin t),
\quad 0\leq t\leq\frac{\pi}{2}
$$

Substitute into the scalar field:

$$
f(\mathbf g(t))=a(\cos t+\sin t)
$$

Differentiate:

$$
\mathbf g'(t)=(-a\sin t,a\cos t)
$$

$$
\lVert\mathbf g'(t)\rVert=a
$$

Therefore,

$$
M=\int_0^{\pi/2}a^2(\cos t+\sin t)\,dt
$$

$$
\boxed{M=2a^2}
$$

## Line Integral of a Vector Field

Given

$$
\mathbf F=(P,Q,R)
$$

the line integral is written as

$$
\int_C\mathbf F\cdot d\mathbf x
=\int_C P\,dx+Q\,dy+R\,dz
$$

Since

$$
d\mathbf x=\mathbf g'(t)\,dt
$$

we obtain:

### Formula

$$
\boxed{
\int_C\mathbf F\cdot d\mathbf x
=\int_a^b
\mathbf F(\mathbf g(t))\cdot\mathbf g'(t)\,dt
}
$$

### Physical Interpretation: Work

The dot product projects the force onto the direction of motion.

$$
dW=\mathbf F\cdot d\mathbf x
$$

$$
\boxed{W=\int_C\mathbf F\cdot d\mathbf x}
$$

Units:

$$
\mathrm{N\cdot m}=\mathrm{J}
$$

- Force parallel to motion: positive work.
- Force opposite to motion: negative work.
- Force perpendicular to motion: zero work.

### Special Cases

Constant force along a straight line:

$$
W=\mathbf F\cdot(\mathbf x_b-\mathbf x_a)
$$

Variable force along the $x$-axis:

$$
W=\int_a^b\mathbf F(x)\cdot\mathbf i\,dx
$$

## Scalar vs. Vector Line Integrals

| Property | Scalar field | Vector field |
|---|---|---|
| Notation | $\int_C f\,ds$ | $\int_C\mathbf F\cdot d\mathbf x$ |
| Field output | Scalar | Vector |
| Operation | Multiplication | Dot product |
| Curve derivative | $\lVert\mathbf g'(t)\rVert$ | $\mathbf g'(t)$ |
| Result | Scalar | Scalar |
| Interpretation | Mass, charge, length | Work |
| Orientation dependent | No | Yes |

### Effect of Reversing Orientation

Scalar line integral:

$$
\int_{-C}f\,ds=\int_C f\,ds
$$

Vector line integral:

$$
\int_{-C}\mathbf F\cdot d\mathbf x
=-\int_C\mathbf F\cdot d\mathbf x
$$

## Solving Procedure

1. Parameterize the curve $\mathbf g(t)$.
2. Determine parameter bounds $a\leq t\leq b$.
3. Substitute $\mathbf g(t)$ into the field.
4. Calculate $\mathbf g'(t)$.
5. Use magnitude for scalar fields or dot product for vector fields.
6. Integrate with respect to $t$.

> [!important] Exam Tips
> - Field lines: solve $dy/dx=F_2/F_1$.
> - Determine CW or CCW by evaluating the field at a convenient point.
> - Scalar line integral uses the magnitude of the tangent vector.
> - Vector line integral uses the tangent vector itself.
> - Both types of line integrals produce scalars.
> - Reversing orientation changes the sign of a vector line integral, but not a scalar line integral.