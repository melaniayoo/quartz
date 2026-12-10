---
title: Stokes' Theorem and Maxwell's Equations
---

## Stokes' Theorem

Generalizes Green's theorem to surfaces in 3D.

$$
\boxed{
\oint_{\partial\Sigma}\mathbf F\cdot d\mathbf x
=
\iint_\Sigma(\nabla\times\mathbf F)
\cdot\hat{\mathbf n}\,dS
}
$$

- $\Sigma$: oriented surface.
- $\partial\Sigma$: closed boundary curve.
- $\hat{\mathbf n}$: unit normal.
- $\mathbf F$ must have continuous first partial derivatives
  on a neighborhood of the surface.

### Orientation: Right-Hand Rule

- Fingers: direction of the boundary curve.
- Thumb: direction of the normal vector.
- Reversing orientation changes the sign of the integral.

### Connection to Green's Theorem

For a surface in the $xy$-plane:

$$
\hat{\mathbf n}=(0,0,1)
$$

$$
\nabla\times\mathbf F=(0,0,Q_x-P_y)
$$

Therefore, Stokes' theorem reduces to Green's theorem:

$$
\oint_C\mathbf F\cdot d\mathbf x
=\iint_D(Q_x-P_y)\,dA
$$

## Interpretation of Curl

The component of curl in the normal direction represents
local circulation per unit area.

$$
\boxed{
\frac{\text{Circulation}}{\text{Area}}
\approx(\nabla\times\mathbf F)\cdot\hat{\mathbf n}
}
$$

| Normal relative to curl | Local circulation |
|---|---|
| Parallel | Maximum positive |
| Antiparallel | Maximum negative |
| Perpendicular | Zero |

Maximum magnitude of circulation per unit area:

$$
\lVert\nabla\times\mathbf F\rVert
$$

Stokes' theorem connects global circulation around a
boundary to the sum of local circulation over a surface.

## Example: Circulation Around a Circle

Given

$$
\mathbf F=(y,2z,3x)
$$

and a circle of radius $R$ in the plane

$$
x+2y-2z=1
$$

Choose the planar disk enclosed by the circle.

Normal vector of a plane $ax+by+cz=d$:

$$
\mathbf N=(a,b,c)
$$

Therefore,

$$
\hat{\mathbf n}=\frac13(1,2,-2)
$$

Calculate curl:

$$
\nabla\times\mathbf F=(-2,-3,-1)
$$

Dot product:

$$
(\nabla\times\mathbf F)\cdot\hat{\mathbf n}
=\frac{-2-6+2}{3}=-2
$$

Apply Stokes' theorem:

$$
\oint_C\mathbf F\cdot d\mathbf x
=\iint_\Sigma-2\,dS
$$

$$
\boxed{-2\pi R^2}
$$

This assumes the boundary orientation agrees with
the chosen normal.

> [!tip]
> When both curl and the unit normal are constant:
>
> $$
> \text{Circulation}
> =[(\nabla\times\mathbf F)\cdot\hat{\mathbf n}]A(\Sigma)
> $$

## Implications of Stokes' Theorem

For a sufficiently smooth vector field defined on
all of $\mathbb R^3$, the following are equivalent:

1. $\mathbf F$ is conservative.
2. $\mathbf F$ is irrotational.
3. Circulation around every closed curve is zero.

$$
\boxed{
\mathbf F=\nabla\phi
\iff
\nabla\times\mathbf F=\mathbf0
\iff
\oint_C\mathbf F\cdot d\mathbf x=0
\text{ for every closed }C
}
$$

### Important Vector Identities

Curl of a gradient:

$$
\boxed{\nabla\times(\nabla\phi)=\mathbf0}
$$

Divergence of a curl:

$$
\boxed{\nabla\cdot(\nabla\times\mathbf F)=0}
$$

## Scalar and Vector Potentials

### Scalar Potential

If $\mathbf F$ is irrotational:

$$
\nabla\times\mathbf F=\mathbf0
$$

then, under suitable domain conditions,

$$
\boxed{\mathbf F=\nabla\phi}
$$

where $\phi$ is the scalar potential.

The line integral is path independent:

$$
\int_C\mathbf F\cdot d\mathbf x
=\phi(B)-\phi(A)
$$

### Vector Potential

If $\mathbf F$ is solenoidal:

$$
\nabla\cdot\mathbf F=0
$$

then, under suitable domain conditions,

$$
\boxed{\mathbf F=\nabla\times\mathbf A}
$$

where $\mathbf A$ is the vector potential.

Using Stokes' theorem:

$$
\begin{aligned}
\iint_\Sigma\mathbf F\cdot\hat{\mathbf n}\,dS
&=\iint_\Sigma(\nabla\times\mathbf A)
\cdot\hat{\mathbf n}\,dS\\
&=\oint_{\partial\Sigma}\mathbf A\cdot d\mathbf x
\end{aligned}
$$

Thus, a surface integral can be replaced by a line integral.

## Surface Independence

If $\mathbf F=\nabla\times\mathbf A$ and two surfaces
share the same oriented boundary:

$$
\partial\Sigma_1=\partial\Sigma_2
$$

then

$$
\boxed{
\iint_{\Sigma_1}\mathbf F\cdot\hat{\mathbf n}_1\,dS
=
\iint_{\Sigma_2}\mathbf F\cdot\hat{\mathbf n}_2\,dS
}
$$

Choose the simplest surface with the same boundary.

### Example: Flux Through a Hemisphere

Given

$$
\mathbf F=(-x,y,1)
$$

and

$$
\Sigma:z=\sqrt{1-x^2-y^2}
$$

Check divergence:

$$
\nabla\cdot\mathbf F=-1+1+0=0
$$

Replace the hemisphere with its flat disk:

$$
\Sigma':x^2+y^2\leq1,\quad z=0
$$

Choose the upward normal to preserve the boundary orientation:

$$
\hat{\mathbf n}=(0,0,1)
$$

$$
\mathbf F\cdot\hat{\mathbf n}=1
$$

Therefore,

$$
\boxed{
\text{Flux}=\iint_{\Sigma'}1\,dS=\pi
}
$$

## Path Independence vs. Surface Independence

| Property | Path independence | Surface independence |
|---|---|---|
| Condition | $\nabla\times\mathbf F=\mathbf0$ | $\nabla\cdot\mathbf F=0$ |
| Potential | Scalar $\phi$ | Vector $\mathbf A$ |
| Representation | $\mathbf F=\nabla\phi$ | $\mathbf F=\nabla\times\mathbf A$ |
| Integral | Line integral | Surface flux |
| Same requirement | Same endpoints | Same oriented boundary |
| Simplification | $\phi(B)-\phi(A)$ | $\oint_{\partial\Sigma}\mathbf A\cdot d\mathbf x$ |

Assume sufficient smoothness and appropriate domain conditions.

## Summary of Integral Theorems

### Fundamental Theorem of Calculus

$$
\int_a^b f'(x)\,dx=f(b)-f(a)
$$

### Fundamental Theorem for Line Integrals

$$
\int_C\nabla\phi\cdot d\mathbf x
=\phi(B)-\phi(A)
$$

### Green's Theorem

$$
\oint_{\partial D}\mathbf F\cdot d\mathbf x
=\iint_D(Q_x-P_y)\,dA
$$

### Stokes' Theorem

$$
\oint_{\partial\Sigma}\mathbf F\cdot d\mathbf x
=\iint_\Sigma(\nabla\times\mathbf F)
\cdot\hat{\mathbf n}\,dS
$$

### Divergence Theorem

$$
\iint_{\partial\Omega}\mathbf F\cdot\hat{\mathbf n}\,dS
=\iiint_\Omega\nabla\cdot\mathbf F\,dV
$$

### When to Use Each Theorem

| Theorem | Geometry | Computes |
|---|---|---|
| Fundamental Theorem for Line Integrals | Curve with endpoints | Work |
| Green's | Closed planar curve | Circulation |
| Stokes' | Closed boundary curve in 3D | Circulation |
| Divergence | Closed surface | Outward flux |

## Maxwell's Equations

### 1. Gauss's Law (Electricity)

$$
\boxed{\nabla\cdot\mathbf E=\frac{\rho}{\varepsilon_0}}
$$

Electric charge produces electric flux.

### 2. Faraday's Law

$$
\boxed{
\nabla\times\mathbf E=-\frac{\partial\mathbf B}{\partial t}
}
$$

A changing magnetic field induces electric circulation.

### 3. Gauss's Law for Magnetism

$$
\boxed{\nabla\cdot\mathbf B=0}
$$

Net magnetic flux through a closed surface is zero.

### 4. Ampere-Maxwell Law

$$
\boxed{
\nabla\times\mathbf B
=\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t}
+\mu_0\mathbf J
}
$$

Electric current and changing electric fields produce
magnetic circulation.

### Variables

| Symbol | Meaning |
|---|---|
| $\mathbf E$ | Electric field |
| $\mathbf B$ | Magnetic flux density |
| $\rho$ | Charge density |
| $\mathbf J$ | Current density |
| $\varepsilon_0$ | Permittivity of free space |
| $\mu_0$ | Permeability of free space |

## Static Phenomena

For time-independent fields:

$$
\frac{\partial\mathbf E}{\partial t}
=\frac{\partial\mathbf B}{\partial t}
=\mathbf0
$$

Maxwell's equations become decoupled.

| Electrostatics | Magnetostatics |
|---|---|
| $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ | $\nabla\cdot\mathbf B=0$ |
| $\nabla\times\mathbf E=\mathbf0$ | $\nabla\times\mathbf B=\mu_0\mathbf J$ |

### Electrostatics

Using the lecture's scalar potential convention:

$$
\mathbf E=\nabla\phi
$$

Substitute into Gauss's law:

$$
\nabla\cdot(\nabla\phi)=\frac{\rho}{\varepsilon_0}
$$

Poisson equation:

$$
\boxed{\nabla^2\phi=\frac{\rho}{\varepsilon_0}}
$$

where the Laplacian is

$$
\nabla^2\phi
=\phi_{xx}+\phi_{yy}+\phi_{zz}
$$

For a charge-free region ($\rho=0$), this becomes
Laplace's equation:

$$
\boxed{\nabla^2\phi=0}
$$

### Magnetostatics

Since $\nabla\cdot\mathbf B=0$:

$$
\mathbf B=\nabla\times\mathbf A
$$

Substitute into Ampere's law:

$$
\nabla\times(\nabla\times\mathbf A)=\mu_0\mathbf J
$$

Using the vector identity:

$$
\nabla\times(\nabla\times\mathbf A)
=\nabla(\nabla\cdot\mathbf A)-\nabla^2\mathbf A
$$

Choosing $\nabla\cdot\mathbf A=0$ (Coulomb gauge):

$$
\boxed{\nabla^2\mathbf A=-\mu_0\mathbf J}
$$

This gives three scalar Poisson equations,
one for each component of $\mathbf A$.

## Source-Free Maxwell's Equations

For no charges or currents:

$$
\rho=0,\qquad\mathbf J=\mathbf0
$$

$$
\boxed{
\begin{aligned}
\nabla\cdot\mathbf E&=0\\
\nabla\times\mathbf E&=-\frac{\partial\mathbf B}{\partial t}\\
\nabla\cdot\mathbf B&=0\\
\nabla\times\mathbf B&=\mu_0\varepsilon_0
\frac{\partial\mathbf E}{\partial t}
\end{aligned}
}
$$

These equations are the starting point for deriving
the electromagnetic wave equation.

## Common True/False Traps

| Statement | Answer |
|---|---|
| Flux of a constant vector field through a closed surface is zero. | True |
| Outward flux of $\mathbf F=(x,y,z)$ through a closed surface can be negative. | False |
| Zero circulation around one closed curve implies zero curl everywhere. | False |
| Curl of a gradient is zero. | True |
| Divergence of a curl is zero. | True |
| Zero divergence implies equal flux through any two open surfaces. | False |
| Flux of a gradient field through a closed surface is always zero. | False |

> [!important] Exam Tips
> - Green's: closed planar curve.
> - Stokes': circulation around a closed boundary in 3D.
> - Divergence: outward flux through a closed surface.
> - Zero curl implies path independence under suitable domain conditions.
> - Zero divergence implies surface independence under suitable domain conditions.
> - Surface independence requires the same oriented boundary.
> - For Stokes', choose the simplest spanning surface.
> - Always check orientation and singularities.