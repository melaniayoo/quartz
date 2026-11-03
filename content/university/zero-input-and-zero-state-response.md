---
title: Zero Input and Zero State Response
---

## Splitting the Total Response

Consider

$$
Q(D)y(t)=P(D)x(t),
$$

with initial conditions

$$
y(0^-)=\alpha_0,\quad y'(0^-)=\alpha_1,\quad\ldots,\quad y^{(n-1)}(0^-)=\alpha_{n-1},
$$

and an input that is zero for $t<0$.

The response separates into

$$
\boxed{y(t)=y_{\mathrm{zi}}(t)+y_{\mathrm{zs}}(t).}
$$

| Response | Input | Initial conditions | What causes it? |
| --- | --- | --- | --- |
| Zero-input $y_{\mathrm{zi}}$ | Set to zero | Keep the given values | Initial state or stored energy |
| Zero-state $y_{\mathrm{zs}}$ | Keep the actual input | Set to zero | Applied input |

For a circuit, zero-input response describes what stored energy does after the external input is removed. Zero-state response describes what the input does when the circuit begins with no stored energy.

### Why the Sum Works

The two parts satisfy

$$
Q(D)y_{\mathrm{zi}}=0,\qquad Q(D)y_{\mathrm{zs}}=P(D)x.
$$

Adding gives the original differential equation. Their initial conditions also add to the original values, since the zero-state values are zero. Uniqueness then identifies the sum as the required response.

This decomposition follows from linearity of the differential equation, even though the input-output mapping with fixed nonzero initial conditions is not itself linear.

## Finding the Zero-Input Response

Set the input to zero and solve

$$
\boxed{Q(D)y_{\mathrm{zi}}(t)=0}
$$

using the original initial conditions. The numerator operator $P(D)$ does not enter this calculation.

### Step 1: Form the Characteristic Polynomial

For

$$
Q(D)=D^n+a_{n-1}D^{n-1}+\cdots+a_1D+a_0,
$$

replace $D$ with a number $\lambda$ and solve

$$
\boxed{Q(\lambda)=\lambda^n+a_{n-1}\lambda^{n-1}+\cdots+a_1\lambda+a_0=0.}
$$

Factor it as

$$
Q(\lambda)=\prod_{i=1}^{r}(\lambda-\lambda_i)^{m_i},
\qquad \sum_{i=1}^{r}m_i=n.
$$

The $\lambda_i$ are distinct roots and $m_i$ is the multiplicity of each root.

### Step 2: Write the Correct Solution Form

| Root pattern | Contribution to $y_{\mathrm{zi}}(t)$ |
| --- | --- |
| Simple real root $\lambda$ | $Ce^{\lambda t}$ |
| Root $\lambda$ repeated twice | $(C_0+C_1t)e^{\lambda t}$ |
| Root $\lambda$ repeated three times | $(C_0+C_1t+C_2t^2)e^{\lambda t}$ |
| Simple conjugate pair $\sigma\pm j\omega$ | $e^{\sigma t}[A\cos(\omega t)+B\sin(\omega t)]$ |

The general formula is

$$
\boxed{y_{\mathrm{zi}}(t)=\sum_{i=1}^{r}\sum_{j=0}^{m_i-1}C_{ij}t^j e^{\lambda_i t}.}
$$

There are exactly $n$ unknown constants. For a repeated complex pair, multiply the sine and cosine terms by polynomials up to degree $m_i-1$.

### Why Exponentials Appear

An exponential is unchanged in form by differentiation:

$$
De^{\lambda t}=\lambda e^{\lambda t},
\qquad Q(D)e^{\lambda t}=Q(\lambda)e^{\lambda t}.
$$

If $Q(\lambda)=0$, that exponential solves the homogeneous equation. Repeated roots require the additional factors $t,t^2,\ldots$ to obtain enough independent solutions.

### Step 3: Apply the Initial Conditions

Differentiate the proposed solution up to order $n-1$ and substitute the initial values. Solve the resulting $n$ linear equations for the $n$ constants.

For distinct roots,

$$
y_{\mathrm{zi}}(t)=\sum_{i=1}^{n}C_i e^{\lambda_i t},
$$

so the initial-condition equations simplify to

$$
\boxed{\sum_{i=1}^{n}C_i\lambda_i^k=\alpha_k,\qquad k=0,\ldots,n-1.}
$$

These form a Vandermonde linear system, which is nonsingular for distinct roots. For small examples, solve the equations directly.

> [!important] Zero-input initial conditions do not jump here
> With zero forcing, the homogeneous solution is smooth through the initial time, so its $0^+$ values match the specified $0^-$ values. Impulse-driven jumps belong to the forced response and must be handled separately.

## Worked Example: Distinct Roots

Suppose

$$
y''+3y'+2y=0,\qquad y(0^-)=1,\quad y'(0^-)=0.
$$

Factor the characteristic polynomial:

$$
\lambda^2+3\lambda+2=(\lambda+1)(\lambda+2).
$$

Thus,

$$
y_{\mathrm{zi}}=C_1e^{-t}+C_2e^{-2t},
\qquad y_{\mathrm{zi}}'=-C_1e^{-t}-2C_2e^{-2t}.
$$

At zero,

$$
C_1+C_2=1,\qquad -C_1-2C_2=0.
$$

Solving gives $C_1=2$ and $C_2=-1$:

$$
\boxed{y_{\mathrm{zi}}(t)=2e^{-t}-e^{-2t},\qquad t\ge0.}
$$

## Worked Example: A Repeated Root

Suppose

$$
y''+2y'+y=0,\qquad y(0^-)=2,\quad y'(0^-)=-1.
$$

Since $(\lambda+1)^2=0$,

$$
y_{\mathrm{zi}}(t)=(C_0+C_1t)e^{-t}.
$$

Differentiate using the product rule:

$$
y_{\mathrm{zi}}'(t)=(C_1-C_0-C_1t)e^{-t}.
$$

The initial conditions give

$$
C_0=2,\qquad C_1-C_0=-1\quad\Rightarrow\quad C_1=1.
$$

Therefore,

$$
\boxed{y_{\mathrm{zi}}(t)=(2+t)e^{-t},\qquad t\ge0.}
$$

> [!warning] Common repeated-root mistake
> Two copies of $e^{-t}$ merely combine into one constant times $e^{-t}$. The second independent term is $te^{-t}$.

## Finding the Zero-State Response

Keep the actual input and set all pre-input conditions to zero:

$$
Q(D)y_{\mathrm{zs}}=P(D)x,\qquad y_{\mathrm{zs}}^{(k)}(0^-)=0.
$$

For the corresponding causal, initially-at-rest LTI system with impulse response $h(t)$,

$$
y_{\mathrm{zs}}(t)=\int_{-\infty}^{\infty}x(\tau)h(t-\tau)\,d\tau.
$$

Because $x(\tau)=0$ for $\tau<0$ and $h(t-\tau)=0$ for $\tau>t$,

$$
\boxed{y_{\mathrm{zs}}(t)=\int_0^t x(\tau)h(t-\tau)\,d\tau,\qquad t\ge0.}
$$

The lecture defers a systematic method for finding $h(t)$ to Laplace transforms in the next chapter. If $h$ contains impulses, interpret convolution in the generalized sense rather than treating endpoint impulses as ordinary functions.

### Short Example of the Total Response

For

$$
y'+y=x(t),\qquad y(0^-)=2,\qquad x(t)=u(t),
$$

the zero-input response is $2e^{-t}$ for $t\ge0$. The impulse response is $h(t)=e^{-t}u(t)$, so

$$
y_{\mathrm{zs}}(t)=\int_0^t e^{-(t-\tau)}\,d\tau=1-e^{-t}.
$$

Thus,

$$
\boxed{y(t)=2e^{-t}+(1-e^{-t})=1+e^{-t},\qquad t\ge0.}
$$

## Stability: Long-Time Behaviour

Stability concerns how responses behave as $t\to\infty$. The lecture considers two different questions: whether initial-state effects die away, and whether bounded inputs produce bounded zero-state outputs.

### Asymptotic Stability

The system is **asymptotically stable** if

$$
\boxed{\lim_{t\to\infty}y_{\mathrm{zi}}(t)=0}
$$

for **every** choice of initial conditions.

The root test is

$$
\boxed{\text{Asymptotically stable}\iff\operatorname{Re}(\lambda_i)<0\text{ for every root of }Q.}
$$

This remains true for repeated roots. Any fixed power of $t$ is eventually dominated by exponential decay, so $t^j e^{\lambda t}\to0$ when $\operatorname{Re}\lambda<0$.

| Root or mode | Long-time behaviour | Asymptotically stable if this mode is present? |
| --- | --- | --- |
| $\lambda=-2$ | $e^{-2t}\to0$ | Yes, provided all other roots also qualify |
| Repeated $\lambda=-1$ | Polynomial times $e^{-t}$ tends to zero | Yes, provided all other roots also qualify |
| $\lambda=0$ | Constant mode does not decay | No |
| $\lambda=\pm j\omega$ | Sustained oscillation | No |
| $\operatorname{Re}\lambda>0$ | Exponential growth | No |

> [!warning] Test all initial conditions
> One special initial condition might eliminate a growing mode. Asymptotic stability requires decay for every initial state, so all characteristic roots must have negative real parts.

### Bounded Signals

An input is bounded if a finite constant $B$ exists such that

$$
\boxed{\lvert x(t)\rvert\le B\quad\text{for all }t\ge0.}
$$

Examples of bounded inputs include a unit step and a sinusoid. The ramp $x(t)=t$ for $t\ge0$ is unbounded.

### BIBO Stability

**Bounded-input bounded-output (BIBO) stability** means every bounded input produces a bounded **zero-state** output.

The supplied lecture states the test as

$$
m\le n\quad\text{and}\quad\operatorname{Re}(\lambda_i)<0\text{ for all characteristic roots}.
$$

Here $m$ is the highest input-derivative order and $n$ is the highest output-derivative order. The condition $m\le n$ means the rational transfer function is proper.

> [!note] Qualification for the BIBO root test
> For a general rational input-output model, apply the BIBO pole test to the reduced transfer function $H(s)=P(s)/Q(s)$ after any exact common factors are canceled. With no pole-zero cancellations, the lecture's test applies directly. Asymptotic stability still checks all roots of the original $Q$, because it concerns all initial-state modes.

For example, $(D-1)y=(D-1)x$ has reduced zero-state transfer function $H(s)=1$, so its zero-state mapping is BIBO stable. But its zero-input response can contain $Ce^t$, so it is not asymptotically stable. This illustrates why cancellation matters when distinguishing the two definitions.

## Comparing the Two Stability Questions

| Property | Response being tested | Requirement |
| --- | --- | --- |
| Asymptotic stability | Zero-input response | Tends to zero for every initial state |
| BIBO stability | Zero-state response | Remains bounded for every bounded input |

A BIBO-stable output need not tend to zero: a constant or sinusoidal input can produce a bounded nonzero steady response.

## Exam Workflow

1. Identify $Q(D)$, the input, and the initial conditions.
2. For zero-input response, set the input to zero and solve $Q(\lambda)=0$.
3. Include $t,t^2,\ldots$ factors for repeated roots.
4. Differentiate and use all $n$ initial conditions to determine the constants.
5. For zero-state response, use zero initial conditions and convolve the input with $h$.
6. Add the two parts if the total response is requested.
7. For asymptotic stability, inspect the real part of every characteristic root.
8. For BIBO stability, check properness and the poles of the reduced input-output transfer function.

> [!tip] Match preparation to the announced coverage
> Zero-input response is explicitly listed in the midterm topics. Prioritize forming the characteristic equation, handling repeated roots, and applying initial conditions. 
