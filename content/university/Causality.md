---
title: Causality
---

## Causality

A **causal system** uses only present and past input values to determine its present output. It does not require future input values.

At time $t_0$, the output may depend on $x(t)$ for $t\le t_0$, but not on $x(t)$ for $t>t_0$.

### Formal Definition

For two inputs with their corresponding outputs, if

$$
x_1(t)=x_2(t)\quad\text{for every }t\le t_0,
$$

then a causal system must satisfy

$$
\boxed{y_1(t_0)=y_2(t_0).}
$$

This must hold for every pair of inputs and every observation time $t_0$. Two inputs with identical histories cannot produce different present outputs merely because their futures differ. The system's initial state is held fixed when comparing responses.

For a discrete-time system,

$$
x_1[k]=x_2[k]\quad\text{for every }k\le k_0
\quad\Longrightarrow\quad
\boxed{y_1[k_0]=y_2[k_0].}
$$

A system that fails this property is **noncausal**, also called **anticipative**.

### How to Check Causality

1. Fix an observation time $t$ or index $k$.
2. Identify all input times needed to calculate the output there.
3. Check whether any required input time is later than the observation time.
4. The condition must hold throughout the system's time domain.

For a direct dependence $y(t)=x(g(t))$, causality requires $g(t)\le t$ for every $t$ in the domain.

| System | Causal? | Reason |
| --- | --- | --- |
| $y(t)=x(t)$ | Yes | Present input only |
| $y(t)=x(t-2)$ | Yes | Past input only |
| $y(t)=x(t+2)$ | No | Future input |
| $y[k]=x[k]+x[k-1]$ | Yes | Present and past inputs |
| $y[k]=x[k]+x[k+1]$ | No | Needs the next input sample |

> [!warning] Check negative times too
> For example, $y(t)=x(2t)$ uses a future input whenever $t>0$, so it is noncausal on the full real time axis. Checking one convenient time is not enough to prove causality.

### Example: Series RC System

With current input $i(t)$ and voltage output $v(t)$,

$$
v(t_0)=Ri(t_0)+\frac1C\int_{-\infty}^{t_0}i(\tau)\,d\tau.
$$

The resistor term uses the present current. The capacitor term uses current only up to $t_0$. Therefore, this system is causal.

### Example: Forward-Looking Sum

$$
y[k]=x[k]+x[k+1]+x[k+2]+x[k+3]+x[k+4].
$$

The output at index $k$ requires four future samples, so the system is noncausal.

Noncausal models are useful when processing recordings whose future samples are already available. Real-time feedback systems ordinarily need causal behaviour.

## Electrical Networks as System Models

A **system model** is a mathematical relation between the input and output of a physical system. For electrical circuits, derive it using Kirchhoff's laws and the element relations.

### Essential Laws

| Law or element | Equation |
| --- | --- |
| Kirchhoff's current law (KCL) | Total current entering a node equals total current leaving |
| Kirchhoff's voltage law (KVL) | Signed sum of voltages around a closed loop is zero |
| Resistor | $v_R(t)=Ri_R(t)$ |
| Inductor | $v_L(t)=L\dfrac{di_L(t)}{dt}$ |
| Capacitor | $i_C(t)=C\dfrac{dv_C(t)}{dt}$ |

Element equations use the **passive sign convention**: the reference current enters the terminal marked positive for the element voltage.

The capacitor voltage can also be written as

$$
v_C(t)=v_C(t_0)+\frac1C\int_{t_0}^{t}i_C(\tau)\,d\tau.
$$

The lecture uses the form

$$
v_C(t)=\frac1C\int_{-\infty}^{t}i_C(\tau)\,d\tau,
$$

which assumes the appropriate zero initial voltage in the distant past and convergence of the integral.

### General Procedure

1. Identify the input and the required output.
2. Assign current directions and voltage polarities.
3. Write KCL or KVL equations.
4. Substitute the element relations.
5. Eliminate intermediate currents or voltages.
6. Express the result using only the input, output, and their derivatives.

## Example 1: Series RLC Circuit

The input is the applied voltage $x(t)$. The output is the series current $y(t)$, which flows through all three elements.
![Example 1](./images/example1.png)

### Write KVL

The source voltage equals the sum of the resistor, inductor, and capacitor voltage drops:

$$
x(t)=v_R(t)+v_L(t)+v_C(t).
$$

Substitute the element relations:

$$
\boxed{x(t)=Ry(t)+L\frac{dy(t)}{dt}+\frac1C\int_{-\infty}^{t}y(\tau)\,d\tau.}
$$

### Differentiate to Remove the Integral

Differentiate every term with respect to $t$:

$$
\frac{dx(t)}{dt}
=R\frac{dy(t)}{dt}+L\frac{d^2y(t)}{dt^2}+\frac1C y(t).
$$

Therefore, the input-output differential equation is

$$
\boxed{L\frac{d^2y(t)}{dt^2}+R\frac{dy(t)}{dt}+\frac1C y(t)=\frac{dx(t)}{dt}.}
$$

> [!important] Differentiate the input too
> Removing the capacitor's integral requires differentiating the entire equation, so the right-hand side becomes $x'(t)$, not $x(t)$. Initial conditions must remain consistent with the original circuit equation.

## The Differential Operator

Define

$$
\boxed{Dz(t)=\frac{dz(t)}{dt},\qquad D^2z(t)=\frac{d^2z(t)}{dt^2}.}
$$

The RLC equation becomes

$$
\boxed{\left(LD^2+RD+\frac1C\right)y(t)=Dx(t).}
$$

For constant-coefficient differential equations, polynomials in $D$ can be expanded and combined algebraically to eliminate intermediate variables.

> [!note] $D$ acts on a function
> $(D+7)x(t)$ means $x'(t)+7x(t)$. It does not mean multiplication by an ordinary numerical value of $D$.

## Example 2: Two-Mesh RL Network

The circuit contains a $2\,\Omega$ resistor and $2\,\mathrm H$ inductor in the left mesh, a shared $3\,\Omega$ resistor, and a $1\,\mathrm H$ inductor and $4\,\Omega$ resistor in the right mesh.

The input is the applied voltage $x(t)$. The output $y(t)$ is the current through the $2\,\Omega$ resistor.

Choose clockwise mesh currents $y_1(t)$ and $y_2(t)$. Then

$$
y(t)=y_1(t).
$$

In the shared resistor, the mesh currents oppose each other. Its current in the left-mesh direction is $y_1-y_2$; in the right-mesh direction it is $y_2-y_1$.
![Example 2](./images/example2.png)

### Left-Mesh KVL

$$
x(t)=2y_1(t)+2Dy_1(t)+3[y_1(t)-y_2(t)].
$$

Collecting terms,

$$
\boxed{(2D+5)y_1(t)-3y_2(t)=x(t).}\tag{1}
$$

### Right-Mesh KVL

$$
4y_2(t)+3[y_2(t)-y_1(t)]+Dy_2(t)=0.
$$

Therefore,

$$
\boxed{-3y_1(t)+(D+7)y_2(t)=0.}\tag{2}
$$

### Eliminate the Intermediate Current

Apply $(D+7)$ to equation (1):

$$
(D+7)(2D+5)y_1-3(D+7)y_2=(D+7)x.
$$

From equation (2),

$$
(D+7)y_2=3y_1.
$$

Substituting gives

$$
[(D+7)(2D+5)-9]y_1=(D+7)x.
$$

Expand the operator polynomial:

$$
(D+7)(2D+5)-9
=2D^2+5D+14D+35-9
=2D^2+19D+26.
$$

Since $y=y_1$,

$$
\boxed{(2D^2+19D+26)y(t)=(D+7)x(t).}
$$

In derivative notation,

$$
\boxed{2\frac{d^2y(t)}{dt^2}+19\frac{dy(t)}{dt}+26y(t)=\frac{dx(t)}{dt}+7x(t).}
$$

### Matrix Form Used in the Lecture

The same mesh equations can be written as

$$
\begin{bmatrix}
2D+5&-3\\
-3&D+7
\end{bmatrix}
\begin{bmatrix}y_1(t)\\y_2(t)\end{bmatrix}
=
\begin{bmatrix}x(t)\\0\end{bmatrix}.
$$

The determinant of the operator matrix is

$$
(2D+5)(D+7)-(-3)(-3)=2D^2+19D+26.
$$

The lecture uses a formal Cramer's-rule calculation to obtain the same differential equation. Direct elimination avoids needing to interpret division by a differential operator. Solving for a particular response also requires initial conditions.

## Exam Reminders

- Causality concerns which input times are needed, not whether the output itself is zero before $t=0$.
- Test causality, linearity, and time invariance separately.
- A shared resistor in mesh analysis uses a difference of mesh currents.
- Keep the specified output in view: eliminate other circuit variables, not the output.
- When applying an operator to an equation, apply it to every term on both sides.
- An input-output differential equation describes the relation; initial conditions select the particular response.
