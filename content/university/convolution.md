---
title: Convolution
---

> [!info] Midterm focus
> The instructor excludes the method of indicator functions from the midterm. Focus on finding overlap intervals and evaluating convolution directly. Indicator notation is summarized briefly below for completeness.

## Causal LTI Systems

An LTI system is causal if and only if its impulse response is zero before the impulse is applied:

$$
\boxed{\text{Causal LTI system}\iff h(t)=0\quad\text{for all }t<0.}
$$

An impulse at $t=0$ cannot cause an output before $t=0$ in a causal system. Conversely, an impulse response supported only at nonnegative times makes the convolution output depend only on present and past inputs.

### Why the Convolution Limits Change

The general convolution formula is

$$
y(t)=\int_{-\infty}^{\infty}x(\tau)h(t-\tau)\,d\tau.
$$

For a causal LTI system, $h(t-\tau)=0$ whenever

$$
t-\tau<0\quad\Longleftrightarrow\quad\tau>t.
$$

Hence,

$$
\boxed{y(t)=\int_{-\infty}^{t}x(\tau)h(t-\tau)\,d\tau.}
$$

Only input times $\tau\le t$ contribute. If the input is also zero for negative time, then

$$
\boxed{y(t)=\int_0^t x(\tau)h(t-\tau)\,d\tau,\qquad t\ge0,}
$$

and the zero-state output is zero for $t<0$.

> [!warning] Two separate conditions
> Causality of the system gives the upper limit $t$. A causal input, zero before $0$, gives the lower limit $0$. Do not assume both without checking.

## Convolution Identities

For signals $x$ and $g$, define

$$
\boxed{(x*g)(t)=\int_{-\infty}^{\infty}x(\tau)g(t-\tau)\,d\tau.}
$$

An LTI system with impulse response $h$ has zero-state response $y=x*h$.

| Property | Identity | Use |
| --- | --- | --- |
| Commutativity | $x*g=g*x$ | Choose the easier signal to reverse and shift |
| Distributivity | $x*(g+z)=x*g+x*z$ | Break a complicated signal into simpler pieces |
| Associativity | $x*(g*z)=(x*g)*z$ | Group successive convolutions conveniently |

These identities apply when the relevant convolutions are well defined. Constant multipliers can also be pulled outside: $(ax)*g=a(x*g)$.

> [!important] Convolution is not pointwise multiplication
> $x(t)g(t)$ multiplies two values at the same time. $(x*g)(t)$ integrates products of shifted signal values over $\tau$.

## Finding Convolution Limits by Overlap

During integration, $t$ is fixed and $\tau$ is the variable.

Suppose $x(\tau)$ is zero outside $[a,b]$ and $g(s)$ is zero outside $[c,d]$. Then $g(t-\tau)$ can contribute only when

$$
c\le t-\tau\le d
\quad\Longleftrightarrow\quad
t-d\le\tau\le t-c.
$$

Both factors must be nonzero, so intersect the intervals:

$$
\boxed{L(t)=\max(a,t-d),\qquad U(t)=\min(b,t-c).}
$$

For ordinary finite signals,

$$
(x*g)(t)=\begin{cases}
\displaystyle\int_{L(t)}^{U(t)}x(\tau)g(t-\tau)\,d\tau,&L(t)<U(t),\\
0,&L(t)\ge U(t).
\end{cases}
$$

A single-point overlap contributes zero area. Impulses require separate treatment.

### Practical Procedure

1. Write the convolution integral.
2. Find where each factor can be nonzero.
3. Solve the shifted factor's inequalities for $\tau$.
4. Find the overlap and the times at which its limits change.
5. Integrate separately on each resulting time interval.
6. Check the endpoints and the range where the result can be nonzero.

If the input supports are $[a,b]$ and $[c,d]$, convolution is zero outside $[a+c,b+d]$. Cancellation can make its actual nonzero region smaller.

## Worked Example: Truncated Ramp and Rectangular Pulse

The lecture gives

$$
x(t)=\begin{cases}t,&0\le t\le3,\\0,&\text{otherwise},\end{cases}
\qquad
g(t)=\begin{cases}1,&-1\le t\le1,\\0,&\text{otherwise}.\end{cases}
$$

Use $w(t)=(x*g)(t)$ to distinguish the convolution result from the two input signals.

### Establish the Overlap

The first factor is $x(\tau)=\tau$ on $0\le\tau\le3$. The second factor equals $1$ when

$$
-1\le t-\tau\le1
\quad\Longleftrightarrow\quad
t-1\le\tau\le t+1.
$$

Thus,

$$
L(t)=\max(0,t-1),\qquad U(t)=\min(3,t+1),
$$

and the integrand in the overlap is simply $\tau$.

### Determine the Time Intervals

| Output time | Overlap in $\tau$ | Interpretation |
| --- | --- | --- |
| $t<-1$ | None | Moving interval has not reached the ramp |
| $-1\le t<1$ | $[0,t+1]$ | Growing overlap |
| $1\le t<2$ | $[t-1,t+1]$ | Full rectangular window lies within the ramp interval |
| $2\le t\le4$ | $[t-1,3]$ | Shrinking overlap |
| $t>4$ | None | Moving interval has passed the ramp |

The breakpoints come from $t+1=0$, $t-1=0$, $t+1=3$, and $t-1=3$.

### Evaluate Each Integral

For $-1\le t<1$,

$$
w(t)=\int_0^{t+1}\tau\,d\tau=\frac{(t+1)^2}{2}.
$$

For $1\le t<2$,

$$
w(t)=\int_{t-1}^{t+1}\tau\,d\tau
=\frac{(t+1)^2-(t-1)^2}{2}=2t.
$$

For $2\le t\le4$,

$$
w(t)=\int_{t-1}^{3}\tau\,d\tau
=\frac{9-(t-1)^2}{2}
=-\frac{t^2}{2}+t+4.
$$

Therefore,

$$
\boxed{w(t)=\begin{cases}
0,&t<-1,\\
\dfrac{(t+1)^2}{2},&-1\le t<1,\\
2t,&1\le t<2,\\
-\dfrac{t^2}{2}+t+4,&2\le t\le4,\\
0,&t>4.
\end{cases}}
$$

**Checks:** $w(-1)=0$, $w(1)=2$, $w(2)=4$, and $w(4)=0$. Adjacent formulas agree at the boundaries. The support lies within $[0+(-1),3+1]=[-1,4]$.

## Indicator Functions: Optional Lecture Notation

An indicator selects an interval:

$$
I_{[a,b]}(\tau)=\begin{cases}1,&a\le\tau\le b,\\0,&\text{otherwise}.\end{cases}
$$

For $a>b$, the indicator is zero everywhere. The lecture uses three facts:

$$
I_{[a,b]}(\tau)I_{[c,d]}(\tau)
=I_{[\max(a,c),\min(b,d)]}(\tau),
$$

$$
\int_{-\infty}^{\infty}f(\tau)I_{[a,b]}(\tau)\,d\tau
=\int_a^b f(\tau)\,d\tau\quad(a\le b),
$$

and the indicator integral is zero if $a>b$; it is not an integral with reversed limits.

For example, a signal $g(s)=\cos(\omega s)$ on $[-5,10]$ gives

$$
g(t-\tau)=\cos(\omega(t-\tau))I_{[t-10,t+5]}(\tau).
$$

This notation expresses the same overlap calculation used above.

## Linear Differential Equations with Constant Coefficients

A common system model is

$$
\boxed{y^{(n)}+a_{n-1}y^{(n-1)}+\cdots+a_1y'+a_0y
=b_mx^{(m)}+b_{m-1}x^{(m-1)}+\cdots+b_1x'+b_0x.}
$$

Here $x(t)$ is the input, $y(t)$ the output, and all coefficients are constants.

- $n$ is the order: the highest output derivative.
- $m$ is the highest input derivative with nonzero coefficient $b_m$.
- The lecture restricts attention to $m\le n$.
- A leading coefficient other than one can be normalized by dividing the whole equation by it.

These equations describe many physical networks. Their zero-state input-output mappings, with consistent causal initial-rest conditions, provide important LTI systems. A fixed nonzero initial state introduces an additional response and must be handled separately.

## Circuit Example 1: RC Low-Pass Circuit
![Example 4](./images/example4.png)
The input $x(t)$ is source voltage and the output $y(t)$ is capacitor voltage.

KVL gives

$$
x(t)=Ri(t)+y(t).
$$

Since $i(t)=C y'(t)$,

$$
\boxed{RCy'(t)+y(t)=x(t).}
$$

Dividing every term by $RC$ gives

$$
\boxed{y'(t)+\frac1{RC}y(t)=\frac1{RC}x(t).}
$$

This is first order, with $n=1$ and $m=0$.

> [!warning] Correction to the supplied lecture page
> The displayed normalized equation in the screenshot omits the factor $1/(RC)$ on the right-hand side. With $x(t)$ defined as the applied voltage, the correct right-hand side is $x(t)/(RC)$.

## Circuit Example 2: Parallel Resistor and RC Branch
![Example5](./images/example5.png)

The source voltage is $x(t)$ and the output $y(t)$ is the total current supplied by the source. The branches are a $1/2\,\Omega$ resistor and a series combination of a $1\,\Omega$ resistor with a $2\,\mathrm F$ capacitor.

Let $i_1$ be current through the $1/2\,\Omega$ resistor, $i_2$ the series-branch current, and $v$ the capacitor voltage.

### Write the Branch Equations

For the series branch,

$$
x(t)=i_2(t)+v(t).
$$

The capacitor relation gives

$$
v(t)=v(0)+\frac12\int_0^t i_2(\tau)\,d\tau.
$$

Differentiate the branch equation:

$$
x'(t)=i_2'(t)+\frac12i_2(t).
$$

For the other branch, Ohm's law gives

$$
x(t)=\frac12i_1(t)\quad\Rightarrow\quad i_1(t)=2x(t).
$$

KCL at the top node gives

$$
y(t)=i_1(t)+i_2(t)\quad\Rightarrow\quad i_2(t)=y(t)-2x(t).
$$

### Eliminate the Internal Current

Substitute $i_2=y-2x$ and $i_2'=y'-2x'$:

$$
x'=y'-2x'+\frac12(y-2x).
$$

Rearranging,

$$
\boxed{y'(t)+\frac12y(t)=3x'(t)+x(t).}
$$

Here $n=1$ and $m=1$. Differentiating removes the explicit constant $v(0)$, but initial capacitor voltage still matters when selecting the particular response.

## D-Operator Notation

Define

$$
D^r y(t)=\frac{d^r y(t)}{dt^r},\qquad D^0y(t)=y(t).
$$

Construct the operator polynomials

$$
Q(D)=D^n+a_{n-1}D^{n-1}+\cdots+a_1D+a_0,
$$

$$
P(D)=b_mD^m+b_{m-1}D^{m-1}+\cdots+b_1D+b_0.
$$

The system equation is then

$$
\boxed{Q(D)y(t)=P(D)x(t).}
$$

| Circuit | $Q(D)$ | $P(D)$ |
| --- | --- | --- |
| Normalized RC circuit | $D+1/(RC)$ | $1/(RC)$ |
| Parallel resistor and RC branch | $D+1/2$ | $3D+1$ |

For example, $(3D+1)x(t)=3x'(t)+x(t)$. The symbol $D$ is a differentiation operator acting on the function beside it.

## Exam Reminders

- For an LTI system, check causality by checking whether $h(t)$ vanishes for $t<0$.
- Find convolution limits before integrating.
- No overlap means zero, not a negative integral with swapped bounds.
- Solve inequalities for the integration variable $\tau$; treat $t$ as a parameter.
- Use convolution identities to simplify the calculation.
- Differentiate every term on both sides when removing a circuit integral.
- Identify $n$ from output derivatives and $m$ from input derivatives.
- A differential equation still needs initial conditions to determine a particular response.
