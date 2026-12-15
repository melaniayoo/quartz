---
title: Chapter 6
---

> [!abstract] Main idea
> Fourier transforms describe signals using a continuous range of frequencies. For an LTI system, multiply the input spectrum by the frequency response: $Y(\omega)=H(j\omega)X(\omega)$.


## 1. Transform pair

$$
\boxed{X(\omega)=\int_{-\infty}^{\infty}x(t)e^{-j\omega t}\,dt}
$$

$$
\boxed{x(t)=\frac1{2\pi}\int_{-\infty}^{\infty}X(\omega)e^{j\omega t}\,d\omega}
$$

Here $\omega$ is angular frequency in rad/s. Fourier series use discrete harmonics; the Fourier transform generally gives a continuous spectrum. Periodic signals can also be represented using frequency-domain impulses.

For real $x(t)$, $X(-\omega)=X^*(\omega)$: magnitude is even and phase is odd modulo $2\pi$ where defined. Real-even signals have real-even transforms; real-odd signals have imaginary-odd transforms.

## 2. Essential transform pairs

Assume $a>0$, $T>0$.

| $x(t)$ | $X(\omega)$ |
| --- | --- |
| $\delta(t)$ | $1$ |
| $\delta(t-t_0)$ | $e^{-j\omega t_0}$ |
| $1$ | $2\pi\delta(\omega)$ |
| $e^{j\omega_0t}$ | $2\pi\delta(\omega-\omega_0)$ |
| $e^{-at}u(t)$ | $1/(a+j\omega)$ |
| $e^{at}u(-t)$ | $1/(a-j\omega)$ |
| $e^{-a\lvert t\rvert}$ | $2a/(a^2+\omega^2)$ |
| $t^ne^{-at}u(t)$ | $n!/(a+j\omega)^{n+1}$ |
| $u(t)$ | $\pi\delta(\omega)+1/(j\omega)$ |
| $1$ for $\lvert t\rvert<T$, zero otherwise | $2\sin(\omega T)/\omega$ |

The step transform uses the principal-value interpretation of $1/(j\omega)$.

$$
\cos(\omega_0t)\longleftrightarrow
\pi[\delta(\omega-\omega_0)+\delta(\omega+\omega_0)]
$$

$$
\sin(\omega_0t)\longleftrightarrow
\frac{\pi}{j}[\delta(\omega-\omega_0)-\delta(\omega+\omega_0)].
$$

## 3. Properties

Let $x(t)\leftrightarrow X(\omega)$ and $g(t)\leftrightarrow G(\omega)$.

| Time-domain operation | Frequency-domain result |
| --- | --- |
| $Ax(t)+Bg(t)$ | $AX(\omega)+BG(\omega)$ |
| $x(t-t_0)$ | $e^{-j\omega t_0}X(\omega)$ |
| $x(-t)$ | $X(-\omega)$ |
| $x(bt)$, $b\ne0$ | $\frac{1}{\lvert b\rvert}X(\omega/b)$ |
| $e^{j\omega_0t}x(t)$ | $X(\omega-\omega_0)$ |
| $x^{(n)}(t)$ | $(j\omega)^nX(\omega)$ |
| $tx(t)$ | $j\,dX/d\omega$ |
| $(x*g)(t)$ | $X(\omega)G(\omega)$ |
| $x(t)g(t)$ | $\frac1{2\pi}(X*G)(\omega)$ |

**Duality:** $X(t)\leftrightarrow2\pi x(-\omega)$.

**Integration:**

$$
\int_{-\infty}^{t}x(\tau)d\tau
\longleftrightarrow\frac{X(\omega)}{j\omega}+\pi X(0)\delta(\omega).
$$

**Cosine modulation:**

$$
x(t)\cos(\omega_0t)\longleftrightarrow
\frac12[X(\omega-\omega_0)+X(\omega+\omega_0)].
$$

> [!tip] Shifts and derivatives
> A time delay changes phase but not spectral magnitude. Modulation shifts the spectrum. When differentiating a signal containing $u(t)$, include its impulse: $\frac{d}{dt}[e^{-at}u(t)]=\delta(t)-ae^{-at}u(t)$.

## 4. Energy and Parseval

For a finite-energy signal:

$$
\boxed{E_x=\int_{-\infty}^{\infty}|x(t)|^2dt
=\frac1{2\pi}\int_{-\infty}^{\infty}|X(\omega)|^2d\omega}
$$

Energy within $[-\omega_B,\omega_B]$ is the same frequency integral restricted to those limits. For real signals, symmetry lets you integrate over positive frequencies and double.

For an LTI system:

$$
\boxed{E_y=\frac1{2\pi}\int_{-\infty}^{\infty}
|H(j\omega)|^2|X(\omega)|^2d\omega},\qquad G=\frac{E_y}{E_x}.
$$

$G<1$: energy-losing; $G=1$: energy-preserving; $G>1$: energy-gaining. If $|H|\le1$ everywhere, $E_y\le E_x$; strict loss occurs when attenuation affects a nonzero amount of input energy.

## 5. LTI response and distortion

$$
H(j\omega)=\mathcal F\{h(t)\},\qquad
\boxed{Y(\omega)=H(j\omega)X(\omega)}.
$$

For $Q(D)y=P(D)x$ in the chapter’s stable, initially-at-rest setting:

$$
H(j\omega)=\frac{P(j\omega)}{Q(j\omega)}.
$$

Compute $X$ → multiply by $H$ → use properties/partial fractions → inverse-transform. Unlike the one-sided Laplace derivative rule, the Fourier derivative rule has no separate $0^-$ initial-condition terms.

**Distortionless transmission:**

$$
y(t)=Cx(t-t_0)
\quad\Longleftrightarrow\quad
H(j\omega)=Ce^{-j\omega t_0}.
$$

This requires constant gain and linear phase over the frequencies occupied by the input.

## 6. Ideal low-pass filter

$$
H(j\omega)=\begin{cases}Ce^{-j\omega t_0},&|\omega|\le\omega_c\\0,&|\omega|>\omega_c.\end{cases}
$$

$$
h(t)=C\frac{\sin[\omega_c(t-t_0)]}{\pi(t-t_0)}.
$$

It removes frequencies above the cutoff. Its sinc impulse response extends to negative time for every finite delay, so the exact ideal filter is **noncausal**. Practical real-time filters approximate it.

## 7. Amplitude modulation and recovery

For a message bandlimited to $|\omega|\le\omega_B$, choose carrier $\omega_0>\omega_B$.

**Transmit:** $z(t)=x(t)\cos(\omega_0t)$ produces shifted spectra at $\pm\omega_0$.

**Demodulate:** multiply by the same carrier:

$$
m(t)=z(t)\cos(\omega_0t)
=\frac12x(t)+\frac12x(t)\cos(2\omega_0t).
$$

A low-pass filter retaining the message band removes the components near $\pm2\omega_0$, leaving $x(t)/2$. Gain $2$ restores $x(t)$.

> [!warning] Common mistakes
> Keep the $1/(2\pi)$ in inverse transforms and Parseval. Use $|X|^2=XX^*$, not $X^2$. Distinguish finite-signal **energy** here from periodic-signal **average power** in Chapter 5.
