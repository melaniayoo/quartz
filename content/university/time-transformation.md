---
title: Time Transformation
---

## Transformations of the Time Variable

Time transformations change where features occur on the time axis. They do not directly scale the signal's amplitude.

### Time Inversion

$$
\boxed{y(t)=x(-t)}
$$

Reflect the graph across the vertical axis. A feature originally at $t=b$ moves to $t=-b$.

For an audio signal, time inversion corresponds to playing the recording backward.

### Time Scaling

For $a>0$,

$$
\boxed{y(t)=x(at).}
$$

| Scaling factor | Effect on the graph | Audio interpretation |
| --- | --- | --- |
| $a>1$ | Compresses horizontally | Plays faster |
| $0<a<1$ | Expands horizontally | Plays slower |
| $a=1$ | No change | Normal speed |

A feature originally at time $b$ now occurs when $at=b$, so its new time is $b/a$.

**Example:** If a triangular signal occupies $[-1,1]$, then $x(2t)$ occupies $[-1/2,1/2]$, while $x(t/2)$ occupies $[-2,2]$.

A negative scaling factor combines time inversion with scaling by its magnitude.

### Time Shift

$$
\boxed{y(t)=x(t-t_0)}
$$

| Expression | Effect for $t_0>0$ |
| --- | --- |
| $x(t-t_0)$ | Shift right by $t_0$: delay |
| $x(t+t_0)$ | Shift left by $t_0$: advance |

> [!tip] Solve the argument instead of guessing
> A feature of $x$ at time $b$ appears in $x(t-t_0)$ when $t-t_0=b$, hence at $t=b+t_0$.

### Combined Transformations: A Reliable Method

For

$$
y(t)=A\,x(at+b),\qquad a\ne0,
$$

a point $(\tau,x(\tau))$ on the original graph maps to

$$
\boxed{\left(\frac{\tau-b}{a},\;A x(\tau)\right).}
$$

Use this to map breakpoints, peaks, and endpoints. The outer factor $A$ changes height; the inner expression $at+b$ changes time.

For a piecewise formula, substitute $at+b$ into **both the formula and its interval condition**.

**Example:** Suppose $x(t)=t+1$ on $0\le t\le1$. For this branch of $y(t)=2x(t+1)$,

$$
0\le t+1\le1\quad\Rightarrow\quad-1\le t\le0,
$$

and

$$
y(t)=2[(t+1)+1]=2t+4.
$$

> [!warning] Negative scaling reverses inequalities
> If a branch applies when $0\le-2t+1\le2$, solving gives $-1/2\le t\le1/2$. Track which endpoints are included when reversing an interval.

## Discrete-Time Transformations

| Transformation | Formula | Restriction |
| --- | --- | --- |
| Time inversion | $y[k]=x[-k]$ | Integer indices |
| Time scaling | $y[k]=x[ak]$ | Here $a$ is a positive integer |
| Time shift | $y[k]=x[k-k_0]$ | $k_0$ is an integer |

For example, $x[2k]$ retains every second sample of $x[k]$. Unlike CT scaling, arbitrary fractional scaling is not automatically defined: $x[k/2]$ would request noninteger indices for odd $k$ unless an additional rule is specified.

## Building Signals with Unit Steps

Use the lecture convention

$$
u(t)=\begin{cases}0,&t<0,\\1,&t\ge0.\end{cases}
$$

### Rectangular Window

For $a<b$,

$$
\boxed{u(t-a)-u(t-b)=\begin{cases}1,&a\le t<b,\\0,&\text{otherwise}.\end{cases}}
$$

Multiplying a formula $f(t)$ by this window keeps it only on $[a,b)$:

$$
\boxed{f(t)[u(t-a)-u(t-b)].}
$$

### Example 1: A Rectangular Pulse

For a signal equal to $2$ on $3\le t<5$ and zero elsewhere,

$$
\boxed{x(t)=2[u(t-3)-u(t-5)].}
$$

The first step turns the signal on at $3$; the second subtracts the same height at $5$.

### Example 2: A Signal That Turns Off

For

$$
x(t)=\begin{cases}1,&t<-1,\\0,&t\ge-1,\end{cases}
$$

we have

$$
\boxed{x(t)=1-u(t+1).}
$$

Before $-1$, the step is zero. At and after $-1$, the step is one, so subtraction gives zero.

### Example 3: A Piecewise-Linear Pulse

Given

$$
x(t)=\begin{cases}
0,&t<0,\\
t,&0\le t<2,\\
6-2t,&2\le t<3,\\
0,&t\ge3,
\end{cases}
$$

keep each nonzero formula on its own interval:

$$
x_1(t)=t[u(t)-u(t-2)],
$$

$$
x_2(t)=(6-2t)[u(t-2)-u(t-3)].
$$

Then

$$
\boxed{x(t)=t[u(t)-u(t-2)]+(6-2t)[u(t-2)-u(t-3)].}
$$

**Endpoint check:** At $t=2$, the first window is off and the second is on, giving $x(2)=6-4=2$. At $t=3$, both windows are off, giving zero.

> [!tip] General construction method
> Identify each interval, find the formula on that interval, multiply by its step window, and add the pieces.

## Even and Odd Signals

| Property | Continuous time | Discrete time | Graph symmetry |
| --- | --- | --- | --- |
| Even | $x(-t)=x(t)$ | $x[-k]=x[k]$ | Reflection across the vertical axis |
| Odd | $x(-t)=-x(t)$ | $x[-k]=-x[k]$ | Rotation by $180^\circ$ about the origin |

To classify a signal, substitute $-t$ or $-k$ and simplify. Compare the result with the original signal and its negative.

### Examples

| Even | Odd | Neither |
| --- | --- | --- |
| $\lvert t\rvert$ | $t$ | $1+t$ |
| $t^2+1$ | $\sin(\omega t)$ | $\cos(\omega t+\pi/4)$ for $\omega\ne0$ |
| $\cos(\omega t)$ | $t^3$ | General shifted signals |

If an ordinary odd signal is defined at the origin,

$$
x(0)=-x(0)\quad\Rightarrow\quad\boxed{x(0)=0.}
$$

Similarly, an odd DT signal satisfies $x[0]=0$. The zero signal is both even and odd.

## Even–Odd Decomposition

Every signal can be written uniquely as the sum of an even part and an odd part:

$$
\boxed{x(t)=x_e(t)+x_o(t).}
$$

The parts are

$$
\boxed{x_e(t)=\frac{x(t)+x(-t)}2,\qquad x_o(t)=\frac{x(t)-x(-t)}2.}
$$

Adding them cancels the reflected terms and recovers $x(t)$.

For discrete time,

$$
\boxed{x_e[k]=\frac{x[k]+x[-k]}2,\qquad x_o[k]=\frac{x[k]-x[-k]}2.}
$$

**Example:** For $x(t)=1+t$, we have $x(-t)=1-t$, so

$$
x_e(t)=\frac{(1+t)+(1-t)}2=1,
$$

$$
x_o(t)=\frac{(1+t)-(1-t)}2=t.
$$

Although $1+t$ is neither even nor odd, it is the sum of the even signal $1$ and the odd signal $t$.

## Symmetry Shortcuts for Integration

For integrable signals on a symmetric interval $[-a,a]$:

**Even signal:** the two halves contribute equally.

$$
\boxed{\int_{-a}^{a}x(t)\,dt=2\int_0^a x(t)\,dt.}
$$

**Odd signal:** the two halves cancel.

$$
\boxed{\int_{-a}^{a}x(t)\,dt=0.}
$$

> [!warning] Check both the integrand and the bounds
> These shortcuts require a symmetric interval and the stated symmetry. For example, $t$ is odd, but its squared magnitude $t^2$ is even: its energy integral does not cancel.

## Introduction to Systems

A **system** transforms an input signal into an output signal. The output is called the system's **response** to the input.

$$
x\xrightarrow{\text{system}}y
$$

| System type | Input | Output |
| --- | --- | --- |
| Continuous-time | CT signal | CT signal |
| Discrete-time | DT signal | DT signal |
| Hybrid | CT or DT signal | The other type |

Examples of hybrid systems include analog-to-digital and digital-to-analog converters.

### Resistor

Taking current as the input and voltage as the output,

$$
\boxed{v(t)=Ri(t).}
$$

This is a CT system that multiplies the input by $R$.

### Capacitor

Taking current as the input and voltage as the output, the lecture gives

$$
\boxed{v(t)=\frac1C\int_{-\infty}^{t}i(\tau)\,d\tau.}
$$

This is a CT system whose output depends on accumulated current. The expression assumes the appropriate zero initial voltage in the distant past and a convergent integral. More generally,

$$
v(t)=v(t_0)+\frac1C\int_{t_0}^{t}i(\tau)\,d\tau.
$$

Here $t$ is the observation time and $\tau$ is the integration variable.

### Three-Sample Moving Average

$$
\boxed{y[k]=\frac13\big(x[k]+x[k-1]+x[k-2]\big).}
$$

This DT system averages the current input sample and the two preceding samples. For example, inputs $3,6,9$ at those three indices give output $(3+6+9)/3=6$.

The next part of the lecture introduces **linearity, time invariance, and causality** as properties used to study systems.
