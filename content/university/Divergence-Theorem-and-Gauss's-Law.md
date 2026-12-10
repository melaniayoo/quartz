---
title: Radial Fields, Divergence Theorem and Gauss's Law
---

## Valid Vector Differential Operations

Let $f$ be a scalar field and $\mathbf G$ be a vector field.

| Operation | Defined? | Output |
|---|---|---|
| $\nabla\times f$ | No | — |
| $\nabla\times(\nabla f)$ | Yes | Vector |
| $\nabla\cdot(\mathbf G\times\nabla)$ | No | — |
| $\nabla\times(\nabla\times\mathbf G)$ | Yes | Vector |
| $\nabla\cdot(\nabla f\cdot\mathbf G)$ | No | — |
| $\nabla\cdot(\nabla\times\mathbf G)$ | Yes | Scalar |

For fields with continuous second partial derivatives:

$$
\boxed{\nabla\times(\nabla f)=\mathbf0}
$$

$$
\boxed{\nabla\cdot(\nabla\times\mathbf G)=0}
$$

## Radial Field Identities

Define

$$
\mathbf r=(x,y,z),\qquad
r=\sqrt{x^2+y^2+z^2}
$$

Important identities:

$$
\boxed{
\begin{aligned}
\nabla\cdot\mathbf r&=3\\
\nabla\times\mathbf r&=\mathbf0\\
\nabla r&=\frac{\mathbf r}{r}
\end{aligned}
}
$$

For a scalar function depending only on $r$,
the chain rule gives:

$$
\boxed{
\nabla f(r)=f'(r)\nabla r
=f'(r)\frac{\mathbf r}{r}
}
$$

### General Radial Field

Given

$$
\mathbf F=f(r)\mathbf r
$$

Using the divergence product rule:

$$
\begin{aligned}
\nabla\cdot\mathbf F
&=\nabla f(r)\cdot\mathbf r+3f(r)\\
&=\frac{f'(r)}{r}\mathbf r\cdot\mathbf r+3f(r)\\
&=rf'(r)+3f(r)
\end{aligned}
$$

Therefore, for $r>0$:

$$
\boxed{\nabla\cdot\mathbf F=rf'(r)+3f(r)}
$$

$$
\boxed{\nabla\times\mathbf F=\mathbf0}
$$

### Divergence-Free Radial Field

Find $f(r)$ such that $\nabla\cdot\mathbf F=0$.

$$
rf'(r)+3f(r)=0
$$

$$
\frac{df}{f}=-3\frac{dr}{r}
$$

Solving gives:

$$
\boxed{f(r)=\frac{C}{r^3}}
$$

Hence,

$$
\boxed{\mathbf F=\frac{C\mathbf r}{r^3}}
$$

This field is divergence-free away from the origin.

## Open vs. Closed Curves and Surfaces

| Object | Boundary | Example |
|---|---|---|
| Closed curve | No endpoints | Circle |
| Open curve | Endpoints | Line segment |
| Closed surface | No boundary edge | Sphere |
| Open surface | Boundary curve | Hemisphere without base |

Notation:

- $\Omega$: solid region (volume).
- $\partial\Omega$: closed boundary surface.
- $\Sigma$: surface.
- $\partial\Sigma$: boundary curve of a surface.

## Divergence Theorem (Gauss's Theorem)

Converts the outward flux through a closed surface
into a triple integral over the enclosed volume.

$$
\boxed{
\iint_{\partial\Omega}
\mathbf F\cdot\hat{\mathbf n}\,dS
=
\iiint_\Omega\nabla\cdot\mathbf F\,dV
}
$$

### Conditions

- The surface must be closed.
- $\hat{\mathbf n}$ must point outward.
- $\mathbf F$ must have continuous first partial
  derivatives throughout the volume and boundary.

### Physical Interpretation

Divergence represents local net outward flux per unit volume.

| Divergence | Interpretation |
|---|---|
| $\nabla\cdot\mathbf F>0$ | Source: net outflow |
| $\nabla\cdot\mathbf F<0$ | Sink: net inflow |
| $\nabla\cdot\mathbf F=0$ | No net local outflow |

The global outward flux is the sum of all local
divergence elements inside the surface.

If divergence is constant:

$$
\boxed{
\text{Flux}=(\nabla\cdot\mathbf F)V(\Omega)
}
$$

## Example 1: Flux Through a Sphere

Given

$$
\mathbf F=(x,y,z)
$$

and a sphere of radius $R$ centered at the origin.

$$
\nabla\cdot\mathbf F=3
$$

Using the Divergence Theorem:

$$
\begin{aligned}
\text{Flux}
&=\iiint_\Omega3\,dV\\
&=3V(\Omega)\\
&=3\left(\frac43\pi R^3\right)
\end{aligned}
$$

$$
\boxed{\text{Flux}=4\pi R^3}
$$

No surface parameterization is required.

## Boundaries Containing Multiple Surfaces

A closed boundary may consist of several surfaces:

$$
\partial\Omega=\Sigma_1\cup\Sigma_2
$$

For example, an upper hemisphere and its bottom disk.

$$
\iint_{\Sigma_1}\mathbf F\cdot\hat{\mathbf n}\,dS
+
\iint_{\Sigma_2}\mathbf F\cdot\hat{\mathbf n}\,dS
=
\iiint_\Omega\nabla\cdot\mathbf F\,dV
$$

To find flux through only one open surface,
close it with an additional surface:

$$
\boxed{
\text{Flux}_{\Sigma_1}
=
\iiint_\Omega\nabla\cdot\mathbf F\,dV
-\text{Flux}_{\Sigma_2}
}
$$

## Example 2: Flux Through a Closed Cone

Given

$$
\mathbf F=(xz,yz,xy)
$$

and the cone

$$
z=1-\sqrt{x^2+y^2},\qquad z\geq0
$$

The closed boundary consists of the conical surface
and the bottom disk.

Calculate divergence:

$$
\nabla\cdot\mathbf F=z+z+0=2z
$$

Use cylindrical coordinates:

$$
z=1-r,\qquad dV=r\,dz\,dr\,d\theta
$$

Bounds:

$$
0\leq\theta\leq2\pi,\qquad
0\leq r\leq1,\qquad
0\leq z\leq1-r
$$

Alternatively:

$$
0\leq z\leq1,\qquad
0\leq r\leq1-z
$$

Apply the Divergence Theorem:

$$
\begin{aligned}
\text{Flux}
&=\int_0^{2\pi}\int_0^1
\int_0^{1-r}2zr\,dz\,dr\,d\theta\\
&=2\pi\int_0^1r(1-r)^2\,dr\\
&=\boxed{\frac{\pi}{6}}
\end{aligned}
$$

## Divergence Theorem and Conservation Laws

Two useful mathematical results:

### Differentiation Under the Integral

For a fixed region $\Omega$ and sufficiently smooth $f$:

$$
\boxed{
\frac{d}{dt}\iiint_\Omega f(\mathbf x,t)\,dV
=
\iiint_\Omega\frac{\partial f}{\partial t}\,dV
}
$$

### Arbitrary Region Principle

If a continuous function satisfies

$$
\iiint_\Omega f(\mathbf x)\,dV=0
$$

for every admissible region $\Omega$, then

$$
\boxed{f(\mathbf x)=0}
$$

This is the principle behind the du Bois-Reymond lemma.

## Maxwell's First Equation (Gauss's Law)

Gauss's law states that the outward electric flux
through a closed surface is proportional to the
total enclosed charge.

### Integral Form

$$
\boxed{
\iint_{\partial\Omega}
\mathbf E\cdot\hat{\mathbf n}\,dS
=\frac{Q_{\text{enc}}}{\varepsilon_0}
}
$$

where

$$
Q_{\text{enc}}=\iiint_\Omega\rho\,dV
$$

- $\mathbf E$: electric field.
- $\rho$: volume charge density.
- $\varepsilon_0$: permittivity of free space.

### Derivation of Differential Form

Substitute the enclosed charge:

$$
\iint_{\partial\Omega}
\mathbf E\cdot\hat{\mathbf n}\,dS
=
\iiint_\Omega\frac{\rho}{\varepsilon_0}\,dV
$$

Apply the Divergence Theorem:

$$
\iiint_\Omega\nabla\cdot\mathbf E\,dV
=
\iiint_\Omega\frac{\rho}{\varepsilon_0}\,dV
$$

Rearrange:

$$
\iiint_\Omega
\left(
\nabla\cdot\mathbf E-\frac{\rho}{\varepsilon_0}
\right)dV=0
$$

Since $\Omega$ is arbitrary:

$$
\boxed{\nabla\cdot\mathbf E=\frac{\rho}{\varepsilon_0}}
$$

### Physical Meaning

| Charge density | Electric field behaviour |
|---|---|
| $\rho>0$ | Positive divergence (source) |
| $\rho<0$ | Negative divergence (sink) |
| $\rho=0$ | Zero divergence |

Zero charge density does not necessarily mean
the electric field itself is zero.

## Green's vs. Divergence Theorem

| Property | Green's Theorem (circulation form) | Divergence Theorem |
|---|---|---|
| Dimension | 2D | 3D |
| Boundary | Closed planar curve | Closed surface |
| Computes | Circulation | Outward flux |
| Derivative | $Q_x-P_y$ | $\nabla\cdot\mathbf F$ |
| Integral conversion | Line to double | Surface to triple |
| Orientation | CCW | Outward |

> [!important] Exam Tips
> - $\nabla r=\mathbf r/r$, but $\nabla\cdot\mathbf r=3$.
> - Radial fields have zero curl wherever smooth.
> - For $\mathbf F=f(r)\mathbf r$, use $rf'(r)+3f(r)$.
> - Divergence Theorem requires a closed surface.
> - If divergence is constant, multiply it by volume.
> - For open surfaces, add a surface and subtract its flux.
> - Always check for singularities inside the volume.
> - Zero divergence implies zero closed-surface flux
>   only when the theorem's conditions are satisfied.