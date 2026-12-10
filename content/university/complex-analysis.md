---
title: Complex Analysis
---

## Electromagnetic Wave Equation

For a region without charges or currents:

$$
\rho=0,\qquad \mathbf J=\mathbf0
$$

Maxwell's equations become:

$$
\begin{aligned}
\nabla\cdot\mathbf E&=0\\
\nabla\times\mathbf E&=-\frac{\partial\mathbf B}{\partial t}\\
\nabla\cdot\mathbf B&=0\\
\nabla\times\mathbf B&=\mu_0\varepsilon_0
\frac{\partial\mathbf E}{\partial t}
\end{aligned}
$$

### Derivation

Take the curl of Faraday's law:

$$
\nabla\times(\nabla\times\mathbf E)
=-\frac{\partial}{\partial t}(\nabla\times\mathbf B)
$$

Use the curl-of-curl identity:

$$
\boxed{
\nabla\times(\nabla\times\mathbf F)
=\nabla(\nabla\cdot\mathbf F)-\nabla^2\mathbf F
}
$$

Since $\nabla\cdot\mathbf E=0$:

$$
-\nabla^2\mathbf E
=-\mu_0\varepsilon_0
\frac{\partial^2\mathbf E}{\partial t^2}
$$

Therefore, the electromagnetic wave equation is

$$
\boxed{
\frac{\partial^2\mathbf E}{\partial t^2}
-c^2\nabla^2\mathbf E=0
}
$$

where the speed of light is

$$
\boxed{c=\frac{1}{\sqrt{\mu_0\varepsilon_0}}}
$$

## Finding a Vector Potential

If $\nabla\cdot\mathbf F=0$, a vector potential
exists under suitable domain conditions:

$$
\mathbf F=\nabla\times\mathbf A
$$

Given $\mathbf F=(F_1,F_2,F_3)$ and
$\mathbf A=(A_1,A_2,A_3)$:

$$
\begin{aligned}
F_1&=\frac{\partial A_3}{\partial y}
-\frac{\partial A_2}{\partial z}\\
F_2&=\frac{\partial A_1}{\partial z}
-\frac{\partial A_3}{\partial x}\\
F_3&=\frac{\partial A_2}{\partial x}
-\frac{\partial A_1}{\partial y}
\end{aligned}
$$

The vector potential is not unique, so simplifying
assumptions may be made.

### Example

Find a vector potential for

$$
\mathbf F=(x,y,-2z)
$$

Check divergence:

$$
\nabla\cdot\mathbf F=1+1-2=0
$$

Assume $A_2=0$.

From the first equation:

$$
\frac{\partial A_3}{\partial y}=x
\implies A_3=xy
$$

From the second equation:

$$
y=\frac{\partial A_1}{\partial z}-y
$$

$$
\frac{\partial A_1}{\partial z}=2y
\implies A_1=2yz
$$

The third equation is also satisfied:

$$
-\frac{\partial A_1}{\partial y}=-2z
$$

Therefore, one possible vector potential is

$$
\boxed{\mathbf A=(2yz,0,xy)}
$$

## Flux of a Radial Field Through a Sphere

Given a radial field

$$
\mathbf F=f(r)\mathbf r
$$

and a sphere of radius $b$ centered at the origin.

The outward unit normal is

$$
\hat{\mathbf n}=\frac{\mathbf r}{r}
$$

Calculate the dot product:

$$
\mathbf F\cdot\hat{\mathbf n}
=f(r)\frac{\mathbf r\cdot\mathbf r}{r}
=rf(r)
$$

Since $r=b$ on the sphere:

$$
\text{Flux}
=bf(b)\iint_\Sigma dS
$$

Using the surface area $4\pi b^2$:

$$
\boxed{\text{Flux}=4\pi b^3f(b)}
$$

### Common Radial Fields

| Vector field | Flux through sphere of radius $b$ |
|---|---|
| $\mathbf r$ | $4\pi b^3$ |
| $\mathbf r/r$ | $4\pi b^2$ |
| $\mathbf r/r^2$ | $4\pi b$ |
| $\mathbf r/r^3$ | $4\pi$ |

> [!important]
> This formula avoids surface parameterization and
> remains useful when the field has a singularity
> at the origin, where the Divergence Theorem
> cannot be applied directly to the entire ball.

# Part 2: Complex Analysis

## Applications

| Topic | Application |
|---|---|
| Complex differentiation | Conformal mapping, electrostatics |
| Complex integration | Fourier transforms, control system stability |

## Complex Numbers Review

### Cartesian and Polar Forms

$$
\boxed{z=x+iy=re^{i\theta}}
$$

Euler's formula:

$$
e^{i\theta}=\cos\theta+i\sin\theta
$$

$$
r=\lvert z\rvert=\sqrt{x^2+y^2}
$$

$$
x=r\cos\theta,\qquad y=r\sin\theta
$$

### Complex Number Properties

| Quantity | Expression |
|---|---|
| Real part | $\operatorname{Re}(z)=x$ |
| Imaginary part | $\operatorname{Im}(z)=y$ |
| Modulus | $\lvert z\rvert=\sqrt{x^2+y^2}$ |
| Argument | $\arg z=\theta+2k\pi$ |
| Conjugate | $\bar z=x-iy=re^{-i\theta}$ |

Important identities:

$$
\boxed{z\bar z=\lvert z\rvert^2=x^2+y^2}
$$

$$
\lvert z\rvert\geq0
$$

Equality holds only when $z=0$.

For $z\neq0$:

$$
\frac{z}{\bar z}=e^{2i\theta}
$$

Its real part is not necessarily nonzero.

## Geometry in the Complex Plane

| Equation | Geometry |
|---|---|
| $\lvert z\rvert=R$ | Circle centered at origin |
| $\lvert z-z_0\rvert=R$ | Circle centered at $z_0$ |
| $\lvert z-z_0\rvert<R$ | Interior of circle |
| $\lvert z-z_0\rvert>R$ | Exterior of circle |

Example:

$$
\lvert z-(1-i)\rvert=3
$$

represents a circle centered at $(1,-1)$ with radius $3$.

## Powers of Complex Numbers

Using De Moivre's formula:

$$
\boxed{
z^n=r^ne^{in\theta}
=r^n(\cos n\theta+i\sin n\theta)
}
$$

Example:

$$
1+i=\sqrt2e^{i\pi/4}
$$

$$
(1+i)^{10}
=2^5e^{i5\pi/2}
$$

$$
\boxed{(1+i)^{10}=32i}
$$

## Complex Roots

To solve

$$
z^n=w=Re^{i\theta}
$$

use

$$
\boxed{
z_k=R^{1/n}e^{i(\theta+2k\pi)/n},
\quad k=0,1,\ldots,n-1
}
$$

For $w\neq0$:
- There are $n$ distinct roots.
- All roots have modulus $R^{1/n}$.
- Angular spacing is $2\pi/n$.

### Example

Solve

$$
z^4+16i=0
$$

$$
z^4=-16i=16e^{i3\pi/2}
$$

Therefore,

$$
z_k=2e^{i(3\pi/8+k\pi/2)}
$$

The four roots are

$$
\boxed{
2e^{i3\pi/8},\quad
2e^{i7\pi/8},\quad
2e^{i11\pi/8},\quad
2e^{i15\pi/8}
}
$$

## Complex Functions

A complex function has the form

$$
\boxed{
w=f(z)=u(x,y)+iv(x,y)
}
$$

where $u$ and $v$ are real-valued functions.

$$
u=\operatorname{Re}(f(z)),
\qquad
v=\operatorname{Im}(f(z))
$$

In polar coordinates:

$$
f(re^{i\theta})=u(r,\theta)+iv(r,\theta)
$$

### Example: $f(z)=z^2$

Cartesian form:

$$
z^2=(x+iy)^2=x^2-y^2+2xyi
$$

$$
\boxed{u=x^2-y^2,\qquad v=2xy}
$$

Polar form:

$$
z^2=r^2e^{2i\theta}
=r^2(\cos2\theta+i\sin2\theta)
$$

$$
\boxed{
u=r^2\cos2\theta,\qquad
v=r^2\sin2\theta
}
$$

## Domain of Complex Functions

Exclude points where the function is undefined.

### Example 1

$$
f(z)=\frac1z
$$

Domain:

$$
\boxed{\mathbb C\setminus\{0\}}
$$

### Example 2

$$
f(z)=\frac1{\lvert z-i\rvert-1}
$$

The denominator cannot be zero:

$$
\lvert z-i\rvert\neq1
$$

Domain: the entire complex plane except the circle
centered at $i$ with radius $1$.

## Taylor Series and Singularities

Consider

$$
f(z)=\frac1{1+z^2}
$$

The singularities occur when

$$
1+z^2=0\implies z=\pm i
$$

Both singularities are distance $1$ from the origin.

Therefore, the Taylor series centered at $z=0$
has radius of convergence $R=1$.

$$
\frac1{1+z^2}
=1-z^2+z^4-z^6+\cdots
$$

$$
\boxed{\lvert z\rvert<1}
$$

> [!important] Exam Tips
> - Use polar form for complex powers and roots.
> - Always include $2k\pi$ when finding all roots.
> - Modulus represents distance in the complex plane.
> - $z\bar z=\lvert z\rvert^2$ is always real.
> - Determine domains by excluding undefined points.
> - The Taylor series radius is determined by the
>   distance to the nearest complex singularity.
> - Distinguish $\mathbf r$ (position vector) from
>   $r$ (distance or modulus).