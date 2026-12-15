---
title: Induction Motors
---

## Operating Principle

- Three-phase stator currents produce a rotating magnetic field.
- Relative motion induces rotor voltage and current, producing torque.
- No external rotor field excitation is required.
- Motor speed varies with load and is below synchronous speed during motoring.
- Starting current is typically 5–7 times rated current; the machine consumes reactive power in both motoring and generating modes.

| Rotor type | Characteristics |
|---|---|
| Squirrel cage | Shorted conducting bars; rugged, low maintenance; skewed bars reduce noise and improve torque uniformity |
| Wound rotor | Three-phase windings, brushes and slip rings; external resistance allows higher starting torque and lower starting current; more maintenance |

## Slip and Speed

$$
n_s=\frac{120f_e}{P},\qquad s=\frac{n_s-n_m}{n_s}
$$

$$
n_m=(1-s)n_s,\qquad \omega_m=\frac{2\pi n_m}{60}=(1-s)\omega_s
$$

$$
f_r=sf_e
$$

- $P$: number of poles; $f_e$: supply frequency; $f_r$: rotor frequency.
- Starting / locked rotor: $s=1$, $f_r=f_e$.
- Synchronous speed: $s=0$, no induced rotor voltage, current or torque.

## Equivalent Circuit

An induction motor is a **rotating transformer**. Rotor voltage and reactance depend on slip:

$$
E_R=sE_{R0},\qquad X_R=sX_{R0}
$$

$$
I_R=\frac{sE_{R0}}{R_R+jsX_{R0}}=\frac{E_{R0}}{R_R/s+jX_{R0}}
$$

Referred to stator: $a_{eff}=N_S/N_R$, $R_2=a_{eff}^2R_R$, $X_2=a_{eff}^2X_{R0}$.

$$
Z_2=\frac{R_2}{s}+jX_2
$$

$$
Z_{eq}=R_1+jX_1+(R_C\parallel jX_M\parallel Z_2)
$$

$$
I_1=\frac{V_\phi}{Z_{eq}},\qquad E_1=V_\phi-I_1(R_1+jX_1),\qquad I_2=\frac{E_1}{Z_2}
$$

- $R_1,X_1$: stator resistance and leakage reactance.
- $R_2,X_2$: referred rotor resistance and leakage reactance.
- $R_C$: core loss resistance; $X_M$: magnetizing reactance.
- Air gap reduces $X_M$, so the magnetizing branch should not be neglected.

$$
\frac{R_2}{s}=\underbrace{R_2}_{\text{rotor copper loss}}+\underbrace{\frac{R_2(1-s)}{s}}_{\text{mechanical power conversion}}
$$

## Power Flow

$$
P_{in}\rightarrow P_{AG}\rightarrow P_{conv}\rightarrow P_{out}
$$

| Quantity | Formula |
|---|---|
| Input power | $P_{in}=\sqrt{3}V_LI_L\cos\theta$ |
| Stator copper loss | $P_{SCL}=3\lvert I_1\rvert^2R_1$ |
| Core loss | $P_{core}=3\lvert E_1\rvert^2/R_C$ |
| Air-gap power | $P_{AG}=P_{in}-P_{SCL}-P_{core}=3\lvert I_2\rvert^2R_2/s$ |
| Rotor copper loss | $P_{RCL}=3\lvert I_2\rvert^2R_2=sP_{AG}$ |
| Converted power | $P_{conv}=(1-s)P_{AG}$ |
| Output power | $P_{out}=P_{conv}-P_{F\&W}-P_{stray}$ |
| Efficiency | $\eta=P_{out}/P_{in}\times100\%$ |

> [!important] Core loss convention (slides 24–26)
> If core loss is lumped into rotational losses, omit $R_C$ from the circuit and use $P_{AG}=P_{in}-P_{SCL}$ and $P_{out}=P_{conv}-P_{rot}$. Do not subtract core loss twice.

## Torque

$$
\boxed{\tau_{ind}=\frac{P_{AG}}{\omega_s}=\frac{P_{conv}}{\omega_m}}
$$

$$
\boxed{\tau_{load}=\frac{P_{out}}{\omega_m}}
$$

- Use rad/s for angular speed; $1\text{ hp}\approx746\text{ W}$.
- Induced torque uses converted or air-gap power; load torque uses shaft output power.

## Exam Problem Recognition

| Given | Approach |
|---|---|
| Frequency, poles, slip | $n_s\rightarrow n_m\rightarrow f_r$ |
| Rated hp and speed | $P_{out}\rightarrow\omega_m\rightarrow\tau_{load}$ |
| Equivalent circuit parameters | $V_\phi\rightarrow Z_{eq}\rightarrow I_1,I_2\rightarrow$ power flow |
| Air-gap or converted power | Use $P_{RCL}=sP_{AG}$ and $P_{conv}=(1-s)P_{AG}$ |

- Y-connected: $V_\phi=V_L/\sqrt{3}$, $I_L=\lvert I_1\rvert$.
- Delta-connected: $V_\phi=V_L$, $I_L=\sqrt{3}\lvert I_1\rvert$.
- With $V_\phi$ as reference, $PF=\cos(\angle I_1)$.

## Torque-Speed Characteristic

Using the Thévenin equivalent of the stator circuit:

$$
V_{TH}=V_\phi\frac{jX_M}{R_1+j(X_1+X_M)},\qquad Z_{TH}=(R_1+jX_1)\parallel jX_M
$$

When $X_M\gg R_1,X_1$:

$$
|V_{TH}|\approx V_\phi\frac{X_M}{X_1+X_M},\quad R_{TH}\approx R_1\left(\frac{X_M}{X_1+X_M}\right)^2,\quad X_{TH}\approx X_1
$$

$$
|I_2|=\frac{|V_{TH}|}{\sqrt{(R_{TH}+R_2/s)^2+(X_{TH}+X_2)^2}}
$$

$$
\boxed{\tau_{ind}=\frac{3|V_{TH}|^2(R_2/s)}{\omega_s[(R_{TH}+R_2/s)^2+(X_{TH}+X_2)^2]}}
$$

- $\omega_s=2\pi n_s/60$, $n_s=120f_e/P$, $n_m=(1-s)n_s$.
- Starting: $s=1$; synchronous speed: $s=0$ (zero torque); generating: $s<0$.
- Acceleration requires sufficient induced torque to overcome load and losses.
- At fixed slip and frequency, $\tau\propto V^2$.

### Operating Regions

| Region | Behaviour |
|---|---|
| Low slip (normal operation) | $\tau_{ind}\approx Ks$; load increases, slip increases, speed decreases slightly |
| Moderate slip | Pullout torque occurs (typically 2–3 times full-load torque) |
| High slip | Rotor power factor decreases; torque falls beyond the pullout point as slip increases |

$$
PF_R=\cos\left(\tan^{-1}\frac{sX_{R0}}{R_R}\right)
$$

## Maximum Torque

$$
D=\sqrt{R_{TH}^2+(X_{TH}+X_2)^2}
$$

$$
\boxed{s_{max}=\frac{R_2}{D}},\qquad n_{\tau_{max}}=(1-s_{max})n_s
$$

$$
\boxed{\tau_{max}=\frac{3|V_{TH}|^2}{2\omega_s(R_{TH}+D)}}
$$

- Increasing $R_2$ increases $s_{max}$ and decreases the speed at maximum torque, but does not change $\tau_{max}$.
- Maximum torque at starting: set $s_{max}=1$, so total rotor resistance referred to the stator must equal $D$.
- Required additional referred resistance: $R_{ext}=D-R_2$ (if positive).

## Starting Methods

Inrush current is typically 5–8 times rated current and may cause a supply voltage dip.

$$
I_{start}\propto V,\qquad \tau_{start}\propto V^2
$$

| Method | Starting characteristics |
|---|---|
| Direct-on-line (DOL) | Full voltage; high current and torque |
| Star–delta | Start in Y; switch to delta at 75–80% rated speed; line current and torque are 1/3 of DOL values |
| Autotransformer | Motor voltage $aV$; motor current $aI_{DOL}$; supply current $a^2I_{DOL}$; torque $a^2\tau_{DOL}$ |
| Soft starter | Thyristors gradually increase RMS voltage; at voltage $aV$, supply current $aI_{DOL}$ and torque approximately $a^2\tau_{DOL}$ |
| Rotor resistance | Wound-rotor only; raises starting torque toward its maximum and lowers starting current; remove resistance during acceleration to improve efficiency |
| VFD | Listed as a starting method in the slides; not developed in Part B |

## Exam Problem Recognition

- **Torque/load changes near synchronous speed:** use $s_2/s_1\approx\tau_2/\tau_1$, then $n_2=(1-s_2)n_s$.
- **Starting torque:** substitute $s=1$ into the torque equation.
- **Maximum/pullout torque:** calculate Thévenin parameters, $s_{max}$, $\tau_{max}$, and speed.
- **Rotor resistance changes:** recalculate $s_{max}$ and starting torque; maximum torque stays constant.
- **Reduced-voltage starting:** distinguish motor current from supply line current.

## Speed Control

The operating speed is determined by the intersection of the motor and load torque-speed curves.

### Line Voltage Control

- At fixed frequency and slip, $\tau_{ind}\propto V^2$.
- Lower voltage reduces torque, increasing operating slip and reducing speed for typical fan/pump loads.
- Higher slip increases the fraction of air-gap power lost as rotor copper loss: $P_{RCL}=sP_{AG}$.
- Limited speed range; mainly suitable for fans, pumps and soft starting.

### Line Frequency Control (VFD)

$$n_s=\frac{120f_e}{P},\qquad V\approx4.44fN\phi$$

Base speed = synchronous speed at rated frequency.

| | Below base speed | Above base speed |
|---|---|---|
| Voltage | $V/f=\text{constant}$ | $V=V_{rated}$ |
| Flux | Approximately constant | Decreases with frequency |
| Torque capability | Approximately constant | Decreases |
| Rated output power | Increases with frequency | Approximately constant operating region |

Maximum (pullout) torque is distinct from rated torque capability; above base speed it decreases approximately as $1/f^2$ when resistance is negligible.

**VFD:** fixed AC → rectifier → DC-link capacitor → PWM inverter → variable-voltage, variable-frequency AC.

PWM pulse widths control fundamental voltage magnitude; the modulation frequency controls output frequency.

## Induction Motor Tests

All AC circuit calculations below use **per-phase RMS voltage/current** and total three-phase measured power.

### 1. DC Test — Find $R_1$

At steady DC, reactance is zero and no rotor current is induced.

$$R_{DC}=\frac{V_{DC}}{I_{DC}}$$

$$R_1=\begin{cases}R_{DC}/2 & \text{Y-connected}\\3R_{DC}/2 & \Delta\text{-connected}\end{cases}$$

### 2. No-Load Test — Find $X_M$ and rotational losses

- Rated voltage, rotor free to rotate, $s\approx0$.
- $R_2/s$ is large, so $I_2\approx0$ and rotor copper loss is negligible.

$$P_{rot}\approx P_{NL}-3|I_{\phi,NL}|^2R_1$$

$$|Z_{NL}|=\frac{V_{\phi,NL}}{|I_{\phi,NL}|}\approx X_1+X_M$$

$$X_M\approx |Z_{NL}|-X_1$$

Here rotational losses include core, friction and windage losses. Separate $R_C$ cannot be determined from this single measurement.

### 3. Locked-Rotor Test — Find $R_2,X_1,X_2$

- Rotor stationary: $s=1$; apply reduced voltage until rated current flows.
- Magnetizing branch is neglected; reduced test frequency (e.g. 15 Hz) may be used.

$$|Z_{LR}|=\frac{V_{\phi,LR}}{|I_{\phi,LR}|},\qquad R_{LR}=\frac{P_{LR}}{3|I_{\phi,LR}|^2}$$

$$R_2=R_{LR}-R_1$$

$$X'_{LR}=\sqrt{|Z_{LR}|^2-R_{LR}^2}$$

Correct reactance to rated frequency:

$$X_{LR}=\frac{f_{rated}}{f_{test}}X'_{LR}$$

If equal leakage reactances are assumed:

$$X_1=X_2=\frac{X_{LR}}{2}$$

> [!important] Exam reminders
> - Y: $V_\phi=V_L/\sqrt3$, $I_\phi=I_L$.
> - Delta: $V_\phi=V_L$, $I_\phi=I_L/\sqrt3$.
> - Frequency correction applies to reactance, not resistance.
> - Find $X_1$ from the locked-rotor test before calculating $X_M$.

## Example 5 — Test Data to Maximum Torque

Slides 14–17: 208 V, 60 Hz, four-pole, Y-connected motor.

Using the lecture's rounded results:

| Parameter | Value |
|---|---:|
| $R_1$ | $0.243\ \Omega$ |
| $R_2$ | $0.151\ \Omega$ |
| $X_1=X_2$ | $0.67\ \Omega$ |
| $X_M$ | $14.03\ \Omega$ |
| $P_{rot}$ | $371.3\ \mathrm W$ |

Using the approximate Thévenin circuit:

$$s_{max}=\frac{R_2}{\sqrt{R_{TH}^2+(X_{TH}+X_2)^2}}\approx0.11$$

$$\tau_{max}=\frac{3|V_{TH}|^2}{2\omega_s\left(R_{TH}+\sqrt{R_{TH}^2+(X_{TH}+X_2)^2}\right)}\approx66.2\ \mathrm{N\cdot m}$$

**Problem-solving order:** DC test → locked-rotor test → no-load test → equivalent circuit → Thévenin equivalent → maximum torque.
