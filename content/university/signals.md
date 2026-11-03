---
title: Signals
---

## Signals

A **signal** represents a quantity that varies with time, such as voltage, atmospheric pressure, or a monthly inflation rate. Signal values may be real or complex.

| Type | Notation | Time domain |
| --- | --- | --- |
| Continuous-time (CT) | $x(t)$ | Defined for every real time $t$ |
| Discrete-time (DT) | $x[k]$ | Defined at discrete instants indexed by integers $k$ |

For uniformly spaced discrete-time signals, the sampling instants are

$$
t_k=k\gamma,\qquad k\in\mathbb Z,\quad \gamma>0,
$$

where $\gamma$ is the **intersample interval**. The notation $x[k]$ denotes the value at time $k\gamma$.

> [!important] Continuous time does not mean a smooth waveform
> A continuous-time signal can have jumps. “Continuous-time” describes the time domain, not whether the function itself is continuous. Discrete-time describes the time instants, not whether amplitudes are quantized.

A **zero signal** equals zero everywhere in its domain:

$$
x(t)=0\text{ for all }t,\qquad\text{or}\qquad x[k]=0\text{ for all }k.
$$

## Step Signals

A step signal changes from zero to a constant amplitude $A$ at the origin, where $A$ may be real or complex.

### Continuous-Time Step

$$
x(t)=A u(t),\qquad
u(t)=\begin{cases}
0,&t<0,\\
1,&t\ge0.
\end{cases}
$$
![Continuous Signal](./images/continuous-signal.png)

### Discrete-Time Step

$$
x[k]=A u[k],\qquad
u[k]=\begin{cases}
0,&k<0,\\
1,&k\ge0.
\end{cases}
$$

For $A=1$, the signal is the **unit step**.

![Discrete Signal](./images/discrete-signal.png)

> [!note] Endpoint convention
> These lecture pages define $u(0)=1$ and $u[0]=1$. Use this convention when evaluating exact endpoint values.

### Useful Application: Shifted Steps

A delayed step turns on when its argument becomes nonnegative:

$$
u(t-a)=\begin{cases}
0,&t<a,\\
1,&t\ge a.
\end{cases}
$$

For example, $2u(t-3)$ changes from $0$ to $2$ at $t=3$. A rectangular pulse can be written as

$$
x(t)=A\big[u(t-a)-u(t-b)\big],\qquad a<b.
$$

With the endpoint convention above, it equals $A$ on $a\le t<b$ and zero elsewhere.

## Periodic Signals

A periodic signal repeats after a fixed shift, for **every** time or index in its domain.

### Continuous-Time Periodicity

A CT signal is periodic if there is a real number $T>0$ such that

$$
\boxed{x(t+T)=x(t)\quad\text{for all }t.}
$$

If $T$ is a period, then $2T,3T,\ldots$ are also periods. The smallest positive period, when one exists, is the **fundamental period** $T_0$.
![Continuous Periodic Signal](./images/continuous-periodic.png)

### Discrete-Time Periodicity

A DT signal is periodic if there is a **positive integer** $N$ such that

$$
\boxed{x[k+N]=x[k]\quad\text{for all integers }k.}
$$

The smallest positive integer satisfying this condition is the fundamental period $N_0$.

The lecture uses $T$ for the DT period as well; $N$ is used here to emphasize that it must be an integer. If samples are spaced by $\gamma$, a shift of $N$ samples corresponds to $N\gamma$ units of time.

![Discrete Periodic Signal](./images/discrete-periodic.png)

> [!tip] A period versus the fundamental period
> Finding one repeating shift proves periodicity, but it does not prove that the shift is the smallest possible one. A constant CT signal has every positive real number as a period, so it has no smallest positive period.

## Sums of Periodic Signals

### Continuous Time: Find a Common Period

The sum of two periodic CT signals is **not necessarily periodic**.

If $x_1(t)$ has period $T_1$ and $x_2(t)$ has period $T_2$, a sufficient condition for their sum to be periodic is

$$
\boxed{\frac{T_1}{T_2}\in\mathbb Q.}
$$

This means the periods have a rational ratio. Write

$$
\frac{T_1}{T_2}=\frac{n_1}{n_2},
$$

where $n_1,n_2$ are positive integers. Then a common period is

$$
\boxed{T=n_2T_1=n_1T_2.}
$$

Both signals repeat after this shift, so their sum does too:

$$
x_1(t+T)+x_2(t+T)=x_1(t)+x_2(t).
$$

**Example:** If $T_1=2$ and $T_2=3$, then $T=6$ is a common period.

### Discrete Time: The Sum Is Always Periodic

For two periodic DT signals, the periods $N_1$ and $N_2$ are positive integers. A common integer multiple therefore always exists:

$$
\boxed{N=\operatorname{lcm}(N_1,N_2).}
$$

Thus, the sum of two periodic DT signals is always periodic.

**Example:** Signals with periods $3$ and $8$ have a sum with period $24$.

> [!warning] Common period may not be fundamental
> A common period is guaranteed to be a period of the sum. Cancellation or other structure can make the sum's fundamental period smaller.

## Integrating Over One Period

For an integrable CT periodic signal with period $T$,

$$
\boxed{\int_{t_0}^{t_0+T}x(t)\,dt=\int_0^T x(t)\,dt.}
$$

The integral over a complete period does not depend on where the interval starts. Any portion removed from one end is replaced by an identical portion at the other end because $x(t+T)=x(t)$.

**Use:** Choose the interval of length $T$ that makes integration easiest, such as $[0,T]$ or $[-T/2,T/2]$.

## Quick Comparison

| Concept | Continuous time | Discrete time |
| --- | --- | --- |
| Signal notation | $x(t)$ | $x[k]$ |
| Time variable | Real $t$ | Integer $k$ |
| Unit step at origin | $u(0)=1$ | $u[0]=1$ |
| Period condition | $x(t+T)=x(t)$ | $x[k+N]=x[k]$ |
| Allowed period | Positive real number | Positive integer |
| Sum of two periodic signals | Periodic if their periods have a rational ratio | Always periodic |
| Guaranteed common period | $n_2T_1=n_1T_2$ | $\operatorname{lcm}(N_1,N_2)$ |
