---
title: Impulse Function
---

## What Is an Impulse?

The **Dirac impulse**, written $\delta(t)$, models an action concentrated into an extremely short time while retaining a finite total effect. Examples include a brief impact force or an idealized voltage spike.

> [!important] Area, not ordinary height
> An impulse is a generalized function (distribution), not an ordinary function with a finite height. Its defining feature is its area, or weight. A unit impulse has total area $1$ concentrated at $t=0$.

## Constructing the Unit Impulse

Start with a smoothed unit step that rises linearly from $0$ to $1$ over a short interval of length $\varepsilon>0$:

$$
u_\varepsilon(t)=\begin{cases}
0,&t<0,\\
t/\varepsilon,&0\le t<\varepsilon,\\
1,&t\ge\varepsilon.
\end{cases}
$$

Its derivative, apart from the corner points, is a narrow rectangular pulse:

$$
\delta_\varepsilon(t)=\frac{du_\varepsilon(t)}{dt}
=\begin{cases}
1/\varepsilon,&0<t<\varepsilon,\\
0,&\text{outside this interval}.
\end{cases}
$$

The area is always

$$
\text{height}\times\text{width}=\frac1\varepsilon\varepsilon=1.
$$

As $\varepsilon\to0^+$, the pulse becomes narrower and taller while its area remains $1$. Its limit in the generalized-function sense is $\delta(t)$.

![Unit Impulse](./images/unit-impulse.png)

The essential properties are

$$
\boxed{\delta(t)=0\quad\text{away from }t=0,}
$$

$$
\boxed{\int_{-\infty}^{\infty}\delta(t)\,dt=1.}
$$

The first statement describes where the impulse is concentrated; it is not a complete ordinary-function definition.

## Relationship Between the Step and Impulse

In the generalized sense,

$$
\boxed{\frac{du(t)}{dt}=\delta(t).}
$$

Conversely,

$$
\boxed{\int_{-\infty}^{t}\delta(\tau)\,d\tau=u(t).}
$$

Likewise, a shifted step has derivative

$$
\boxed{\frac{d}{dt}u(t-t_0)=\delta(t-t_0).}
$$

> [!note] The value at a jump
> The course previously uses $u(0)=1$. Changing a step's value at a single point does not change its distributional derivative. The smoothing construction explains the impulse without fixing an ordinary pointwise value for $\delta(0)$.

## Shifted and Weighted Impulses

An impulse $\delta(t-t_0)$ is located at $t=t_0$ and has unit area. A weighted impulse $a\delta(t-t_0)$ has weight $a$:

$$
\boxed{\int_{-\infty}^{\infty}a\delta(t-t_0)\,dt=a.}
$$

| Expression | Location | Weight |
| --- | --- | --- |
| $\delta(t)$ | $0$ | $1$ |
| $\delta(t-3)$ | $3$ | $1$ |
| $2\delta(t+1)$ | $-1$ | $2$ |
| $-4\delta(t-2)$ | $2$ | $-4$ |

On a sketch, draw an arrow at the impulse location and label its weight. For real weights, positive arrows point upward and negative arrows downward. The arrow length represents weight schematically, not a finite impulse height.

![Weighted Impulse](./images/weighted-impulse.png)

## The Sifting Formula

An impulse inside an integral selects the signal value at the impulse's location:

$$
\boxed{\int_{-\infty}^{\infty}x(\tau)\delta(\tau-t_0)\,d\tau=x(t_0).}
$$

This requires appropriate regularity at the sampled point; the lecture states the result for continuous signals.

The lecture's equivalent form is

$$
\boxed{\int_{-\infty}^{\infty}x(\tau)\delta(t-\tau)\,d\tau=x(t).}
$$

Here $t$ is fixed while integrating over $\tau$. The impulse is concentrated where $t-\tau=0$, namely $\tau=t$.

### Why It Works

Inside the impulse integral, only the value at its location contributes. Thus, in the generalized sense,

$$
x(\tau)\delta(\tau-t_0)=x(t_0)\delta(\tau-t_0).
$$

Then

$$
\int x(\tau)\delta(\tau-t_0)\,d\tau
=x(t_0)\int\delta(\tau-t_0)\,d\tau
=x(t_0),
$$

where the integrals cover the whole real line.

### Examples

$$
\int_{-\infty}^{\infty}(\tau^2+1)\delta(\tau-2)\,d\tau
=2^2+1=\boxed{5}.
$$

$$
\int_{-\infty}^{\infty}e^{-\tau}\,3\delta(\tau+1)\,d\tau
=3e^{-(-1)}=\boxed{3e}.
$$

For finite integration limits, the impulse contributes only if its location is inside the interval. If the impulse lies exactly at an integration endpoint, the endpoint convention must be specified.

> [!warning] Sampling at discontinuities
> Do not blindly use the formula at a jump in $x$. The theorem supplied here assumes continuity; products involving an impulse and a discontinuous function require additional conventions.

## Alternative Sifting Form

The lecture also gives

$$
\boxed{\int_{-\infty}^{\infty}x(t-\tau)\delta(\tau)\,d\tau=x(t).}
$$

Since $\delta(\tau)$ selects $\tau=0$, the selected value is $x(t-0)=x(t)$.

This explains the identity property of the impulse under convolution:

$$
x*\delta=x.
$$

A useful shifted version is

$$
\boxed{\int_{-\infty}^{\infty}x(\tau)\delta(t-\tau-a)\,d\tau=x(t-a).}
$$

Solve the impulse argument: $t-\tau-a=0$ gives $\tau=t-a$.

## Higher-Order Impulses

The first derivative of the impulse is

$$
\delta^{(1)}(t)=\delta'(t)=\frac{d\delta(t)}{dt}.
$$

More generally,

$$
\boxed{\delta^{(n)}(t)=\frac{d^n\delta(t)}{dt^n}.}
$$

The superscript $(n)$ denotes a derivative, not an ordinary power of $\delta$.

For a sufficiently smooth signal, impulse derivatives sift out signal derivatives. The lecture's theorem assumes $x$ is $n$ times continuously differentiable:

$$
\boxed{\int_{-\infty}^{\infty}x(\tau)\delta^{(n)}(t-\tau)\,d\tau=x^{(n)}(t).}
$$

In particular,

$$
\int_{-\infty}^{\infty}x(\tau)\delta'(t-\tau)\,d\tau=x'(t).
$$

## Why the Derivative Formula Has a Positive Sign

The standard distribution identity is

$$
\boxed{\int_{-\infty}^{\infty}f(\tau)\delta'(\tau-a)\,d\tau=-f'(a).}
$$

The minus sign comes from integration by parts. However, in the lecture's formula the argument is $t-\tau$. The chain rule gives

$$
\frac{d}{d\tau}\delta(t-\tau)=-\delta'(t-\tau).
$$

Therefore,

$$
\begin{aligned}
\int_{-\infty}^{\infty}x(\tau)\delta'(t-\tau)\,d\tau
&=-\int_{-\infty}^{\infty}x(\tau)\frac{d}{d\tau}\delta(t-\tau)\,d\tau\\
&=\int_{-\infty}^{\infty}x'(\tau)\delta(t-\tau)\,d\tau\\
&=x'(t).
\end{aligned}
$$

The integration-by-parts boundary contribution vanishes because the impulse is concentrated at a finite location. The chain-rule minus sign cancels the integration-by-parts minus sign.

### Compare the Two Forms

| Impulse argument | Result |
| --- | --- |
| $\displaystyle\int_{-\infty}^{\infty}f(\tau)\delta^{(n)}(\tau-a)\,d\tau$ | $(-1)^n f^{(n)}(a)$ |
| $\displaystyle\int_{-\infty}^{\infty}x(\tau)\delta^{(n)}(t-\tau)\,d\tau$ | $x^{(n)}(t)$ |

**Example:** For $x(\tau)=\tau^2$,

$$
\int_{-\infty}^{\infty}\tau^2\delta'(t-\tau)\,d\tau=2t,
$$

but

$$
\int_{-\infty}^{\infty}\tau^2\delta'(\tau-3)\,d\tau=-2(3)=-6.
$$

## Quick Reference

- $\delta(t-t_0)$ is located where its argument is zero: $t=t_0$.
- An impulse's coefficient is its weight, not its ordinary height.
- Differentiating a step produces an impulse; integrating an impulse produces a step.
- An impulse integral selects a signal value.
- An impulse-derivative integral selects a derivative, with signs determined by the argument's orientation.
- Check the integration variable, integration limits, and smoothness assumptions before applying sifting.
