---
title: Chapter 4
---

> [!abstract] Main idea
> Discrete-time systems use sequences, difference equations, and Z-transforms instead of continuous-time signals, differential equations, and Laplace transforms.


## 1. Signals, impulses, and convolution

Sampling every $T$ seconds gives $x[n]=x(nT)$. A unit delay produces $x[n-1]$.

$$
\delta[n]=\begin{cases}1,&n=0\\0,&n\ne0\end{cases},
\qquad
u[n]=\begin{cases}1,&n\ge0\\0,&n<0.\end{cases}
$$

**Sifting:** $x[n]=\sum_{k=-\infty}^{\infty}x[k]\delta[n-k]$.

The impulse response $h[n]$ is the zero-state output for input $\delta[n]$. For an LTI system:

$$
\boxed{y_{zs}[n]=(x*h)[n]=\sum_{k=-\infty}^{\infty}x[k]h[n-k]}.
$$

If both signals are causal, sum from $k=0$ to $n$. Convolution is commutative, associative, and distributive.

**Causality:** $h[n]=0$ for $n<0$. This ensures the output uses only present/past inputs.

## 2. Difference equations and responses

A common form is

$$
y[n]+a_1y[n-1]+\cdots+a_Ny[n-N]
=b_0x[n]+\cdots+b_Mx[n-M].
$$

Initial conditions are past samples $y[-1],\ldots,y[-N]$. The notes also use the advance operator $E$, where $Ey[n]=y[n+1]$, to write $Q(E)y=P(E)x$.

$$
\boxed{y[n]=y_{zi}[n]+y_{zs}[n]}.
$$

- **Zero-input:** set $x=0$; retain initial conditions.
- **Zero-state:** set initial conditions to zero; retain $x$.

For a natural mode $\lambda^n$, the characteristic equation is

$$
\lambda^N+a_1\lambda^{N-1}+\cdots+a_N=0.
$$

A nonzero root $p$ repeated $m$ times contributes $(C_0+C_1n+\cdots+C_{m-1}n^{m-1})p^n$ to the zero-input response.

## 3. One-sided Z-transform

$$
\boxed{X(z)=\sum_{n=0}^{\infty}x[n]z^{-n}}.
$$

Only samples at $n\ge0$ enter the transform. The inverse is conventionally taken as zero for $n<0$.

| Causal sequence | Z-transform |
| --- | --- |
| $\delta[n]$ | $1$ |
| $\delta[n-d]$, integer $d\ge0$ | $z^{-d}$ |
| $u[n]$ | $1/(1-z^{-1})=z/(z-1)$ |
| $a^n u[n]$ | $1/(1-az^{-1})=z/(z-a)$ |
| $na^n u[n]$ | $az/(z-a)^2$ |
| $(n+1)a^n u[n]$ | $1/(1-az^{-1})^2$ |
| $\sin(\Omega n)u[n]$ | $z\sin\Omega/(z^2-2z\cos\Omega+1)$ |
| $\cos(\Omega n)u[n]$ | $z(z-\cos\Omega)/(z^2-2z\cos\Omega+1)$ |

For $a^n u[n]$, the geometric series converges when $|z|>|a|$. For a causal rational transfer function, the ROC is outside the outermost pole.

## 4. Transform properties

**Linearity:** $\mathcal Z\{Ax+By\}=AX+BY$.

**Delays with initial conditions:**

$$
\mathcal Z\{x[n-1]\}=z^{-1}X(z)+x[-1]
$$

$$
\mathcal Z\{x[n-2]\}=z^{-2}X(z)+z^{-1}x[-1]+x[-2].
$$

In general,

$$
\mathcal Z\{x[n-d]\}=z^{-d}X(z)+\sum_{r=0}^{d-1}z^{-r}x[r-d].
$$

**Advance:** $\mathcal Z\{x[n+1]\}=zX(z)-zx[0]$.

**Other useful rules:**

$$
\mathcal Z\{a^n x[n]\}=X(z/a),\qquad
\mathcal Z\{nx[n]\}=-z\frac{dX}{dz}.
$$

For causal sequences, $\mathcal Z\{x*h\}=XH$.

$$
x[0]=\lim_{z\to\infty}X(z),\qquad
x[\infty]=\lim_{z\to1}(z-1)X(z).
$$

The final-value theorem requires convergence to a finite constant. For rational $X$, check that all poles of $(z-1)X(z)$ are strictly inside the unit circle.

> [!warning] Do not drop initial-condition terms
> $\mathcal Z\{y[n-1]\}=z^{-1}Y(z)$ only when $y[-1]=0$. For a causal input, its negative-index samples vanish; the output's given past samples may not.

## 5. Inverse Z-transforms and partial fractions

The notes expand **$X(z)/z$**, then multiply back by $z$ to match the table:

$$
\frac{X(z)}z=\frac{A}{z-p}+\frac{B}{(z-p)^2}
\quad\Rightarrow\quad
X(z)=\frac{Az}{z-p}+\frac{Bz}{(z-p)^2}.
$$

Thus, for $p\ne0$,

$$
x[n]=\left(Ap^n+Bn p^{n-1}\right)u[n].
$$

Alternatively, expand directly in $z^{-1}$ and use

$$
\frac{1}{(1-pz^{-1})^m}
\longleftrightarrow
\binom{n+m-1}{m-1}p^n u[n].
$$

> [!tip] Numerators matter
> $z/(z-p)^2$ gives $np^{n-1}$, while $1/(1-pz^{-1})^2$ gives $(n+1)p^n$. They are different transform pairs.

## 6. Transfer functions and solving problems

With zero initial conditions,

$$
\boxed{H(z)=\frac{Y_{zs}(z)}{X(z)}
=\frac{b_0+b_1z^{-1}+\cdots+b_Mz^{-M}}
{1+a_1z^{-1}+\cdots+a_Nz^{-N}}=\mathcal Z\{h[n]\}}.
$$

**Workflow:**

1. Rewrite using $y[n],y[n-1],\ldots$.
2. Transform each term, including past samples.
3. Collect $Y(z)$ and separate $Y_{zi}$ from $Y_{zs}=HX$.
4. Inverse-transform both; add them.
5. Check $y[0]$ using the original recurrence.

| Connection | Overall transfer function |
| --- | --- |
| Cascade | $H_1H_2$ |
| Parallel, outputs added | $H_1+H_2$ |
| Negative feedback | $H_1/(1+H_1H_2)$ |

## 7. Stability and frequency response

- **Asymptotic stability:** every characteristic root satisfies $|\lambda|<1$.
- **BIBO stability:** a causal rational system has all poles of its reduced $H(z)$ strictly inside the unit circle.
- Repeated roots inside the circle still decay: $n^r p^n\to0$ when $|p|<1$.

> [!warning] Continuous vs. discrete time
> Continuous time: stable roots lie in the **left half-plane**. Discrete time: stable roots lie **inside the unit circle**. Cancel common factors when identifying transfer-function poles; hidden characteristic modes still matter for internal stability.

For an asymptotically stable system with input $A\cos(\Omega n+\theta)u[n]$, where $\Omega=\omega T$:

$$
\boxed{y_{ss}[n]=A\lvert H(e^{j\Omega})\rvert
\cos\big(\Omega n+\theta+\arg H(e^{j\Omega})\big)}.
$$

Evaluate on the unit circle: $z=e^{j\Omega}$. The magnitude scales amplitude, the angle shifts phase, and initial transients decay.
