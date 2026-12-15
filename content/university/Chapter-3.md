---
title: Chapter 3
---

> [!abstract] Main idea
> Laplace transforms turn differential equations into algebraic equations. Solve for $Y(s)$, separate initial-condition and input contributions, then inverse-transform.

## 1. One-sided Laplace transform

$$
X(s)=\int_{0^-}^{\infty}x(t)e^{-st}\,dt,
\qquad s=\sigma+j\omega.
$$

The lower limit $0^-$ includes impulses at $t=0$. The **region of convergence (ROC)** tells us where the integral exists; for $e^{pt}u(t)$, it is $\operatorname{Re}(s)>\operatorname{Re}(p)$.

### Essential pairs

Time-domain expressions below are causal.

| $x(t)$ | $X(s)$ |
| --- | --- |
| $\delta(t)$ | $1$ |
| $u(t)$ | $1/s$ |
| $t^n u(t)$ | $n!/s^{n+1}$ |
| $e^{pt}u(t)$ | $1/(s-p)$ |
| $t^{m-1}e^{pt}u(t)$ | $(m-1)!/(s-p)^m$ |
| $e^{-at}\cos(\omega t)u(t)$ | $(s+a)/[(s+a)^2+\omega^2]$ |
| $e^{-at}\sin(\omega t)u(t)$ | $\omega/[(s+a)^2+\omega^2]$ |

## 2. Properties to remember

**Linearity:** $\mathcal L\{Ax+By\}=AX+BY$.

**Differentiation:**

$$
\mathcal L\{x'\}=sX(s)-x(0^-)
$$

$$
\mathcal L\{x''\}=s^2X(s)-sx(0^-)-x'(0^-).
$$

**Integration and exponential shift:**

$$
\mathcal L\left\{\int_{0^-}^{t}x(\tau)\,d\tau\right\}=\frac{X(s)}s,
\qquad
\mathcal L\{e^{at}x(t)\}=X(s-a).
$$

**Convolution of causal signals:** $\mathcal L\{x*h\}=X(s)H(s)$.

**Initial and final values:**

$$
x(0^+)=\lim_{s\to\infty}sX(s),
\qquad
x(\infty)=\lim_{s\to0}sX(s).
$$

> [!warning] Check the conditions
> The initial-value formula assumes a finite right-hand value and no impulse at the origin. For a rational transform, use the final-value theorem only when all poles of $sX(s)$ lie strictly in the left half-plane. Growing or sustained oscillations do not have a finite final value.

## 3. Inverse transforms: partial fractions

For $X(s)=N(s)/D(s)$, cancel common factors first. If $\deg N\ge\deg D$, perform polynomial division; polynomial terms give impulses and their derivatives.

A pole $p$ repeated $m$ times requires **every denominator power**:

$$
\frac{A_1}{s-p}+\frac{A_2}{(s-p)^2}+\cdots+\frac{A_m}{(s-p)^m}.
$$

For a simple pole:

$$
A_1=\left[(s-p)X(s)\right]_{s=p}.
$$

For a repeated pole:

$$
A_r=\frac{1}{(m-r)!}
\left[\frac{d^{m-r}}{ds^{m-r}}\big((s-p)^mX(s)\big)\right]_{s=p}.
$$

Then use

$$
\frac{A_r}{(s-p)^r}
\longleftrightarrow
\frac{A_r}{(r-1)!}t^{r-1}e^{pt}u(t).
$$

Real poles give exponentials; repeated poles add powers of $t$; complex-conjugate poles give sine/cosine terms.

## 4. Zero-input and zero-state responses

For $Q(D)y=P(D)x$, with $D=d/dt$ and causal input:

$$
Q(s)Y(s)=P(s)X(s)+I(s),
$$

where $I(s)$ collects the output initial-condition terms. Therefore,

$$
\boxed{Y(s)=\underbrace{\frac{I(s)}{Q(s)}}_{Y_{zi}(s)}
+\underbrace{\frac{P(s)}{Q(s)}X(s)}_{Y_{zs}(s)}}.
$$

- **Zero-input:** input set to zero; retain stored energy/initial conditions.
- **Zero-state:** initial conditions set to zero; retain the input.
- **Total:** $y=y_{zi}+y_{zs}$.

**Workflow:** transform → collect $Y$ terms → separate $Y_{zi}$ and $Y_{zs}$ → partial fractions → inverse transform.

> [!tip] Keep $X(s)$ symbolic until you separate the responses
> Use the given values at $0^-$. Do not assume $y(0^+)=y(0^-)$. Input derivatives may contain impulses: for $x(t)=u(t)$, $x'(t)=\delta(t)$ and $\mathcal L\{x'\}=1$.

## 5. Circuit equations and initial energy

With current entering the positive voltage terminal:

| Element | Time-domain equation | Laplace-domain equation |
| --- | --- | --- |
| Resistor | $v=Ri$ | $V=RI$ |
| Inductor | $v=L\,di/dt$ | $V=sLI-Li(0^-)$ |
| Capacitor | $v=v(0^-)+\frac1C\int_{0^-}^{t}i(\tau)d\tau$ | $V=\frac{I}{sC}+\frac{v(0^-)}s$ |

Apply KCL/KVL, including the initial-condition terms. You can transform the original integral/differential equations directly.

> [!warning] Physical initial conditions ≠ output initial conditions
> $v_C(0^-)$ and $i_L(0^-)$ describe stored energy. Obtain $y(0^-)$ and $y'(0^-)$ from the circuit equations if needed; do not substitute the physical values blindly.

## 6. Transfer function and stability

$$
\boxed{H(s)=\frac{Y_{zs}(s)}{X(s)}=\frac{P(s)}{Q(s)}=\mathcal L\{h(t)\}}
$$

Thus $Y_{zs}=HX$ and $y_{zs}=h*x$. Poles are denominator roots; zeros are numerator roots after cancellation.

- **Asymptotic stability:** all characteristic roots have $\operatorname{Re}(p)<0$, so natural responses decay.
- **BIBO stability:** for a causal, proper rational $H(s)$, all its poles must have $\operatorname{Re}(p)<0$.
- Repeated left-half-plane poles still decay: $t^n e^{-at}\to0$ for $a>0$.

| Connection | Overall transfer function |
| --- | --- |
| Cascade | $H_1H_2$ |
| Parallel, outputs added | $H_1+H_2$ |
| Negative feedback, forward $H_1$, feedback $H_2$ | $H_1/(1+H_1H_2)$ |

## 7. Sinusoidal steady state

For an asymptotically stable system driven by $x(t)=A\cos(\omega t+\theta)u(t)$:

$$
\boxed{y_{ss}(t)=A\lvert H(j\omega)\rvert
\cos\big(\omega t+\theta+\arg H(j\omega)\big)}.
$$

The frequency stays the same; $\lvert H(j\omega)\rvert$ scales amplitude and $\arg H(j\omega)$ shifts phase. Initial transients decay, so $y(t)-y_{ss}(t)\to0$.

**Example:** $H(s)=1/(s+1)$ and $x(t)=\cos(t)u(t)$ give $y_{ss}(t)=\frac1{\sqrt2}\cos(t-\pi/4)$.
