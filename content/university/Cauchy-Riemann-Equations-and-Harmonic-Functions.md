---
title: Cauchy-Riemann Equations and Harmonic Functions
---

## Branches and Branch Cuts

The complex logarithm is multi-valued:

$$
\ln z=\ln\lvert z\rvert+i(\theta+2k\pi),
\quad k\in\mathbb Z
$$

- **Branch:** a single-valued function obtained by restricting the range of the argument.
- **Branch cut:** a line or curve removed from the domain to define a continuous single-valued branch.

### Principal Branch

$$
\boxed{\operatorname{Ln}z=\ln r+i\theta}
$$

$$
r>0,\qquad -\pi<\theta<\pi
$$

The branch cut is the negative real axis, including the origin.

### Alternative Branches

| Argument range | Branch cut |
|---|---|
| $-\pi<\theta<\pi$ | Negative real axis |
| $0<\theta<2\pi$ | Positive real axis |
| $\pi/4<\theta<9\pi/4$ | Ray at $\pi/4$ |
| $\alpha<\theta<\alpha+2\pi$ | Ray at $\alpha$ |

The argument range must have width $2\pi$.

### Example: Logarithm of $-i$

Principal branch:

$$
\operatorname{Ln}(-i)=-\frac{\pi i}{2}
$$

On the branch $0<\theta<2\pi$:

$$
\ln(-i)=\frac{3\pi i}{2}
$$

The value depends on the chosen branch.

## Complex Power Functions

For a complex exponent $c$:

$$
\boxed{z^c=e^{c\ln z}}
$$

This is generally multi-valued because $\ln z$ is multi-valued.

Principal value:

$$
z^c=e^{c\operatorname{Ln}z}
$$

### Example: Principal Value of $i^i$

$$
\operatorname{Ln}i=\frac{\pi i}{2}
$$

$$
i^i=e^{i\operatorname{Ln}i}
=e^{i^2\pi/2}
$$

$$
\boxed{i^i=e^{-\pi/2}}
$$

## Complex Differentiability

The derivative of a complex function at $z_0$ is

$$
\boxed{
f'(z_0)=
\lim_{\Delta z\to0}
\frac{f(z_0+\Delta z)-f(z_0)}{\Delta z}
}
$$

The limit must be the same regardless of the direction
from which $z$ approaches $z_0$.

## Differentiable vs. Analytic vs. Entire

| Property | Meaning |
|---|---|
| Differentiable at $z_0$ | $f'(z_0)$ exists |
| Analytic at $z_0$ | Differentiable throughout a neighbourhood of $z_0$ |
| Analytic on $D$ | Analytic at every point in $D$ |
| Entire | Analytic everywhere in $\mathbb C$ |

> [!important]
> A function can be differentiable at a single point
> without being analytic there.

## Cauchy-Riemann Equations (CRE)

Let

$$
f(z)=u(x,y)+iv(x,y)
$$

For the complex derivative to exist, approaching along
the horizontal and vertical directions must give
the same result.

Horizontal approach ($\Delta y=0$):

$$
f'(z)=u_x+iv_x
$$

Vertical approach ($\Delta x=0$):

$$
f'(z)=v_y-iu_y
$$

Equating real and imaginary parts gives:

$$
\boxed{
u_x=v_y,\qquad u_y=-v_x
}
$$

### Complex Derivative Formula

When differentiable:

$$
\boxed{f'(z)=u_x+iv_x=v_y-iu_y}
$$

### Conditions for Analyticity

- If $f$ is differentiable at a point, CRE must hold there.
- If CRE hold at a point and the first partial derivatives
  are continuous in a neighbourhood, $f$ is differentiable
  at that point.
- If CRE hold throughout a neighbourhood with continuous
  first partial derivatives, $f$ is analytic there.

## CRE Examples

### Example 1: $f(z)=e^z$

$$
u=e^x\cos y,\qquad v=e^x\sin y
$$

$$
u_x=e^x\cos y=v_y
$$

$$
u_y=-e^x\sin y=-v_x
$$

CRE hold everywhere.

Therefore, $f$ is entire and

$$
\boxed{f'(z)=e^z}
$$

### Example 2: $f(z)=z^2$

$$
u=x^2-y^2,\qquad v=2xy
$$

$$
u_x=2x=v_y
$$

$$
u_y=-2y=-v_x
$$

CRE hold everywhere.

Therefore, $f$ is entire and

$$
f'(z)=2x+2iy
$$

$$
\boxed{f'(z)=2z}
$$

### Example 3: $f(z)=z\bar z$

$$
f(z)=x^2+y^2
$$

$$
u=x^2+y^2,\qquad v=0
$$

Apply CRE:

$$
u_x=v_y\implies2x=0
$$

$$
u_y=-v_x\implies2y=0
$$

Thus, CRE hold only at $z=0$.

- Differentiable only at $z=0$.
- Not analytic anywhere.

$$
\boxed{f'(0)=0}
$$

### Example Summary

| Function | Differentiable | Analytic |
|---|---|---|
| $e^z$ | Everywhere | Entire |
| $z^2$ | Everywhere | Entire |
| $z\bar z$ | Only at $z=0$ | Nowhere |

## Common Complex Derivatives

| $f(z)$ | $f'(z)$ |
|---|---|
| $e^z$ | $e^z$ |
| $z^n$ | $nz^{n-1}$ |
| $\sin z$ | $\cos z$ |
| $\cos z$ | $-\sin z$ |
| $\ln z$ | $1/z$ |
| $a^z$ | $a^z\ln a$ |
| $\sinh z$ | $\cosh z$ |
| $\cosh z$ | $\sinh z$ |

These formulas hold on their appropriate domains
and chosen branches.

## Harmonic Functions

A twice continuously differentiable real-valued function
$u(x,y)$ is harmonic if it satisfies Laplace's equation:

$$
\boxed{
\nabla^2u=u_{xx}+u_{yy}=0
}
$$

Applications:
- Electrostatics
- Fluid mechanics
- Steady-state temperature problems

### Connection to Analytic Functions

If

$$
f(z)=u(x,y)+iv(x,y)
$$

is analytic in a domain $D$, then both $u$ and $v$
are harmonic in $D$.

$$
\boxed{
u_{xx}+u_{yy}=0,\qquad
v_{xx}+v_{yy}=0
}
$$

### Proof Using CRE

$$
u_x=v_y,\qquad u_y=-v_x
$$

Differentiate:

$$
u_{xx}=v_{yx},\qquad
u_{yy}=-v_{xy}
$$

Since mixed partial derivatives are equal:

$$
u_{xx}+u_{yy}=v_{yx}-v_{xy}=0
$$

The same argument applies to $v$.

> [!warning]
> Both $u$ and $v$ being harmonic does not automatically
> mean $f=u+iv$ is analytic.
> They must also satisfy CRE.

## Harmonic Conjugates

If $f(z)=u+iv$ is analytic, then $v$ is called
the **harmonic conjugate** of $u$.

Given $u$, use CRE:

$$
\boxed{
v_x=-u_y,\qquad v_y=u_x
}
$$

Given $v$, use:

$$
\boxed{
u_x=v_y,\qquad u_y=-v_x
}
$$

### Finding a Harmonic Conjugate

1. Verify that the given function is harmonic.
2. Use CRE to find the required partial derivatives.
3. Integrate one partial derivative.
4. Add an arbitrary function of the remaining variable.
5. Differentiate and compare with the other CRE.
6. Solve for the unknown function.

### Example

Find the harmonic conjugate of

$$
u(x,y)=2x-2xy
$$

Check harmonicity:

$$
u_{xx}+u_{yy}=0+0=0
$$

Apply CRE:

$$
v_x=-u_y=2x
$$

$$
v_y=u_x=2-2y
$$

Integrate $v_x$ with respect to $x$:

$$
v=x^2+g(y)
$$

Differentiate with respect to $y$:

$$
v_y=g'(y)=2-2y
$$

$$
g(y)=2y-y^2+C
$$

Therefore, the harmonic conjugate is

$$
\boxed{v(x,y)=x^2+2y-y^2+C}
$$

## Expressing an Analytic Function in Terms of $z$

From the previous example:

$$
f(z)=2x-2xy+i(x^2+2y-y^2+C)
$$

### Shortcut: Set $y=0$

When applicable, set $y=0$ so that $z=x$:

$$
f(x)=2x+i(x^2+C)
$$

Replace $x$ with $z$:

$$
\boxed{f(z)=2z+iz^2+iC}
$$

Verify by expanding $z=x+iy$.

> [!tip]
> This shortcut is useful when the analytic function
> is defined on a connected domain containing a real
> interval. Always verify the resulting expression.

## Exam Decision Guide

| Question asks for | Method |
|---|---|
| Branch cut | Identify excluded argument |
| Principal value | Use principal argument only |
| Differentiability | Check CRE and partial derivative continuity |
| Analyticity | Check CRE throughout a neighbourhood |
| Complex derivative | $u_x+iv_x$ |
| Harmonicity | Check $u_{xx}+u_{yy}=0$ |
| Harmonic conjugate | Integrate using CRE |
| Function in terms of $z$ | Combine $u+iv$ and simplify |

> [!important] Key Formulas
> $$
> u_x=v_y,\qquad u_y=-v_x
> $$
>
> $$
> f'(z)=u_x+iv_x
> $$
>
> $$
> \nabla^2u=u_{xx}+u_{yy}=0
> $$
>
> Analytic implies harmonic real and imaginary parts,
> but harmonicity alone does not imply analyticity.