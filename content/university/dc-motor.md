---
title: DC Motor
---

This lab used a separately excited motor to compare two ways of controlling speed, then used a dynamometer to compare the load characteristics of shunt and series motors.

![ECE260 Lab 4](./images/ece260-lab4.jpeg)

## Motor connections

| Configuration | Armature and field connection |
|---|---|
| Separately excited | Armature on variable DC **7–N**. Shunt field and rheostat on fixed DC **8–N**. |
| Shunt | Armature and shunt field branches in parallel across variable DC **7–N**. Supply current is $I_a+I_f$. |
| Series | Series field and armature in one path across variable DC **7–N**. The same current flows through both. |

Motor terminals are **1–2** (armature), **5–6** (shunt field), and **3–4** (series field). The separately excited and shunt setups use the same field winding. Their speed–torque curves are practically identical if armature voltage, field current, and machine parameters are the same throughout the test.

## The two equations behind the lab

$$
E_a=V_a-I_aR_a=k\Phi\omega,\qquad
T_e=k\Phi I_a,\qquad
\omega=\frac{2\pi N}{60}.
$$

$E_a$ is internal back EMF, $V_a$ is armature terminal voltage, $I_a$ is armature current, and $\Phi$ is field flux. $T_e$ is electromagnetic torque developed inside the motor. Corrected meter $T$ measures shaft output torque after the motor's internal rotational losses.

- **Raise armature voltage at fixed flux.** Back EMF and speed rise.
- **Weaken the field at fixed armature voltage and light load.** The motor generates less back EMF per rpm, so it speeds up.
- **Increase load at fixed armature voltage and flux.** The motor draws more current to develop more torque. The larger $I_aR_a$ drop leaves less back EMF, so speed falls.

## What we changed, held fixed, and plotted

| Section | Change | Hold fixed | Graphs (y vs. x) |
|---|---|---|---|
| 1. Armature voltage control | Voltage knob from 0% to 80% in 10% steps | $I_2=200$ mA, no applied load | $N$ vs. $E_1$, $I_1$ vs. $N$ |
| 2. Field current control | Start at minimum rheostat resistance, record maximum field current, then decrease field current starting near 400 mA in 50 mA steps | $E_1=120$ V, no applied load | $N$ vs. $I_2$, $I_1$ vs. $N$ |
| 3. Shunt load test | Increase dynamometer torque in 0.2 N·m steps, with 1.0 N·m as the manual's target endpoint | $I_2=400$ mA and the $E_1$ established at the initial 1500 rpm setting | $N$ vs. $T$, $T$ vs. $I_1$ |
| 4. Series load test | Same dynamometer torque sweep | The measured $E_1$ established at the initial 1500 rpm setting | $N$ vs. $T$, $T$ vs. $I_1$ |

In the load tests, **1500 rpm is the starting condition**. Keep the specified voltage and field settings constant and let speed vary with load.

## What the graphs showed

### Armature voltage control

Speed increased approximately linearly with armature voltage over most of the measured range. Armature input power $E_1I_1$ increased because both voltage and current rose. This method is generally used from **zero to base speed** at rated field excitation.

### Field current control

At a fixed armature voltage, speed fell as field current increased. Read the same curve in reverse to see how field weakening increases speed. Armature current rose with speed in this test because the weaker field produced less torque per amp, while friction and windage consumed more power at higher speed.

Field weakening is generally used **above base speed**. Below base speed, reduce armature voltage while keeping rated field excitation.

### Shunt motor under load

Speed decreased approximately linearly. With nearly constant flux,

$$
\omega=\frac{V_a}{k\Phi}-\frac{R_a}{(k\Phi)^2}T_e.
$$

This predicts a shallow negative speed–torque slope. Torque also rose approximately linearly with armature current because $T_e=k\Phi I_a$ and $\Phi$ stayed nearly fixed.

### Series motor under load

As load increases, armature current rises, increasing the armature voltage drop and strengthening the series field. Both effects reduce speed.

Before magnetic saturation, $\Phi\propto I_a$, giving $T_e\propto I_a^2$. As the iron saturates, flux rises more slowly with current, so torque becomes closer to linear with current. This explains why the measured torque–current curve looked almost straight over the tested range.

> [!note] Lab terminology
> **Torque–speed** is the mechanical characteristic. **Torque–current** is the electrical characteristic. For the torque–current plots, put current on the x-axis and corrected shaft torque on the y-axis.

