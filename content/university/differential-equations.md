---
title: Differential Equations
---

## A Differential Equation Alone Does Not Define a Unique Output

Consider a constant-coefficient differential equation

$$
Q(D)y(t)=P(D)x(t),
$$

where $Q$ has degree $n$. A system must assign a uniquely defined output to each input. The differential equation alone generally admits many solutions, so we must also specify $n$ auxiliary conditions:

$$
y(t_0^-)=\alpha_0,\quad y'(t_0^-)=\alpha_1,\quad\ldots,\quad y^{(n-1)}(t_0^-)=\alpha_{n-1}.
$$

These conditions select the particular response. Changing their values or their reference time changes the input-output system being specified.

**Simple example:** With zero input, $y'+2y=0$ has solutions $y(t)=Ce^{-2t}$. An initial condition fixes $C$.

## Why Conditions Use $t_0^-$

The notation

$$
\boxed{y(t_0^-)=\lim_{t\to t_0,\,t<t_0}y(t)}
$$

means the value immediately before $t_0$. It is needed because derivatives of the input can generate impulses, causing jumps in the response.

### Example: A Delayed Step Creates an Impulse

The lecture considers

$$
y'(t)+\frac12y(t)=3x'(t)+x(t),\qquad x(t)=u(t-1).
$$

Since $x'(t)=\delta(t-1)$, the equation becomes

$$
\boxed{y'(t)+\frac12y(t)=3\delta(t-1)+u(t-1).}
$$

The impulse at $t=1$ causes a jump. Instead of writing the potentially ambiguous condition $y(1)=2$, specify

$$
\boxed{y(1^-)=2.}
$$

As an additional check, integrate across $t=1$. The ordinary terms contribute zero in the shrinking interval, while the impulse contributes $3$:

$$
y(1^+)-y(1^-)=3.
$$

Thus, $y(1^+)=5$. The pre-impulse and post-impulse values are different.

> [!warning] Zero before an impulse does not mean zero after it
> Use the given $t_0^-$ conditions before excitation. If an impulse occurs, determine the jump before solving the equation after $t_0$.

## When Does the Specified System Become Linear?

For the family of systems

$$
\begin{cases}
Q(D)y=P(D)x,\\
y^{(r)}(t_0^-)=\alpha_r,\quad r=0,\ldots,n-1,
\end{cases}
$$

with fixed auxiliary conditions, the lecture establishes

$$
\boxed{\text{The input-output system is linear if and only if all }\alpha_r=0.}
$$

### Fixed Nonzero Conditions Break Linearity

If at least one $\alpha_r$ is nonzero, zero input cannot produce the identically zero output, because that output would violate the condition. This fails the necessary linearity condition

$$
\mathcal S\{0\}=0.
$$

The differential equation is still called a **linear differential equation**, but the mapping from input to output with those fixed nonzero conditions is not a linear system. It contains an input-independent response from the initial state.

### Why Zero Conditions Preserve Superposition

Suppose $x_1\mapsto y_1$ and $x_2\mapsto y_2$ with all auxiliary values zero. Linearity of differentiation gives

$$
Q(D)(a y_1+b y_2)=P(D)(a x_1+b x_2).
$$

The combined output also satisfies the zero conditions:

$$
(a y_1+b y_2)^{(r)}(t_0^-)=a(0)+b(0)=0.
$$

By uniqueness, $a y_1+b y_2$ is the response to $a x_1+b x_2$. Therefore, superposition holds.

## Zero Conditions at a Fixed Time Do Not Guarantee Causality

Consider the system defined over the full real time axis by

$$
\boxed{y'(t)+2y(t)=x(t),\qquad y(0^-)=0.}
$$

The zero condition makes this system linear. But it can be noncausal when inputs are allowed before $t=0$: solving backward from the fixed condition can make an earlier output depend on a later input.

### The Lecture's Counterexample

Choose

$$
x_1(t)=\begin{cases}
0,&t\le-1,\\
1,&t>-1.
\end{cases}
$$

For $t>-1$, solve $y_1'+2y_1=1$ and enforce $y_1(0^-)=0$:

$$
y_1(t)=\frac12(1-e^{-2t}).
$$

For $t<-1$, the input is zero, so the response solves the homogeneous equation. Matching at $t=-1$ gives the complete response

$$
\boxed{y_1(t)=\begin{cases}
\dfrac12\left(e^{-2(t+1)}-e^{-2t}\right),&t<-1,\\
\dfrac12\left(1-e^{-2t}\right),&t\ge-1.
\end{cases}}
$$

Now compare with the zero input $x_2(t)=0$, whose output is $y_2(t)=0$.

The two inputs agree for every $t\le-1$, but their outputs do not. For example,

$$
y_1(-1)=\frac12(1-e^2)\ne0=y_2(-1).
$$

Therefore, the system is **not causal**.

> [!important] Why this does not contradict ordinary circuit practice
> The counterexample allows inputs before the time where the output is forced to zero. A forward initial-value problem starting at $t=0$ is a different setup. Do not conclude that every system with a finite-time initial condition is noncausal; the point is that zero conditions at a fixed time do not guarantee causality on the full time axis.

An integral form makes the issue visible:

$$
y(t)=e^{-2t}\int_0^t e^{2\tau}x(\tau)\,d\tau.
$$

For $t<0$, this equals $-e^{-2t}\int_t^0 e^{2\tau}x(\tau)\,d\tau$, which uses input values between the observation time $t$ and the later time $0$.

## Initially at Rest

The lecture instead selects the response that is **initially at rest**: if the input has been zero throughout its history up to some time, the output has also been zero up to that time.

It symbolically denotes this by

$$
y(-\infty)=y'(-\infty)=\cdots=y^{(n-1)}(-\infty)=0.
$$

The resulting system is written as

$$
\boxed{\begin{cases}
Q(D)y(t)=P(D)x(t),\\
\text{system initially at rest}.
\end{cases}}
$$

> [!note] Interpret the infinity notation as initial rest
> It is not merely a test that a solution tends to zero as $t\to-\infty$. The lecture uses it to select the response with no prior excitation. Limit conditions alone can fail to exclude nonzero homogeneous solutions for some differential equations.

If an input starts at $t_s$, solve with zero response for $t<t_s$ and zero pre-excitation conditions

$$
y(t_s^-)=y'(t_s^-)=\cdots=y^{(n-1)}(t_s^-)=0,
$$

then account for any jumps caused by the input at $t_s$.

For the previous example, selecting initial rest before the input begins at $-1$ instead gives

$$
\boxed{y_{\mathrm{rest}}(t)=\frac12\left(1-e^{-2(t+1)}\right)u(t+1).}
$$

This output is zero before $-1$ and responds only after the input begins. It is not constrained to be zero again at $t=0$.

## Main Theorem: Initial Rest Gives a Causal LTI System

Under the lecture's assumptions, the initially-at-rest system described by a linear differential equation with constant coefficients is

$$
\boxed{\text{linear, causal, and time invariant}.}
$$

### Linearity

Combining inputs combines solutions of the differential equation. Zero pre-excitation conditions remain zero under scaling and addition, so superposition holds.

### Causality: Use the Difference of Two Inputs

Suppose $x_1(t)=x_2(t)$ for all $t\le t_0$. Define

$$
x(t)=x_1(t)-x_2(t),\qquad y(t)=y_1(t)-y_2(t).
$$

By linearity, $y$ is the response to $x$. Since $x(t)=0$ for all $t\le t_0$, initial rest implies $y(t)=0$ there. In particular,

$$
y_1(t_0)-y_2(t_0)=0.
$$

Thus equal input histories give equal present outputs, which is precisely causality.

### Time Invariance: Shift the Equation and Response Together

Suppose $x_1\mapsto y_1$. For a shift $\Delta$, define

$$
x_2(t)=x_1(t-\Delta),\qquad y_2(t)=y_1(t-\Delta).
$$

Differentiation commutes with a time shift, and the coefficients are constant. Therefore,

$$
Q(D)y_2(t)=P(D)x_2(t).
$$

The shifted response also preserves initial rest: its excitation and response both start later or earlier by the same amount. By uniqueness, $y_2$ is the response to $x_2$, proving time invariance.

Unlike a condition imposed at a fixed finite time, initial rest does not single out a particular clock time that must remain unchanged when the input shifts.

## Quick Comparison

| Specification | What follows? |
| --- | --- |
| Differential equation alone | Generally not enough to select one output |
| Fixed nonzero auxiliary conditions | Input-output mapping is not linear |
| Zero auxiliary conditions at a fixed finite time | Linear, but causality and time invariance are not guaranteed on the full time axis |
| Constant-coefficient equation with initial-rest response selection | Linear, causal, and time invariant under the lecture's assumptions |

## Exam Reminders

- Include auxiliary conditions when deciding what system a differential equation defines.
- Distinguish a linear equation from a linear input-output mapping.
- Use pre-impulse conditions such as $y(t_0^-)$ when jumps are possible.
- Zero conditions at one fixed time are not the same as zero response before excitation.
- To disprove causality, find inputs with identical pasts but different present outputs.
- For a causal LTI system initially at rest, convolution gives the response: $y=x*h$.
