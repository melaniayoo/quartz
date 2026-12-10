---
title: Conservative Fields and Green's Theorem
---

## Line Integrals Review

For a curve $C:\mathbf x=\mathbf g(t)$, $a\leq t\leq b$:

### Scalar Field

$$
\boxed{
\int_C f\,ds
=\int_a^b f(\mathbf g(t))
\lVert\mathbf g'(t)\rVert\,dt
}
$$

Used for mass, charge, and arc length.

### Vector Field

$$
\boxed{
\int_C\mathbf F\cdot d\mathbf x
=\int_a^b\mathbf F(\mathbf g(t))
\cdot\mathbf g'(t)\,dt
}
$$

Used for work and circulation.

If $\mathbf F=(P,Q,R)$:

$$
\int_C\mathbf F\cdot d\mathbf x
=\int_C P\,dx+Q\,dy+R\,dz
$$

## Path Dependence

Consider the vector field

$$
\mathbf F=(y,kx)
$$

Three different paths from $(0,0)$ to $(1,1)$:

| Path | Parameterization ($0\leq t\leq1$) | Line integral |
|---|---|---|
| Parabola $y=x^2$ | $(t,t^2)$ | $(1+2k)/3$ |
| Line $y=x$ | $(t,t)$ | $(1+k)/2$ |
| Piecewise path | $(0,t)$ then $(t,1)$ | $1$ |

In general, the integrals have different values.

However, when $k=1$:

$$
\mathbf F=(y,x)
$$

All three integrals equal $1$ because the field is
**conservative (path independent)**.

## Conservative Fields

A vector field is called a gradient field or conservative
field if there exists a scalar function $\phi$ such that

$$
\boxed{\mathbf F=\nabla\phi}
$$

The function $\phi$ is called the **scalar potential**.

Example:

$$
\mathbf F=(y,x)
$$

$$
\phi(x,y)=xy+C
$$

since

$$
\nabla\phi=(y,x)
$$

## Fundamental Theorem for Line Integrals

If $\mathbf F=\nabla\phi$ and $C$ is a curve from
point $A$ to point $B$, then

$$
\boxed{
\int_C\mathbf F\cdot d\mathbf x
=\phi(B)-\phi(A)
}
$$

- The integral depends only on the endpoints.
- No need to parameterize the curve.
- $\phi$ acts like an antiderivative of $\mathbf F$.

### Proof Using Chain Rule

$$
\begin{aligned}
\int_C\nabla\phi\cdot d\mathbf x
&=\int_a^b\nabla\phi(\mathbf g(t))
\cdot\mathbf g'(t)\,dt\\
&=\int_a^b\frac{d}{dt}\phi(\mathbf g(t))\,dt\\
&=\phi(\mathbf g(b))-\phi(\mathbf g(a))
\end{aligned}
$$

### Closed Curves

If $\mathbf F$ is conservative and $C$ is closed,
then $A=B$.

$$
\boxed{
\oint_C\mathbf F\cdot d\mathbf x=0
}
$$

> [!important]
> Conservative does not mean every line integral is zero.
> It means the integral is path independent.
> The integral is always zero for closed curves.

## Testing Whether a Field Is Conservative

Given

$$
\mathbf F=(P,Q)=\nabla\phi
$$

we have

$$
P=\frac{\partial\phi}{\partial x},
\qquad
Q=\frac{\partial\phi}{\partial y}
$$

By equality of continuous mixed partial derivatives:

$$
\boxed{
\frac{\partial Q}{\partial x}
=\frac{\partial P}{\partial y}
}
$$

| Condition | Conclusion |
|---|---|
| $Q_x\neq P_y$ | Not conservative |
| $Q_x=P_y$ | Conservative on a simply connected domain, assuming continuous partial derivatives |

> [!warning]
> Equal cross-partials alone do not guarantee a conservative
> field if the domain contains holes or singularities.

## Finding the Scalar Potential

Given $\mathbf F=(P,Q)$:

1. Check whether $Q_x=P_y$.
2. Integrate $P$ with respect to $x$.
3. Add an arbitrary function $g(y)$.
4. Differentiate the result with respect to $y$.
5. Compare with $Q$ and solve for $g(y)$.

### Example

$$
\mathbf F=(2xe^y+y,\ x^2e^y+x-2y)
$$

Check:

$$
P_y=2xe^y+1=Q_x
$$

Integrate the first component:

$$
\phi=\int(2xe^y+y)\,dx
$$

$$
\phi=x^2e^y+xy+g(y)
$$

Differentiate with respect to $y$:

$$
\phi_y=x^2e^y+x+g'(y)
$$

Compare with $Q$:

$$
g'(y)=-2y
$$

$$
g(y)=-y^2+C
$$

Therefore,

$$
\boxed{\phi=x^2e^y+xy-y^2+C}
$$

### Evaluating the Line Integral

For a quarter-circle from $(1,0)$ to $(0,1)$:

$$
\begin{aligned}
\int_C\mathbf F\cdot d\mathbf x
&=\phi(0,1)-\phi(1,0)\\
&=-1-1\\
&=\boxed{-2}
\end{aligned}
$$

No parameterization is necessary.

## Equipotentials

Equipotentials are level curves or level surfaces
of the scalar potential.

In 2D:

$$
\phi(x,y)=c
$$

In 3D:

$$
\phi(x,y,z)=c
$$

Since the gradient is perpendicular to level curves
and level surfaces:

$$
\boxed{
\mathbf F=\nabla\phi
\perp \text{equipotentials}
}
$$

| Charge distribution | Equipotentials | Electric field lines |
|---|---|---|
| Point charge | Concentric spheres | Radial lines |
| Infinite straight line charge | Concentric cylinders | Radial lines perpendicular to the charge axis |

For electrostatic fields:

$$
\mathbf E=-\nabla V
$$

Electric fields are perpendicular to equipotential surfaces
and point toward decreasing voltage.

## Green's Theorem

Converts a closed line integral in 2D into a double
integral over its enclosed region.

For $\mathbf F=(P,Q)$:

$$
\boxed{
\oint_{\partial D}\mathbf F\cdot d\mathbf x
=
\iint_D
\left(
\frac{\partial Q}{\partial x}
-\frac{\partial P}{\partial y}
\right)dA
}
$$

Equivalently,

$$
\oint_{\partial D}P\,dx+Q\,dy
=\iint_D(Q_x-P_y)\,dA
$$

### Conditions

- $C=\partial D$ is a simple, closed, piecewise smooth curve.
- Positive orientation is counterclockwise (CCW).
- $P$ and $Q$ have continuous first partial derivatives
  on an open region containing $D$ and its boundary.

### Orientation

| Orientation | Formula |
|---|---|
| Counterclockwise (CCW) | $\iint_D(Q_x-P_y)\,dA$ |
| Clockwise (CW) | $-\iint_D(Q_x-P_y)\,dA$ |

### Connection to Conservative Fields

If

$$
Q_x-P_y=0
$$

then, provided Green's theorem applies,

$$
\oint_C\mathbf F\cdot d\mathbf x=0
$$

## Green's Theorem Example

Given

$$
\mathbf F=(xy,2xy)
$$

and a CCW triangular curve with vertices

$$
(0,0),\quad(1,0),\quad(0,1)
$$

Calculate the partial derivatives:

$$
Q_x=2y,\qquad P_y=x
$$

$$
Q_x-P_y=2y-x
$$

Region bounds:

$$
0\leq x\leq1,\qquad
0\leq y\leq1-x
$$

Apply Green's theorem:

$$
\begin{aligned}
\oint_C\mathbf F\cdot d\mathbf x
&=\int_0^1\int_0^{1-x}(2y-x)\,dy\,dx\\
&=\int_0^1(1-3x+2x^2)\,dx\\
&=\boxed{\frac16}
\end{aligned}
$$

Instead of parameterizing all three edges separately,
Green's theorem requires only one double integral.

## Choosing the Integration Method

| Situation | Method |
|---|---|
| Scalar line integral | Parameterization with $\lVert\mathbf g'(t)\rVert$ |
| General vector line integral | Parameterization with dot product |
| Conservative field, open curve | Fundamental Theorem for Line Integrals |
| Conservative field, closed curve | Integral equals zero |
| Nonconservative field, closed planar curve | Green's theorem |
| Piecewise curve | Sum the integrals of individual segments |

> [!important] Exam Tips
> - Always check whether the field is conservative first.
> - Conservative fields require only the endpoints.
> - Simple does not necessarily mean closed.
> - For path independence questions, compare the endpoints.
> - Green's theorem requires a closed planar curve.
> - Remember $Q_x-P_y$, not $P_y-Q_x$.
> - Reverse the sign for clockwise orientation.
> - Check for singularities before applying a theorem.