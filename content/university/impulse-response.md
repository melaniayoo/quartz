---
title: Impulse Response
---

## Initially at Rest

The lecture defines a system as **initially at rest** when, for every fixed instant $t_0$,

$$
x(t)=0\text{ for all }t\le t_0
\quad\Longrightarrow\quad
y(t)=0\text{ for all }t\le t_0.
$$

In words: if no input has been applied yet, there is no output yet. This definition applies to linear or nonlinear systems.

The lecture symbolically writes

$$
y(-\infty)=y^{(1)}(-\infty)=\cdots=y^{(n)}(-\infty)=0
$$

to express rest in the distant past. This notation should not be reduced to merely checking that a response tends to zero as $t\to-\infty$; the stated definition concerns the entire input and output histories before excitation.

For physical circuits, rest usually means no initial stored energy: zero capacitor voltages and zero inductor currents.

> [!important] Distinguish three ideas
> **Zero input** means the input is zero, but stored energy may still produce an output. **Initially at rest** excludes a response caused by pre-existing excitation. **Causality** means future input values cannot affect the present output. Use each definition separately; the lecture's rest condition also explicitly rules out output before the input begins.

## Impulse Response

The **impulse response** $h(t)$ of an LTI system is its output when the input is the unit impulse:

$$
\boxed{x(t)=\delta(t)\quad\Longrightarrow\quad y(t)=h(t).}
$$

For the physical examples here, the system starts at rest before the impulse arrives. The impulse response describes the system's response to a unit-area excitation concentrated at $t=0$.

By time invariance and linearity,

$$
\boxed{A\delta(t-t_0)\quad\Longrightarrow\quad Ah(t-t_0).}
$$

A delayed impulse produces a delayed response; scaling the impulse scales the response.

## Why We Use Initial Conditions at $0^-$

An impulse at $t=0$ can cause an instantaneous jump in the output or its derivatives. Distinguish the values immediately before and after the impulse:

$$
\boxed{y(0^-)=\lim_{t\to0,\,t<0}y(t),\qquad y(0^+)=\lim_{t\to0,\,t>0}y(t).}
$$

| Notation | Meaning |
| --- | --- |
| $y(0^-)$ | Value immediately before the impulse |
| $y(0^+)$ | Value immediately after the impulse |
| $y(0)$ | Assigned value at the exact point; the idealized model may leave it indeterminate |

Initially at rest before an impulse implies $y(t)=0$ for $t<0$ in these examples. It does **not** imply $y(0^+)=0$.

> [!warning] Do not carry the pre-impulse value through a jump
> First use the impulse to determine the jump. Then use the resulting $0^+$ value to solve the ordinary differential equation for $t>0$.

The lecture leaves the exact value at the jump indeterminate. Writing a response with $u(t)$ is convenient and does not change its distributional behaviour if a different value is assigned at that single point.

## Example 1: A Frictionless Ball of Unit Mass

The input is force $f(t)$ and the output is velocity $v(t)$. Newton's law, with mass $m=1$, gives

$$
\frac{dv(t)}{dt}=f(t),\qquad v(0^-)=0.
$$

### Approximate the Impulse by a Narrow Pulse

Apply a force of height $1/\varepsilon$ for duration $\varepsilon$:

$$
f_\varepsilon(t)=\begin{cases}
1/\varepsilon,&0<t<\varepsilon,\\
0,&\text{otherwise}.
\end{cases}
$$

Its area is $1$. Integrating the force gives

$$
v_\varepsilon(t)=\begin{cases}
0,&t<0,\\
t/\varepsilon,&0\le t\le\varepsilon,\\
1,&t>\varepsilon.
\end{cases}
$$

As $\varepsilon\to0^+$, the ramp becomes an instantaneous jump:

$$
\boxed{h(t)=v(t)=u(t).}
$$

More precisely, $v(t)=0$ for $t<0$ and $v(t)=1$ for $t>0$, with

$$
v(0^-)=0,\qquad v(0^+)=1.
$$

Physically, a unit force impulse changes the momentum by one unit. With unit mass, velocity jumps by one. It then stays constant because there is no friction and no further force.

## Example 2: A Series RL Circuit

The circuit contains $R=1\,\Omega$ and $L=1\,\mathrm H$. Its input is voltage $v(t)$ and its output is current $i(t)$.
![Example 3](./images/example3.png)

KVL gives

$$
L\frac{di}{dt}+Ri=v(t)
\quad\Longrightarrow\quad
\boxed{\frac{di}{dt}+i=v(t).}
$$

For the impulse response,

$$
v(t)=\delta(t),\qquad i(0^-)=0.
$$

### During a Narrow Voltage Pulse

Approximate the impulse by $v_\varepsilon(t)=1/\varepsilon$ on $0<t<\varepsilon$. During that interval,

$$
i_\varepsilon'+i_\varepsilon=\frac1\varepsilon.
$$

Starting from zero current gives

$$
\boxed{i_\varepsilon(t)=\frac{1-e^{-t}}{\varepsilon},\qquad0\le t\le\varepsilon.}
$$

At the end of the pulse,

$$
i_\varepsilon(\varepsilon)=\frac{1-e^{-\varepsilon}}{\varepsilon}.
$$

### After the Pulse

For $t>\varepsilon$, the voltage is zero, so

$$
i_\varepsilon'+i_\varepsilon=0.
$$

Using the current at $t=\varepsilon$,

$$
\boxed{i_\varepsilon(t)=\frac{1-e^{-\varepsilon}}{\varepsilon}e^{-(t-\varepsilon)}.}
$$

### Take the Impulse Limit

Since

$$
\lim_{\varepsilon\to0^+}\frac{1-e^{-\varepsilon}}{\varepsilon}=1,
$$

we obtain $i(t)=e^{-t}$ for $t>0$. Before the impulse, the current is zero. Therefore,

$$
\boxed{h(t)=e^{-t}u(t).}
$$

The current jumps from $i(0^-)=0$ to $i(0^+)=1$, then decays as the resistor dissipates the energy stored in the inductor.

> [!note] Can inductor current jump?
> Finite voltages cannot produce an instantaneous jump in ideal inductor current. An ideal voltage impulse can: integrating $v_L=L\,di/dt$ across the impulse gives a finite current change.

## A Useful Shortcut: Integrate Across the Impulse

This is an alternative to the pulse-limit derivation. For

$$
i'(t)+i(t)=\delta(t),
$$

integrate over $[-\eta,\eta]$:

$$
i(\eta)-i(-\eta)+\int_{-\eta}^{\eta}i(t)\,dt=1.
$$

As $\eta\to0^+$, the integral of a bounded current with a finite jump tends to zero. Hence,

$$
i(0^+)-i(0^-)=1.
$$

With $i(0^-)=0$, obtain $i(0^+)=1$. For $t>0$, solve $i'+i=0$ with this post-impulse value to get $i(t)=e^{-t}$.

For a general series RL circuit with voltage input and current output,

$$
Li'+Ri=\delta(t),\qquad i(0^-)=0,
$$

this method gives

$$
i(0^+)=\frac1L,\qquad
\boxed{h(t)=\frac1L e^{-(R/L)t}u(t).}
$$

## The Convolution Formula

If $h(t)$ is the impulse response of an LTI input-output system, its response to $x(t)$ is

$$
\boxed{y(t)=\int_{-\infty}^{\infty}x(\tau)h(t-\tau)\,d\tau,}
$$

provided the integral exists. This operation is called **convolution**:

$$
\boxed{y=x*h.}
$$

| Symbol | Meaning |
| --- | --- |
| $t$ | The time at which the output is being calculated |
| $\tau$ | Integration variable representing input time |
| $x(\tau)$ | Input value at time $\tau$ |
| $h(t-\tau)$ | Response at time $t$ to an impulse applied at time $\tau$ |

When integrating with respect to $\tau$, treat $t$ as fixed.

> [!important] Initial-state contribution
> For a physical system with a separately specified nonzero initial state, convolution gives the **zero-state response**. The total response also includes the zero-input response caused by that initial state:
> $$y(t)=y_{\mathrm{zi}}(t)+y_{\mathrm{zs}}(t),\qquad y_{\mathrm{zs}}=x*h.$$

## Why Convolution Follows from LTI Properties

Approximate the input by a staircase made of narrow rectangular pulses. Let $\delta_\varepsilon$ have width $\varepsilon$ and height $1/\varepsilon$. Then

$$
x_\varepsilon(t)=\sum_{k=-\infty}^{\infty}x(k\varepsilon)\,\varepsilon\,\delta_\varepsilon(t-k\varepsilon).
$$

The factor $\varepsilon$ is necessary: the rectangle's height becomes $x(k\varepsilon)\varepsilon(1/\varepsilon)=x(k\varepsilon)$.
![convolution](./images/convolution.png)

Let $h_\varepsilon$ be the response to $\delta_\varepsilon$.

1. **Time invariance:** the response to $\delta_\varepsilon(t-k\varepsilon)$ is $h_\varepsilon(t-k\varepsilon)$.
2. **Linearity:** scaling and adding the input pulses scales and adds their responses.

Thus,

$$
y_\varepsilon(t)=\sum_{k=-\infty}^{\infty}x(k\varepsilon)h_\varepsilon(t-k\varepsilon)\,\varepsilon.
$$

As $\varepsilon\to0^+$, this motivates the Riemann-integral expression

$$
y(t)=\int_{-\infty}^{\infty}x(\tau)h(t-\tau)\,d\tau.
$$

This is the lecture's intuitive argument rather than a rigorous proof of exchanging limits and system operations.

An equivalent way to remember the idea uses sifting:

$$
x(t)=\int_{-\infty}^{\infty}x(\tau)\delta(t-\tau)\,d\tau.
$$

Each shifted impulse produces a shifted copy of $h$. Adding all those responses gives convolution.

## Applying the Formula to the Examples

For the unit-mass ball, $h(t)=u(t)$:

$$
v(t)=\int_{-\infty}^{\infty}f(\tau)u(t-\tau)\,d\tau
=\boxed{\int_{-\infty}^{t}f(\tau)\,d\tau}.
$$

For the unit RL circuit, $h(t)=e^{-t}u(t)$:

$$
i(t)=\boxed{\int_{-\infty}^{t}v(\tau)e^{-(t-\tau)}\,d\tau}.
$$

The upper limit is $t$ because $u(t-\tau)=0$ when $\tau>t$. If the input is also zero for $t<0$, the limits become $0$ to $t$ for $t\ge0$.

## Quick Reference

| System | Input | Output | Impulse response |
| --- | --- | --- | --- |
| Frictionless unit-mass ball | Force | Velocity | $u(t)$ |
| Series circuit with $R=L=1$ | Voltage | Current | $e^{-t}u(t)$ |
| General series RL circuit | Voltage | Current | $(1/L)e^{-(R/L)t}u(t)$ |

- Initially at rest describes the system before excitation; it does not prevent a jump when an impulse arrives.
- Use $0^-$ for pre-impulse initial conditions and determine $0^+$ from the impulse.
- Impulse response means the output for a unit impulse input.
- For an LTI system, shifted and scaled impulses produce shifted and scaled impulse responses.
- Convolution combines those contributions to obtain the response to a general input.
