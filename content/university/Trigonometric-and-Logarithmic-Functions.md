---
title: Trigonometric and Logarithmic Functions
---

## Complex Functions as Mappings

A complex function maps points from the $z$-plane to the $w$-plane.

$$
z=x+iy\longmapsto w=f(z)=u+iv
$$

To determine the image of a curve:

1. Express $w=u(x,y)+iv(x,y)$.
2. Substitute the equation of the original curve.
3. Eliminate the original variables to obtain an equation in $u,v$.

### Example: Mapping Under $w=z^2$

$$
w=z^2=(x^2-y^2)+i(2xy)
$$

For the vertical line $x=1$:

$$
u=1-y^2,\qquad v=2y
$$

Eliminate $y$ using $y=v/2$:

$$
\boxed{u=1-\frac{v^2}{4}}
$$

The vertical line is mapped to a parabola in the $w$-plane.

## Single-Valued vs. Multi-Valued Functions

| Function | Number of values |
|---|---|
| $z^2$ | One |
| $e^z$ | One |
| $\sqrt z$ | Two for $z\neq0$ |
| $z^{1/n}$ | $n$ for $z\neq0$ |
| $\ln z$ | Infinitely many |

For $z=re^{i\theta}$:

$$
\sqrt z=\sqrt r\,e^{i(\theta+2k\pi)/2},
\qquad k=0,1
$$

The different single-valued choices are called **branches**.

## Complex Exponential Function

For $z=x+iy$:

$$
\boxed{e^z=e^x(\cos y+i\sin y)}
$$

Therefore,

$$
u=e^x\cos y,\qquad v=e^x\sin y
$$

### Properties

$$
e^{z_1}e^{z_2}=e^{z_1+z_2}
$$

$$
\frac{e^{z_1}}{e^{z_2}}=e^{z_1-z_2}
$$

$$
(e^z)^n=e^{nz},\qquad n\in\mathbb Z
$$

Unlike the real exponential, the complex exponential
can have negative or imaginary values.

### Periodicity

$$
\boxed{e^{z+2k\pi i}=e^z,\quad k\in\mathbb Z}
$$

The complex exponential is $2\pi i$-periodic.

### Modulus and Argument

$$
\lvert e^z\rvert=e^x
$$

$$
\arg(e^z)=y+2k\pi
$$

In particular, $e^z\neq0$ for every finite $z$.

### Example: Solve $e^z=-1$

$$
e^xe^{iy}=e^{i(\pi+2k\pi)}
$$

Equate modulus and argument:

$$
e^x=1\implies x=0
$$

$$
y=\pi+2k\pi
$$

Therefore,

$$
\boxed{z=(2k+1)\pi i,\quad k\in\mathbb Z}
$$

## Mapping Under $w=e^z$

$$
u=e^x\cos y,\qquad v=e^x\sin y
$$

### Vertical Lines: $x=c$

$$
u=e^c\cos y,\qquad v=e^c\sin y
$$

$$
\boxed{u^2+v^2=e^{2c}}
$$

The image is a circle centered at the origin
with radius $e^c$.

### Horizontal Lines: $y=d$

$$
u=e^x\cos d,\qquad v=e^x\sin d
$$

$$
w=e^xe^{id}
$$

The argument is constant and the modulus varies.

$$
v=u\tan d
$$

The image is a ray from the origin at angle $d$,
excluding the origin itself.

### Mapping Summary

| Curve in $z$-plane | Image under $e^z$ |
|---|---|
| Vertical line $x=c$ | Circle of radius $e^c$ |
| Horizontal line $y=d$ | Ray at angle $d$ |
| Imaginary axis $x=0$ | Unit circle |
| Real axis $y=0$ | Positive real axis |

## Complex Trigonometric Functions

Defined using complex exponentials:

$$
\boxed{
\cos z=\frac{e^{iz}+e^{-iz}}{2}
}
$$

$$
\boxed{
\sin z=\frac{e^{iz}-e^{-iz}}{2i}
}
$$

## Hyperbolic Functions

$$
\cosh y=\frac{e^y+e^{-y}}{2}
$$

$$
\sinh y=\frac{e^y-e^{-y}}{2}
$$

### Important Properties

$$
\cosh^2y-\sinh^2y=1
$$

$$
\cosh(-y)=\cosh y
$$

$$
\sinh(-y)=-\sinh y
$$

| Function | Property |
|---|---|
| $\cosh y$ | Even |
| $\sinh y$ | Odd |
| $\cosh y\geq1$ | For real $y$ |
| $\sinh y=0$ | Only when $y=0$ |

### Purely Imaginary Arguments

$$
\boxed{\cos(iy)=\cosh y}
$$

$$
\boxed{\sin(iy)=i\sinh y}
$$

## Cartesian Forms of Complex Sine and Cosine

For $z=x+iy$:

$$
\boxed{
\sin z=\sin x\cosh y+i\cos x\sinh y
}
$$

$$
\boxed{
\cos z=\cos x\cosh y-i\sin x\sinh y
}
$$

| Function | Real part | Imaginary part |
|---|---|---|
| $\sin z$ | $\sin x\cosh y$ | $\cos x\sinh y$ |
| $\cos z$ | $\cos x\cosh y$ | $-\sin x\sinh y$ |

### Modulus

$$
\boxed{\lvert\sin z\rvert^2=\sin^2x+\sinh^2y}
$$

$$
\boxed{\lvert\cos z\rvert^2=\cos^2x+\sinh^2y}
$$

Unlike real trigonometric functions, complex sine
and cosine are not bounded in modulus by $1$.

## Example: Solve $\cos z=2$

Let $z=x+iy$.

$$
\cos x\cosh y-i\sin x\sinh y=2+0i
$$

Equate real and imaginary parts:

$$
\cos x\cosh y=2
$$

$$
\sin x\sinh y=0
$$

From the imaginary part:

$$
y=0\quad\text{or}\quad x=n\pi
$$

Case 1: $y=0$

$$
\cos x=2
$$

No real solutions.

Case 2: $x=n\pi$

$$
(-1)^n\cosh y=2
$$

Since $\cosh y\geq1$, $n$ must be even.

$$
x=2k\pi,\qquad y=\pm\cosh^{-1}(2)
$$

Therefore,

$$
\boxed{
z=2k\pi\pm i\cosh^{-1}(2),
\quad k\in\mathbb Z
}
$$

Useful identity:

$$
\cosh^{-1}(2)=\ln(2+\sqrt3)
$$

## Complex Logarithm

The complex logarithm is defined by solving

$$
z=e^w
$$

For $z=re^{i\theta}\neq0$:

$$
\boxed{
\ln z=\ln r+i(\theta+2k\pi),
\quad k\in\mathbb Z
}
$$

The complex logarithm is multi-valued with infinitely
many branches.

$$
\operatorname{Re}(\ln z)=\ln\lvert z\rvert
$$

$$
\operatorname{Im}(\ln z)=\theta+2k\pi
$$

## Principal Logarithm

Using the lecture's principal argument convention:

$$
-\pi<\theta<\pi
$$

The principal logarithm is

$$
\boxed{
\operatorname{Ln}z
=\ln\lvert z\rvert+i\operatorname{Arg}z
}
$$

The corresponding principal branch excludes the
negative real axis and the origin.

| Notation | Meaning |
|---|---|
| $\ln z$ | Multi-valued logarithm |
| $\operatorname{Ln}z$ | Principal logarithm |
| $\arg z$ | All possible arguments |
| $\operatorname{Arg}z$ | Principal argument |

### Examples

#### 1. Multi-valued logarithm of $1$

$$
\ln(1)=\ln1+i(0+2k\pi)
$$

$$
\boxed{\ln(1)=2k\pi i}
$$

#### 2. Principal logarithm of $-i$

$$
\operatorname{Ln}(-i)
=\ln1-i\frac{\pi}{2}
$$

$$
\boxed{\operatorname{Ln}(-i)=-\frac{\pi i}{2}}
$$

#### 3. Multi-valued logarithm of $-1+\sqrt3i$

$$
r=\sqrt{1+3}=2,\qquad \theta=\frac{2\pi}{3}
$$

$$
\boxed{
\ln(-1+\sqrt3i)
=\ln2+i\left(\frac{2\pi}{3}+2k\pi\right)
}
$$

## Common Principal Arguments

| $z$ | $\operatorname{Arg}z$ |
|---|---|
| $1$ | $0$ |
| $i$ | $\pi/2$ |
| $-i$ | $-\pi/2$ |
| $1+i$ | $\pi/4$ |
| $-1+i$ | $3\pi/4$ |
| $-1-i$ | $-3\pi/4$ |
| $1-i$ | $-\pi/4$ |

> [!warning] Logarithm Properties
> For principal logarithms, familiar real logarithm
> identities are not always valid.
>
> $\operatorname{Ln}(z_1z_2)$ is not necessarily equal
> to $\operatorname{Ln}z_1+\operatorname{Ln}z_2$.
>
> The arguments may differ by a multiple of $2\pi$.

> [!important] Exam Tips
> - For mappings, express $w=u+iv$ and eliminate variables.
> - Under $e^z$, vertical lines become circles.
> - Under $e^z$, horizontal lines become rays.
> - Complex exponential is $2\pi i$-periodic.
> - For complex trigonometric equations, equate real and imaginary parts.
> - Remember the negative sign in the imaginary part of $\cos z$.
> - Include $2k\pi$ when finding all logarithm values.
> - For principal logarithms, use only the principal argument.
> - Check the correct quadrant when determining the argument.