---
title: Sinusoidal Signals
---

## Sinusoidal Signals

A continuous-time sinusoid has the form

$$
\boxed{x(t)=A\cos(\omega t+\theta).}
$$

| Parameter | Meaning | Units |
| --- | --- | --- |
| $A>0$ | Amplitude; values range from $-A$ to $A$ | Same units as the signal |
| $\omega$ | Angular frequency | rad/s |
| $\theta$ | Phase | radians |
| $f$ | Frequency; cycles per second | Hz |
| $T_0$ | Fundamental period | seconds |

For $\omega>0$,

$$
\boxed{f=\frac{\omega}{2\pi},\qquad T_0=\frac1f=\frac{2\pi}{\omega}.}
$$

More generally, for $\omega\ne0$, the positive fundamental period is $2\pi/|\omega|$. If $\omega=0$, the signal is constant.

![Sinusoidal Signal](./images/sinusoidal-signal.png)

**Example:** For $x(t)=3\cos(4\pi t+\pi/3)$,

$$
A=3,\quad\omega=4\pi,\quad\theta=\frac\pi3,\quad f=2\text{ Hz},\quad T_0=\frac12\text{ s}.
$$

### Phasor Interpretation

The complex number $Ae^{j\theta}=A\angle\theta$ represents a vector of length $A$ and initial angle $\theta$. Multiplying by $e^{j\omega t}$ rotates it through angle $\omega t$:

$$
x(t)=\operatorname{Re}\{Ae^{j\theta}e^{j\omega t}\}.
$$

The sinusoid is the projection of this rotating vector onto the real axis. Here $j^2=-1$.

## Exponential Form of a Sinusoid

Euler's identity is

$$
\boxed{e^{j\alpha}=\cos\alpha+j\sin\alpha.}
$$

Angles must be in radians. It follows that

$$
\cos\alpha=\frac{e^{j\alpha}+e^{-j\alpha}}2,
\qquad
\sin\alpha=\frac{e^{j\alpha}-e^{-j\alpha}}{2j}.
$$

Therefore,

$$
\begin{aligned}
x(t)&=A\cos(\omega t+\theta)\\
&=\frac A2e^{j\theta}e^{j\omega t}
+\frac A2e^{-j\theta}e^{-j\omega t}.
\end{aligned}
$$

Define

$$
D=\frac A2e^{j\theta},\qquad D^*=\frac A2e^{-j\theta}.
$$

Then

$$
\boxed{x(t)=De^{j\omega t}+D^*e^{-j\omega t}.}
$$

The star denotes **complex conjugation**. The two terms are conjugates, so their sum is real. Exponentials are often easier to differentiate, integrate, and manipulate than trigonometric functions.

> [!note] Two different coefficients
> The phasor is $Ae^{j\theta}$, while the coefficient $D$ in the two-exponential representation is $(A/2)e^{j\theta}$.

## Generalized Sinusoids

A generalized sinusoid includes an exponential amplitude factor:

$$
\boxed{x(t)=Ae^{\sigma t}\cos(\omega t+\theta).}
$$

Its upper and lower envelopes are $\pm Ae^{\sigma t}$.

![General sinusoidal Signal](./images/general-sinusoidal.png)

| Value of $\sigma$ | Behaviour as $t$ increases |
| --- | --- |
| $\sigma<0$ | Oscillation amplitude decays |
| $\sigma=0$ | Ordinary sinusoid with constant amplitude |
| $\sigma>0$ | Oscillation amplitude grows |

A nonzero generalized sinusoid with $\sigma\ne0$ is not periodic: its amplitude changes between cycles.

Define the **complex frequency**

$$
s=\sigma+j\omega,\qquad s^*=\sigma-j\omega.
$$

Its exponential form is

$$
\boxed{x(t)=De^{st}+D^*e^{s^*t},\qquad D=\frac A2e^{j\theta}.}
$$

The real part $\sigma$ controls growth or decay; the imaginary part $\omega$ controls oscillation.

## Signal Energy

Energy measures the accumulated squared magnitude over the entire time domain.

| Signal type | Energy |
| --- | --- |
| Continuous time | $E=\displaystyle\int_{-\infty}^{\infty}\lvert x(t)\rvert^2\,dt$ |
| Discrete time | $E=\displaystyle\sum_{k=-\infty}^{\infty}\lvert x[k]\rvert^2$ |

For a real signal, $|x|^2=x^2$. For a complex signal,

$$
|x|^2=xx^*.
$$

> [!important] Use magnitude squared
> Do not replace $|x|^2$ with $x^2$ for a complex-valued signal.

The lecture defines an **energy signal** by $E<\infty$, including the zero signal. Many textbooks use $0<E<\infty$ and handle the zero signal separately.

Signal energy is a mathematical measure of signal size; it does not necessarily represent physical energy in joules.

### Example: The Time Domain Matters

For $x(t)=e^{-t}$ defined for all real $t$,

$$
E=\int_{-\infty}^{\infty}e^{-2t}\,dt=\infty.
$$

Although the signal decays as $t\to+\infty$, it grows without bound as $t\to-\infty$.

For $x(t)=e^{-t}u(t)$, the signal is zero for $t<0$:

$$
E=\int_0^\infty e^{-2t}\,dt
=\left[-\frac12e^{-2t}\right]_0^\infty
=\boxed{\frac12}.
$$

## Average Power

Average power is squared magnitude averaged over an increasingly long observation interval.

### Continuous Time

For the interval $[-a,a]$, its length is $2a$, so

$$
P(a)=\frac1{2a}\int_{-a}^{a}|x(t)|^2\,dt.
$$

The general average-power definition is

$$
\boxed{P=\lim_{a\to\infty}\frac1{2a}\int_{-a}^{a}|x(t)|^2\,dt.}
$$

### Discrete Time

The indices $-n,-n+1,\ldots,n$ contain $2n+1$ samples. Thus,

$$
\boxed{P=\lim_{n\to\infty}\frac1{2n+1}\sum_{k=-n}^{n}|x[k]|^2.}
$$

A **power signal** has $0<P<\infty$.

### Classifying Signals

| Result | Classification |
| --- | --- |
| Finite energy | Energy signal under the lecture's definition; $P=0$ |
| Finite, strictly positive average power | Power signal; $E=\infty$ |
| Infinite energy and infinite or nonexistent average power | Neither |

Infinite energy alone does **not** prove that a signal is a power signal: average power must still be checked. Some signals can also have infinite energy but zero average power; these are neither.

## Worked Energy and Power Examples

### Constant-Amplitude Step: $x(t)=Au(t)$

For real $A\ne0$,

$$
E=\int_0^\infty A^2\,dt=\infty.
$$

Only the positive half of the averaging interval contributes:

$$
P=\lim_{a\to\infty}\frac1{2a}\int_0^a A^2\,dt
=\boxed{\frac{A^2}{2}}.
$$

Therefore, $Au(t)$ is a power signal.

> [!warning] Step versus constant
> $Au(t)$ has power $A^2/2$ under the symmetric averaging definition. The constant signal $x(t)=A$ exists on both halves of the time axis and has power $A^2$.

### Decaying Exponential: $x(t)=Ae^{-\alpha t}u(t)$

For real $A$ and $\alpha>0$,

$$
E=A^2\int_0^\infty e^{-2\alpha t}\,dt
=\boxed{\frac{A^2}{2\alpha}}.
$$

Its average power is

$$
\begin{aligned}
P&=\lim_{a\to\infty}\frac{A^2}{2a}\int_0^a e^{-2\alpha t}\,dt\\
&=\lim_{a\to\infty}\frac{A^2}{4\alpha a}(1-e^{-2\alpha a})\\
&=\boxed{0}.
\end{aligned}
$$

It is an energy signal. More generally, finite total energy gives zero average power because a bounded accumulated energy is divided by an interval length that grows without bound.

## Average Power of Periodic Signals

For a periodic CT signal with period $T_0$, average power can be computed over any one complete period:

$$
\boxed{P=\frac1{T_0}\int_{t_0}^{t_0+T_0}|x(t)|^2\,dt.}
$$

Every cycle contributes the same squared-magnitude integral, so averaging over many complete cycles gives the same result as averaging over one.

> [!tip] Which power formula should I use?
> Use the infinite-interval limit for a general signal. If the signal is periodic, use the one-period shortcut. The observation half-width $a$ tends to infinity; the period $T_0$ is fixed. These are two ways of computing the same quantity.

### Sinusoid: $x(t)=A\cos(\omega t+\theta)$

For $A>0$ and $\omega\ne0$, energy is infinite because the sinusoid continues oscillating for all time:

$$
E=\infty.
$$

Using one period,

$$
P=\frac{A^2}{T_0}\int_0^{T_0}\cos^2(\omega t+\theta)\,dt.
$$

Apply the identity

$$
\cos^2 z=\frac12[1+\cos(2z)].
$$

The cosine term integrates to zero over a complete period, leaving

$$
\boxed{P=\frac{A^2}{2}.}
$$

The average power is independent of phase and, for nonzero frequency, independent of frequency. The sinusoid is a power signal.

## Quick Reference

For real $A\ne0$, $\alpha>0$, and nonzero sinusoidal frequency:

| Signal | Energy $E$ | Average power $P$ | Classification |
| --- | --- | --- | --- |
| $A$ | $\infty$ | $A^2$ | Power |
| $Au(t)$ | $\infty$ | $A^2/2$ | Power |
| $Ae^{-\alpha t}u(t)$ | $A^2/(2\alpha)$ | $0$ | Energy |
| $A\cos(\omega t+\theta)$ | $\infty$ | $A^2/2$ | Power |

For complex amplitudes in the constant, step, and decaying-exponential examples, replace $A^2$ with $|A|^2$.
