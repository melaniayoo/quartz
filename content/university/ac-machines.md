---
title: AC Machines
---

# Lab 5 – AC Machines

## 1. Synchronous Generator

### Construction
- **Stator:** 3-phase armature windings, AC output.
- **Rotor:** DC field winding, 4 magnetic poles.
- **Slip rings and brushes:** Supply DC current to the rotating field winding.
- **Exciter knob:** Controls field current and magnetic flux.
- **Prime mover:** Supplies mechanical energy.

### Generated EMF

$$
E_A=K\phi\omega_m
$$

- Without field current: small voltage due to residual magnetism.
- Without rotation: no sustained induced EMF, even with magnetic flux.
- Three-phase voltages have equal amplitudes and frequencies, separated by $120^\circ$.

### Speed and Field Current

$$
n_s=\frac{120f}{P}
$$

| Parameter | Increase speed | Increase field current |
|---|---|---|
| Induced voltage | Increases | Increases |
| Frequency | Increases | Constant |
| Phase shift | Constant | Constant |

### Voltage Regulation

$$
E_A=V_\phi+I_A(R_A+jX_S)
$$

Increasing load current decreases terminal voltage due to internal impedance.

For this lab:

$$
VR=\frac{V_{NL}-V_{FL}}{V_{NL}}\times100\%
$$

> [!note]
> The conventional textbook formula uses $V_{FL}$ as the denominator.

---

## 2. Induction Motor

- Three-phase stator currents produce a rotating magnetic field.
- Rotor currents are induced by the rotating magnetic field.
- Interaction between magnetic fields produces torque.
- Interchanging any two phases reverses the rotation direction.

### Slip

$$
s=\frac{n_s-n_m}{n_s}
$$

- Starting or blocked rotor: $s=1$
- No load: $s\approx0$
- Increasing load: speed decreases and slip increases.

Starting current is much higher than running current because the effective input impedance is low at standstill.

---

## 3. Induction Motor Parameter Tests

### DC Resistance Test

Determines stator resistance $R_1$.

$$
R_1=\frac{V_{DC}}{2I_{DC}}
$$

Two Y-connected windings are measured in series.

- Zero resistance: short circuit.
- Infinite resistance: open circuit.
- Due to skin effect, $R_{AC}>R_{DC}$.

### No-Load Test

Determines approximate core-loss resistance $R_C$ and magnetizing reactance $X_M$.

$$
PF=\cos\phi=\frac{P}{\sqrt{P^2+Q^2}}
$$

$$
I_{RC}=I_0\cos\phi,\qquad I_{XM}=I_0\sin\phi
$$

$$
R_C=\frac{V_\phi}{I_{RC}},\qquad X_M=\frac{V_\phi}{I_{XM}}
$$

- Low power factor.
- Active power supplies mechanical and electrical losses.
- Reactive power establishes magnetic flux.

### Blocked-Rotor Test

Determines equivalent series impedance at $s=1$.

$$
R_{eq}=R_1+R_2'=\frac{P}{3I_\phi^2}
$$

$$
Z_{eq}=\frac{V_\phi}{I_\phi}
$$

$$
X_{eq}=X_1+X_2'=\sqrt{Z_{eq}^2-R_{eq}^2}
$$

Reduced voltage is applied to prevent excessive current and winding damage.

| Test | Parameters |
|---|---|
| DC test | $R_1$ |
| No-load test | Approximate $R_C$, $X_M$ |
| Blocked-rotor test | $R_{eq}$, $Z_{eq}$, $X_{eq}$ |

---

## 4. Two-Wattmeter Method

$$
P=P_1+P_2
$$

For a balanced three-phase system:

$$
|Q|=\sqrt3|P_2-P_1|
$$

One wattmeter reading becomes negative when $PF<0.5$.

---

## 5. Torque-Speed Characteristics

As mechanical load increases:

| Parameter | Behaviour |
|---|---|
| Rotor speed | Decreases |
| Slip | Increases |
| Active power | Increases approximately linearly |
| Reactive power | Increases slightly |
| Stator current | Increases nonlinearly |
| Efficiency | Increases, reaches maximum, then decreases |

### Mechanical Power and Efficiency

$$
\omega_m=\frac{2\pi n_m}{60}
$$

$$
P_{out}=T\omega_m
$$

$$
\eta=\frac{P_{out}}{P_{in}}\times100\%
$$

Efficiency decreases after reaching maximum because variable copper losses become dominant.

$$
P_{cu}=I^2R
$$

---

## 6. Experimental Results

| Parameter | Result |
|---|---:|
| Synchronous speed | 1800 rpm |
| Generator voltage regulation | 8.11% |
| Stator resistance $R_1$ | 12.03 Ω |
| No-load PF | 0.16 |
| Blocked-rotor PF | 0.60 |
| Equivalent resistance | 19.23 Ω |
| Equivalent impedance | 32.27 Ω |
| Equivalent reactance | ≈ 25.9 Ω |
| Starting current | 3.093 A |
| Running current | 0.666 A |
| Final slip | 7.06% |
| Maximum calculated efficiency | 68.21% |

> [!important] Key Takeaways
> - Speed controls generator voltage and frequency.
> - Field current controls generator voltage.
> - Induction motors require slip to produce torque.
> - No-load and blocked-rotor tests determine equivalent circuit parameters.
> - Reactive power establishes magnetic flux, while active power supplies useful work and losses.

