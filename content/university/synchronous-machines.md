---
title: Synchronous Machines
---

## Operating Principle

- Generator: mechanical → electrical power; motor: electrical → mechanical power.
- Rotor field winding receives DC excitation; rotating flux induces three-phase AC voltage in stator armature windings (120° electrical separation).
- Prime mover drives the generator; slip rings and brushes can supply rotor excitation.
- Permanent-magnet generator needs no DC excitation, but flux is not easily controlled.

$$
f_e=\frac{Pn_m}{120},\qquad n_m=\frac{120f_e}{P},\qquad \omega_m=\frac{2\pi n_m}{60}
$$

| Rotor | Characteristics |
|---|---|
| Salient | Many poles, low speed, nonuniform air gap, hydro turbines |
| Cylindrical | 2–4 poles, high speed, uniform air gap, steam/gas turbines |

## Generator Equivalent Circuit

$$
\boxed{E_A=V_\phi+I_A(R_A+jX_s)}
$$

- $R_A$: armature resistance.
- $X_s=X_{ar}+X_{al}$: armature reaction + leakage reactance.
- $E_A$: internal generated voltage; $V_\phi$: terminal phase voltage.
- No load: $I_A=0\Rightarrow E_A=V_\phi$.
- At constant speed, increasing field current increases flux and $|E_A|$.

$$
E_A\propto\phi\omega_m,\qquad I_F=\frac{V_F}{R_F+R_{adj}}
$$

| Connection | Phase voltage | Phase current magnitude |
|---|---|---|
| Y | $V_L/\sqrt3$ | $I_L$ |
| Delta | $V_L$ | $I_L/\sqrt3$ |

Take $V_\phi$ as reference: $I_A=|I_A|\angle(-\theta)$ for lagging PF, $I_A=|I_A|\angle(+\theta)$ for leading PF, where $\theta=\cos^{-1}(PF)$. Multiplication by $j$ rotates a phasor by +90°.

## Voltage Regulation

$$
VR=\frac{V_{T,NL}-V_{T,FL}}{V_{T,FL}}\times100\%
$$

At unchanged speed and excitation, use $|E_A|$ as the no-load **phase** voltage (convert to line voltage if needed).

| Load PF | Typical VR |
|---|---|
| Lagging | Large positive |
| Unity | Small positive |
| Leading | Often negative |

To restore terminal voltage under a lagging load: decrease field resistance → increase $I_F$ → increase flux → increase $|E_A|$.

## Power and Torque

$$
P_{out}=3\operatorname{Re}(V_\phi I_A^*)=\sqrt3 V_L I_L\cos\theta
$$
$$
Q_{out}=3\operatorname{Im}(V_\phi I_A^*)
$$

With generator current directed outward, lagging load means positive supplied $Q$.

- $\delta=\angle E_A-\angle V_\phi$: torque angle.
- $\gamma$: angle between $E_A$ and $I_A$.

When $R_A\ll X_s$:

$$
P_{out}\approx\frac{3|V_\phi||E_A|}{X_s}\sin\delta
$$
$$
P_{max}=\frac{3|V_\phi||E_A|}{X_s},\qquad \tau_{max}=\frac{P_{max}}{\omega_m}
$$

- Generator: $0<\delta<90^\circ$; motor: $-90^\circ<\delta<0$ (lecture's generator sign convention, neglecting resistance).
- Static stability limit: $\delta=90^\circ$; typical full-load generator angle 15–20°.

## Power Flow and Efficiency

$$
P_{in}=\tau_{app}\omega_m
$$
$$
P_{conv}=P_{in}-P_{stray}-P_{F\&W}-P_{core}
$$
$$
P_{conv}=3\operatorname{Re}(E_AI_A^*)=\tau_{ind}\omega_m
$$
$$
P_{cu}=3|I_A|^2R_A,\qquad P_{out}=P_{conv}-P_{cu}
$$
$$
\eta=\frac{P_{out}}{P_{in}}\times100\%
$$

Lecture convention (slide 35): separate DC field power is neglected in efficiency calculation.

## Exam Problem Recognition

| Given | Approach |
|---|---|
| Rated kVA and line voltage | $I_L=S/(\sqrt3 V_L)$; convert to phase quantities |
| Rated PF and current | Form current phasor; use generator KVL to find $E_A$ |
| No-load voltage and load impedance | Find $E_A$ from no-load voltage; solve per-phase circuit |
| Load removed | $I_A=0$; use $E_A$ to find no-load terminal voltage |
| Torque angle and reactance | Power-angle equation if resistance negligible |
| Efficiency and losses | Follow power flow; distinguish applied and induced torque |

## Induced Voltage

From Faraday's law, for sinusoidal flux:

$$
e_a(t)=2\pi f N_a\phi_f\cos(\omega t),\qquad |E_A|=\frac{2\pi f N_a\phi_f}{\sqrt{2}}
$$

At constant speed, increasing field current $I_F$ increases $\phi_f$ and $|E_A|$ until magnetic saturation.

## Equivalent Circuit Tests

| Test | Condition | Measured characteristic |
|---|---|---|
| Open circuit (OC) | Rated speed, no load | $V_{OC}$ versus $I_F$ (OCC) |
| Short circuit (SC) | Rated speed, terminals shorted | $I_{SC}$ versus $I_F$ (SCC) |
| DC resistance | Standstill, DC applied | Armature resistance |

- OCC: initially linear (air-gap line), then saturates.
- SCC: approximately linear.
- OC: $I_A=0$, so $|E_A|=V_{\phi,OC}$.
- SC: $V_\phi=0$, so $E_A=I_A(R_A+jX_s)$.

### DC Resistance Test

$$
R_{DC}=\frac{V_{DC}}{I_{DC}},\qquad R_{A,Y}=\frac{R_{DC}}{2},\qquad R_{A,\Delta}=\frac{3R_{DC}}{2}
$$

AC resistance is slightly higher due to skin effect: $R_{A,AC}=kR_{A,DC}$, typically $k=1.25$ (if correction is required).

### Synchronous Reactance

Use OC and SC measurements at the **same field current**:

$$
|Z_s|=\frac{V_{\phi,OC}}{|I_{A,SC}|},\qquad X_s=\sqrt{|Z_s|^2-R_A^2}
$$

- Actual OCC voltage gives saturated reactance at that operating point.
- Air-gap line voltage gives unsaturated reactance.
- Convert line values to phase values first.

## Generator Calculations

$$
E_A=V_\phi+(R_A+jX_s)I_A,\qquad X_s=2\pi f L_s
$$

| Connection | Phase voltage | Phase current magnitude |
|---|---|---|
| Y | $V_L/\sqrt{3}$ | $I_L$ |
| Delta | $V_L$ | $I_L/\sqrt{3}$ |

With $V_\phi$ as reference, $\theta=\cos^{-1}(PF)$:
- Lagging: $I_A=|I_A|\angle(-\theta)$.
- Leading: $I_A=|I_A|\angle(+\theta)$.

### Voltage Regulation

At unchanged field current and speed:

$$
VR=\frac{V_{NL}-V_{FL}}{V_{FL}}\times100\%=\frac{|E_A|-|V_\phi|}{|V_\phi|}\times100\%
$$

Use consistent phase or line voltages. Lagging PF generally gives positive VR; unity PF gives small positive VR; leading PF may give negative VR.

**Known terminal voltage:** calculate $E_A$, then use OCC to find $I_F$ (convert $E_A$ to line voltage if OCC uses line voltage).

**Known no-load voltage / fixed excitation:** $|E_A|$ is known, but its angle is not. For $R_A\approx0$:

$$
V_\phi=\sqrt{|E_A|^2-(X_s|I_A|\cos\theta)^2}\mp X_s|I_A|\sin\theta
$$

Use minus for lagging, plus for leading; the last term is zero at unity PF. This is the normal positive-voltage solution (slides 16–17).

## Power, Torque and Efficiency

$$
P_{out}=\sqrt{3}V_L I_L PF,\qquad P_{cu}=3|I_A|^2R_A
$$

$$
P_{conv}=P_{out}+P_{cu},\qquad P_{in}=P_{conv}+P_{core}+P_{F\&W}+P_{stray}
$$

$$
\eta=\frac{P_{out}}{P_{in}}\times100\%,\qquad \tau_{app}=\frac{P_{in}}{\omega_m},\qquad \tau_{ind}=\frac{P_{conv}}{\omega_m}
$$

$$
n_m=\frac{120f}{P},\qquad \omega_m=\frac{2\pi n_m}{60}
$$

Field circuit losses are ignored in the lecture examples.

## Exam Problem Recognition

| Given | Approach |
|---|---|
| OC, SC, DC measurements | $R_A\rightarrow Z_s\rightarrow X_s$ |
| Rated kVA, voltage, PF | $I_L=S/(\sqrt{3}V_L)\rightarrow I_A\rightarrow E_A\rightarrow VR$ |
| OCC and required terminal voltage | Calculate $\lvert E_A\rvert$, read $I_F$ from OCC |
| No-load voltage and load current | Fixed $\lvert E_A\rvert$, solve phasor magnitude equation for $V_\phi$ |
| Mechanical and electrical losses | Power flow, efficiency, applied/induced torque |

## Synchronous Motor Fundamentals

- Converts electrical power into mechanical power.
- Rotor DC excitation produces a magnetic field that locks to the rotating stator field, with a fixed angular displacement under load.
- Constant speed from no load to full load (while synchronized):

$$
n_m=n_s=\frac{120f_e}{P},\qquad \omega_m=\frac{2\pi n_m}{60}
$$

- Not inherently self-starting at fixed supply frequency. Starting methods: gradually increase supply frequency, or use damper windings to accelerate near synchronous speed before applying DC excitation. The lecture describes shorting the disconnected field winding during damper starting to avoid high induced voltage.

## Equivalent Circuit

$$
E_A=V_\phi-(R_A+jX_s)I_A
$$

$$
I_A=\frac{V_\phi-E_A}{R_A+jX_s}
$$

Use current entering the motor and $V_\phi=V_\phi\angle 0^\circ$ as reference.

| Connection | Phase voltage | Phase current magnitude |
|---|---|---|
| Y | $V_L/\sqrt{3}$ | $I_L$ |
| Delta | $V_L$ | $I_L/\sqrt{3}$ |

$\theta=\cos^{-1}(PF)$; current angle is positive for leading PF and negative for lagging PF.

## Real and Reactive Power

With the motor current convention:

$$
S=3V_\phi I_A^*=P+jQ
$$

For negligible $R_A$, define signed $\delta=\angle E_A-\angle V_\phi$.

| Condition | Meaning |
|---|---|
| $E_A$ leads $V_\phi$ | Generator (supplies P) |
| $E_A$ lags $V_\phi$ | Motor (consumes P) |
| $\lvert E_A\rvert\cos\delta>V_\phi$ | Supplies Q |
| $\lvert E_A\rvert\cos\delta<V_\phi$ | Consumes Q |

| Motor excitation | PF | Reactive power |
|---|---|---|
| Underexcited | Lagging | Consumes Q |
| Normal (unity PF) | Unity | Q = 0 |
| Overexcited | Leading | Supplies Q |

A **synchronous condenser** is an unloaded overexcited motor used to supply adjustable reactive power; real power is needed only for losses.

## Power Flow and Torque

$$
P_{in}=\sqrt{3}V_LI_L\cos\theta
$$
$$
P_{cu}=3\lvert I_A\rvert^2R_A
$$
$$
P_{conv}=P_{in}-P_{cu}=3\operatorname{Re}(E_AI_A^*)
$$
$$
P_{out}=P_{conv}-P_{core}-P_{F\&W}-P_{stray}
$$
$$
\tau_{ind}=\frac{P_{conv}}{\omega_m},\quad \tau_{load}=\frac{P_{out}}{\omega_m},\quad \eta=\frac{P_{out}}{P_{in}}
$$

Separate field supply is excluded in the lecture examples. Rated horsepower is mechanical output; $1\,hp\approx746\,W$.

## Power Angle and Pullout Torque

Neglecting $R_A$, use the positive motor angle magnitude $d=\lvert\delta\rvert$:

$$
P_{in}=P_{conv}\approx\frac{3V_\phi\lvert E_A\rvert}{X_s}\sin d
$$
$$
P_{max}=\frac{3V_\phi\lvert E_A\rvert}{X_s},\qquad \tau_{max}=\frac{P_{max}}{\omega_m}
$$

- Maximum torque occurs at $d=90^\circ$; exceeding pullout torque causes loss of synchronism.
- Fixed excitation and speed: $\lvert E_A\rvert$ is constant; increasing shaft load increases $d$.
- Fixed load, negligible resistance and constant losses: $\lvert E_A\rvert\sin d$ stays constant when excitation changes.
- Speed regulation = 0% while synchronized.

## Power Factor Correction

For multiple balanced loads, use positive Q for lagging and negative Q for leading loads:

$$
Q_i=\pm P_i\tan(\cos^{-1}PF_i)
$$
$$
P_T=\sum P_i,\quad Q_T=\sum Q_i,\quad S_T=\sqrt{P_T^2+Q_T^2}
$$
$$
PF_T=\frac{P_T}{S_T},\qquad I_L=\frac{S_T}{\sqrt{3}V_L}
$$

Overexcitation can reduce supply current and line losses by compensating nearby inductive loads. It increases pullout torque but also rotor heating.

## Exam Problem Recognition

| Given condition | Approach |
|---|---|
| Rated hp, efficiency, PF | $P_{out}\to P_{in}\to I_L\to I_A\to E_A$ |
| Shaft load changes, fixed excitation | Keep $\lvert E_A\rvert$ constant; find new angle, then current and PF |
| Input power and counter EMF | Convert to phase voltage; use power-angle equation, then KVL |
| Multiple loads with different PF | Sum P and signed Q, then calculate total current |
| Developed mechanical power | $P_{conv}=P_{in}-3\lvert I_A\rvert^2R_A$ |

> [!warning] Exam traps
> - Motor KVL uses a minus sign; generator KVL uses a plus sign with outward current.
> - Torque angle and current/PF angle are different.
> - Convert line-to-line counter EMF to phase EMF for Y-connected machines.
> - With non-negligible resistance, use complex KVL and complex power rather than the simplified power-angle or excitation inequalities.


