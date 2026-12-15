---
title: Chapter 5
---

> [!abstract] Main idea
> Represent a periodic signal as a sum of harmonics. An LTI system scales and phase-shifts each harmonic independently. Add their powers using Parseval’s theorem.

## 1. Exponential Fourier series

For a signal with period $T$:

$$
\omega_0=\frac{2\pi}{T},\qquad
x(t)=\sum_{k=-\infty}^{\infty}a_k e^{jk\omega_0t}.
$$

$$
\boxed{a_k=\frac1T\int_{t_0}^{t_0+T}x(t)e^{-jk\omega_0t}\,dt}
$$

Use **any full period**. For piecewise signals, split the integral at each boundary; zero-valued intervals contribute nothing.

- $k=0$: DC (average value).
- $k=\pm1$: fundamental components at $\pm\omega_0$.
- $k=\pm2,\pm3,\ldots$: higher harmonics.
- Harmonic frequency magnitude is $|k|\omega_0$; larger $|k|$ means higher frequency.

$$
\boxed{a_0=\frac1T\int_{t_0}^{t_0+T}x(t)\,dt
=\frac{\text{signed area over one period}}{T}}
$$

**Why the coefficient formula works:** different harmonics are orthogonal:

$$
\frac1T\int_{t_0}^{t_0+T}e^{j(k-m)\omega_0t}\,dt
=\begin{cases}1,&k=m\\0,&k\ne m.\end{cases}
$$

## 2. Euler identities and symmetry

$$
\cos\theta=\frac{e^{j\theta}+e^{-j\theta}}2,
\qquad
\sin\theta=\frac{e^{j\theta}-e^{-j\theta}}{2j}.
$$

For **real** $x(t)$:

$$
\boxed{a_{-k}=a_k^*}.
$$

Thus the magnitude spectrum is even, and the phase is odd modulo $2\pi$ where coefficients are nonzero.

| Signal symmetry | Coefficient property |
| --- | --- |
| Real and even | $a_k$ real and even |
| Real and odd | $a_k$ purely imaginary and odd; $a_0=0$ |

Combine conjugate pairs to get a real cosine series:

$$
x(t)=a_0+2\sum_{k=1}^{\infty}|a_k|
\cos\big(k\omega_0t+\arg a_k\big).
$$

> [!warning] Factor of two
> For $k>0$, the real sinusoid’s amplitude is $2|a_k|$, because the $+k$ and $-k$ components combine. A real signal can still have complex Fourier coefficients.

## 3. Convergence

The chapter’s Dirichlet conditions require finitely many discontinuities and extrema per period, and $\int_T|x(t)|dt<\infty$.

The Fourier series converges to:

$$
\begin{cases}
x(t),&\text{at a continuity point},\\
\dfrac{x(t^-)+x(t^+)}2,&\text{at a jump}.
\end{cases}
$$

Changing isolated point values does not change the Fourier coefficients or average power.

## 4. Average power: Parseval’s theorem

$$
\boxed{P_x=\frac1T\int_{t_0}^{t_0+T}|x(t)|^2dt
=\sum_{k=-\infty}^{\infty}|a_k|^2}
$$

For real signals:

$$
P_x=|a_0|^2+2\sum_{k=1}^{\infty}|a_k|^2.
$$

Each complex harmonic contributes $|a_k|^2$. A real sinusoid of amplitude $A$ contributes $A^2/2$; a DC value $B$ contributes $B^2$.

## 5. Periodic inputs through LTI systems

For a stable LTI system, complex exponentials retain their frequency:

$$
e^{jk\omega_0t}\longrightarrow H(jk\omega_0)e^{jk\omega_0t}.
$$

If $a_k$ are the input coefficients and $c_k$ are the output coefficients:

$$
\boxed{c_k=a_kH(jk\omega_0)},\qquad
y(t)=\sum_{k=-\infty}^{\infty}c_ke^{jk\omega_0t}.
$$

$$
|c_k|=|a_k||H(jk\omega_0)|,
\qquad
\arg c_k=\arg a_k+\arg H(jk\omega_0).
$$

The system changes amplitude and phase; it does **not create new harmonic frequencies**. DC becomes $c_0=a_0H(0)$.

$$
\boxed{P_y=\sum_{k=-\infty}^{\infty}|a_k|^2|H(jk\omega_0)|^2}
$$

These formulas describe the response to an ongoing periodic input, or the steady-state response after stable transients decay.

### Which harmonics pass?

Evaluate the filter at $\omega=k\omega_0$. For an ideal low-pass filter that passes $|\omega|\le\Omega_L$:

$$
|k|\le\left\lfloor\frac{\Omega_L}{\omega_0}\right\rfloor.
$$

The floor symbol means “round down to the nearest integer.” A harmonic appears at the output only if both $a_k\ne0$ and $H(jk\omega_0)\ne0$.

## 6. Quick example and workflow

For the period-2 square wave $x(t)=1$ on $[0,1)$ and $-1$ on $[1,2)$:

$$
\omega_0=\pi,\qquad a_0=0,\qquad
a_k=\begin{cases}\dfrac{2}{jk\pi},&k\text{ odd},\\0,&k\ne0\text{ even}.\end{cases}
$$

Only odd harmonics occur, and $P_x=1$.

**Problem-solving steps:** find $T$ and $\omega_0$ → calculate $a_0$ → calculate $a_k$ for $k\ne0$ → apply symmetry → multiply by $H(jk\omega_0)$ → reconstruct $y(t)$ or sum $|c_k|^2$ for power.
