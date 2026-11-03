---
title: Linearity
---

## Linear Systems

A system is **linear** if it obeys superposition: adding or scaling inputs produces the same addition or scaling of their corresponding outputs.

Let $\mathcal S\{x\}=y$ denote the system's input-output rule. If $x_1\mapsto y_1$ and $x_2\mapsto y_2$, linearity requires both:

| Property | Requirement |
| --- | --- |
| Additivity | $\mathcal S\{x_1+x_2\}=y_1+y_2$ |
| Homogeneity | $\mathcal S\{c x_1\}=c y_1$ for every allowed scalar $c$ |

Together,

$$
\boxed{\mathcal S\{a x_1+b x_2\}=a\mathcal S\{x_1\}+b\mathcal S\{x_2\}.}
$$

The lecture allows complex scalars. The same definition applies to continuous-time and discrete-time systems. A system that fails this test is **nonlinear**.

### How to Test Linearity

1. Substitute $a x_1+b x_2$ into the actual system rule.
2. Calculate $a y_1+b y_2$ separately.
3. Compare the results for arbitrary inputs and scalars.

Equality must hold for **all** choices to prove linearity. One valid counterexample is enough to disprove it.

### Example: Constant Gain

For $y(t)=2x(t)$,

$$
\mathcal S\{a x_1+b x_2\}=2(a x_1+b x_2)=a(2x_1)+b(2x_2).
$$

Therefore, the system is linear.

### Example: Integration

For

$$
y(t)=\int_{-\infty}^{t}x(\tau)\,d\tau,
$$

linearity of integration gives

$$
\int_{-\infty}^{t}[a x_1(\tau)+b x_2(\tau)]\,d\tau
=a y_1(t)+b y_2(t).
$$

Thus the system is linear on inputs for which the integrals are defined.

### Example: Squaring

For $y(t)=x^2(t)$, scale the input by $2$:

$$
\mathcal S\{2x\}=(2x)^2=4x^2,
$$

whereas twice the original output is $2\mathcal S\{x\}=2x^2$. These differ for nonzero inputs, so the system is nonlinear.

## The Zero-Input Test

Every linear system must satisfy

$$
\boxed{\mathcal S\{0\}=0.}
$$

This follows from homogeneity: $\mathcal S\{0x\}=0\mathcal S\{x\}=0$.

For $y(t)=1+x(t)$, setting $x(t)=0$ gives $y(t)=1$. Therefore, it is nonlinear.

> [!warning] Necessary, not sufficient
> A nonzero output for zero input disproves linearity. A zero output for zero input does not prove linearity: $y=x^2$ passes this quick check but still fails superposition.

## Time-Invariant Systems

A system is **time invariant** if shifting the input causes exactly the same shift in the output.

For continuous time, if $x_1(t)\mapsto y_1(t)$, then for every real shift $t_0$,

$$
\boxed{x_1(t-t_0)\mapsto y_1(t-t_0).}
$$

For discrete time, for every integer shift $k_0$,

$$
\boxed{x_1[k-k_0]\mapsto y_1[k-k_0].}
$$

A system that fails this property is **time varying**.

### The Two-Calculation Test

Start with $y_1(t)=\mathcal S\{x_1(t)\}$.

**1. Shift the input and apply the original system rule:**

$$
x_2(t)=x_1(t-t_0),\qquad y_2(t)=\mathcal S\{x_2(t)\}.
$$

**2. Shift the original output:**

$$
y_1(t-t_0).
$$

**3. Compare:**

$$
\boxed{y_2(t)\stackrel{?}{=}y_1(t-t_0).}
$$

Equality for every input and shift means time invariance.

> [!important] Shift the input, not the system's rule
> When finding $y_2$, replace the input with $x_2$ but leave the system's explicit time-dependent coefficients unchanged. When finding $y_1(t-t_0)$, shift every occurrence of time in the original output expression.

## Example: Squaring Is Time Invariant

For $y(t)=x^2(t)$, the original response is

$$
y_1(t)=[x_1(t)]^2.
$$

With shifted input $x_2(t)=x_1(t-t_0)$,

$$
y_2(t)=[x_2(t)]^2=[x_1(t-t_0)]^2.
$$

Shifting the original output gives

$$
y_1(t-t_0)=[x_1(t-t_0)]^2.
$$

These match, so the system is **time invariant**, even though it is **nonlinear**.

## Example: Multiplication by the Index Is Time Varying

Consider

$$
y[k]=k x[k].
$$

For the original input,

$$
y_1[k]=k x_1[k].
$$

For the shifted input $x_2[k]=x_1[k-k_0]$, apply the same rule:

$$
y_2[k]=k x_2[k]=k x_1[k-k_0].
$$

But shifting the original output gives

$$
y_1[k-k_0]=(k-k_0)x_1[k-k_0].
$$

The factors $k$ and $k-k_0$ differ in general. Therefore, the system is **time varying**.

It is still **linear**, since

$$
k[a x_1[k]+b x_2[k]]=a kx_1[k]+b kx_2[k].
$$

> [!tip] Test the properties separately
> Linearity concerns combinations of inputs. Time invariance concerns shifts of inputs. Neither property implies the other.

## Example: Series RC Circuit

For a series resistor and capacitor with current input $i(t)$ and total voltage output $v(t)$,

$$
\boxed{v(t)=Ri(t)+\frac1C\int_{-\infty}^{t}i(\tau)\,d\tau.}
$$

Here $R$ and $C$ are constants. The expression assumes zero initial capacitor voltage in the distant past and a well-defined integral.

### Linearity

Both multiplication by a constant and integration are linear. Their sum is therefore linear:

$$
\mathcal S\{a i_1+b i_2\}=a v_1+b v_2.
$$

### Time Invariance

For the shifted input $i_2(t)=i_1(t-t_0)$,

$$
v_2(t)=Ri_1(t-t_0)+\frac1C\int_{-\infty}^{t}i_1(\tau-t_0)\,d\tau.
$$

Make the substitution $\nu=\tau-t_0$, so $d\nu=d\tau$. The upper limit becomes $t-t_0$, while the lower limit remains $-\infty$:

$$
v_2(t)=Ri_1(t-t_0)+\frac1C\int_{-\infty}^{t-t_0}i_1(\nu)\,d\nu.
$$

This is exactly $v_1(t-t_0)$. Therefore, this RC input-output system is **linear and time invariant (LTI)**.

> [!note] Initial conditions are part of the system specification
> Adding a fixed nonzero initial capacitor voltage introduces an input-independent output term. Do not assume the resulting mapping is linear merely because the circuit contains linear elements.

## Using a Known Step Response

Suppose an LTI system has response $y_u(t)$ to the unit step:

$$
u(t)\mapsto y_u(t).
$$

For a rectangular pulse of height $A$ and duration $T>0$,

$$
x(t)=A[u(t)-u(t-T)].
$$

Use time invariance to shift the known response and linearity to combine it:

| Input | Output | Reason |
| --- | --- | --- |
| $u(t)$ | $y_u(t)$ | Given |
| $u(t-T)$ | $y_u(t-T)$ | Time invariance |
| $-u(t-T)$ | $-y_u(t-T)$ | Linearity |
| $A[u(t)-u(t-T)]$ | $A[y_u(t)-y_u(t-T)]$ | Linearity |

Therefore,

$$
\boxed{y(t)=A[y_u(t)-y_u(t-T)].}
$$

More generally,

$$
x(t)=\sum_m a_m u(t-t_m)
\quad\Longrightarrow\quad
\boxed{y(t)=\sum_m a_m y_u(t-t_m).}
$$

**Example:** If $x(t)=2u(t)-u(t-1)$, then

$$
y(t)=2y_u(t)-y_u(t-1).
$$

> [!warning] Both LTI properties are needed
> Time invariance justifies shifting a known response. Linearity justifies scaling and adding responses. Knowing only that a system is linear is not enough to shift its response this way.

## Quick Comparison

| System | Linear? | Time invariant? |
| --- | --- | --- |
| $y(t)=2x(t)$ | Yes | Yes |
| $y(t)=\int_{-\infty}^{t}x(\tau)\,d\tau$ | Yes | Yes |
| $y(t)=x^2(t)$ | No | Yes |
| $y(t)=1+x(t)$ | No | Yes |
| $y[k]=k x[k]$ | Yes | No |
| Series RC system as defined above | Yes | Yes |

## Exam Checklist

- For linearity, compare the response to $a x_1+b x_2$ with $a y_1+b y_2$.
- Use the zero-input test to quickly disprove linearity, not to prove it.
- For time invariance, compute the response to a shifted input and the shifted original output separately.
- A proof must work for arbitrary inputs and shifts; a counterexample only needs one failure.
- For an LTI system, express a complicated input as a sum of scaled, shifted inputs with known responses.
