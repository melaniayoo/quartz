---
title: DC Machines
---

## Operating Principle

- Generator: mechanical power → DC electrical power.
- Motor: DC electrical power → mechanical power.
- Internal armature voltages and currents are AC; commutation provides DC at the terminals.
- **Field winding (stator):** produces main magnetic flux.
- **Armature winding (rotor):** where EMF is induced.
- DC motors offer good speed control, but brushes and commutators require maintenance.

## Induced EMF

$$
e=(\vec v\times\vec B)\cdot\vec l
$$

For mutually perpendicular velocity, field and conductor directions:

$$
e=vBl,\qquad v=r\omega_m,\qquad \omega_m=\frac{2\pi n}{60}
$$

A single loop has two active conductors, producing $e=\pm 2vBl$ under the pole faces. When velocity is parallel to the field, $e=0$.

- More turns / series-connected loops → higher voltage; distributed loops reduce ripple.
- Parallel-connected loops → higher current capacity.

## Armature Windings

$$
Z=2CN_c,\qquad \theta_e=\frac{P}{2}\theta_m
$$

- $Z$: total conductors; $C$: coils; $N_c$: turns per coil.
- $P$: number of poles; $a$: number of parallel paths.
- A full-pitch coil spans 180 electrical degrees.

| Simplex winding | Parallel paths | Application |
|---|---|---|
| Lap | $a=P$ | High current |
| Wave | $a=2$ | High voltage |

$$
N_{\text{series conductors}}=\frac{Z}{a},\qquad I_{\text{rated}}=aI_{\text{conductor,rated}}
$$

## Generated DC Voltage

For the idealized geometry used:

$$
A_p=\frac{A}{P}=\frac{2\pi rl}{P},\qquad \phi=BA_p
$$

$A$ is total pole-face area; $A_p$ is area per pole; $\phi$ is flux per pole.

$$
\boxed{E_A=\frac{Z}{a}vBl=K\phi\omega_m=K'\phi n}
$$

$$
K=\frac{ZP}{2\pi a},\qquad K'=\frac{ZP}{60a}
$$

- $n$ in rpm; $\omega_m$ in rad/s.
- For the same machine, increasing speed or flux increases generated EMF.
- Increasing parallel paths reduces voltage and increases current capacity, all else equal.

## Exam Problem Recognition

| Given | First step |
|---|---|
| Coils and turns | $Z=2CN_c$ |
| Lap / wave winding | Determine $a$ |
| Total pole-face area | $A_p=A/P$ |
| Flux density and pole area | $\phi=BA_p$ |
| Speed in rpm | Use $E_A=K'\phi n$ |
| Speed in rad/s | Use $E_A=K\phi\omega_m$ |
| Conductor current rating | $I_{\text{rated}}=aI_{\text{conductor,rated}}$ |

**Calculation order:** winding type → parallel paths → conductors → flux per pole → machine constant → induced voltage.

## Force and Torque

A current-carrying conductor in a magnetic field experiences a force:

$$
\vec F=I\vec l\times\vec B,\qquad F=IlB\quad(l\perp B)
$$

- Single loop under pole faces: $\tau=2IlBr$.
- Commutation reverses the loop current every half revolution, maintaining the torque direction.
- At the idealized neutral position, torque is zero.

For a DC machine:

$$
\boxed{\tau_{ind}=K\phi I_A},\qquad K=\frac{ZP}{2\pi a}
$$

$Z$: conductors; $P$: poles; $a$: parallel paths; $\phi$: flux per pole. Current per conductor is $I_A/a$.

If a torque reduction factor $k$ is specified, the lecture uses $\tau_{ind}=kK\phi I_A$.

## Counter Torque and Back EMF 

- Generator: induced torque opposes the prime mover. Greater electrical load increases counter torque.
- Motor: rotation induces back EMF opposing the applied voltage.

$$
E_A=K\phi\omega_m=K'\phi n,\qquad K'=\frac{ZP}{60a}
$$

Motor (simple armature circuit):

$$
I_A=\frac{V_T-E_A}{R_A},\qquad
\omega_m=\frac{V_T-I_AR_A}{K\phi}
$$

- Starting: $\omega_m=0\Rightarrow E_A=0\Rightarrow I_{start}=V_T/R_A$.
- Ideal no-load: $I_A\approx0\Rightarrow E_A\approx V_T$.
- Load increases at fixed supply voltage and flux: speed decreases, back EMF decreases, current and torque increase until equilibrium.

## Armature Reaction

Armature current creates a magnetic field that distorts the main pole field.

Two main effects:

- **Neutral-plane shift:** brushes may short commutator segments with nonzero voltage, causing sparking. The shift depends on armature current.
- **Flux weakening:** near saturation, the flux increase on one side of a pole is smaller than the flux decrease on the other side. Net flux decreases.

Consequences: generator voltage decreases at fixed speed; motor speed tends to increase due to reduced flux.

## Commutation Improvements 

| Method | Purpose | Limitation |
|---|---|---|
| Brush shifting | Align brushes with new neutral plane | Depends on load |
| Compensating windings | Oppose armature field under pole faces; reduce neutral shift and flux weakening | Expensive |
| Interpoles | Improve commutation and reduce sparking | Do not solve overall flux weakening |

**Inductive kick:** rapid reversal of armature conductor current produces $v_L=L\,di/dt$. Interpoles carry armature current and induce an opposing voltage in coils undergoing commutation.

## Exam Problem Recognition

| Given condition | First step |
|---|---|
| Current, conductor length, magnetic field | $F=IlB$ |
| Poles, winding type, flux, armature current | Calculate $K$, then $\tau_{ind}=K\phi I_A$ |
| Starting current or torque | Set $E_A=0$ |
| Ideal no-load speed | Set $I_A\approx0$ |
| New mechanical load | Use torque balance, then KVL and back EMF |
| Sparking or neutral-plane shift | Identify armature reaction or inductive kick |

## Equivalent Circuits

At DC steady state, armature and field inductances act as short circuits.

$$
E_A=K\phi\omega_m=K'\phi n,\qquad \tau_{ind}=K\phi I_A
$$

$$
\omega_m=\frac{2\pi n}{60},\quad I_F=\frac{V_F}{R_F},\quad \phi=\frac{N_F I_F}{\mathcal R}
$$

Include $R_{adj}$ in the field resistance if present. The flux equation assumes constant reluctance.

| Machine | KVL (neglecting brush drop) | Energy conversion |
|---|---|---|
| Generator | $V_T=E_A-I_AR_A$ | Mechanical to electrical |
| Motor | $V_T=E_A+I_AR_A$ | Electrical to mechanical |

For a shunt motor, $I_L=I_A+I_F$. For a separately excited armature, $I_L=I_A$.

## Losses

| Loss | Formula |
|---|---|
| Armature copper | $P_A=I_A^2R_A$ |
| Field copper | $P_F=I_F^2R_F$ |
| Brush | $P_{brush}=V_{BD}I_A$ (typically $V_{BD}=2\text{ V}$) |
| Core | $P_{core}=P_{hysteresis}+P_{eddy}$ |
| Mechanical | $P_{mech}=P_{friction}+P_{windage}$ |
| Stray | Approximately 1% of full-load power (use stated basis) |

## Power Flow and Efficiency

Both machines:

$$
P_{conv}=E_AI_A=\tau_{ind}\omega_m
$$

**Generator:**

- Mechanical input: $P_{in}=\tau_{app}\omega_m$
- Subtract core, mechanical and stray losses to obtain $P_{conv}$.
- Subtract armature copper and brush losses to obtain terminal output $P_{out}=V_TI_L$ (separately excited circuit).

**Motor:**

- Electrical input: $P_{in}=V_TI_L$.
- Subtract copper and brush losses to obtain $P_{conv}$ (include field copper for shunt input).
- Subtract core, mechanical and stray losses to obtain $P_{out}=\tau_{load}\omega_m$.

$$
\eta=\frac{P_{out}}{P_{in}}\times100\%,\qquad 1\text{ hp}=746\text{ W}
$$


## Blocked-Rotor and No-Load Tests

- Blocked rotor: $\omega_m=0\Rightarrow E_A=0$; $R_A=V_A/I_A$ if voltage excludes brush drop.
- No load: shaft output is zero; rotational losses can be estimated from armature input minus armature copper and brush losses (assuming negligible stray loss).
- Lecture approximation: $P_{rot}=P_{core}+P_{mech}\approx V_T I_{A,NL}$ when no-load copper and brush losses are negligible.
- Use no-load rotational losses at full load if speeds are similar.

## Torque-Speed Characteristics

For constant terminal voltage and flux, neglecting brush drop:

$$
\omega_m=\frac{V_T-I_AR_A}{K\phi}
=\frac{V_T}{K\phi}-\frac{R_A}{(K\phi)^2}\tau_{ind}
$$

- No load: small $I_A$, high $E_A$ and high speed.
- Load increases: $\tau_{load}\uparrow\Rightarrow \omega_m\downarrow\Rightarrow E_A\downarrow\Rightarrow I_A\uparrow\Rightarrow\tau_{ind}\uparrow$.
- Reverse rotation by reversing either armature current or field polarity, not both.

$$
SR=\frac{n_{NL}-n_{FL}}{n_{FL}}\times100\%
$$

$$
J\frac{d\omega_m}{dt}=\tau_{ind}-\tau_{load}
$$

The last equation neglects rotational losses; at steady state the net torque is zero.

## Magnetization Curve

At fixed speed, the course assumes a linear relationship between $I_F$ and $E_A$, although the actual curve saturates.

$$
\frac{E_{A2}}{E_{A1}}=\frac{\phi_2\omega_2}{\phi_1\omega_1}
$$

For linear magnetization, $\phi\propto I_F$. If a nonlinear magnetization curve is provided, use its values at the reference speed instead.

## Exam Problem Recognition

| Given condition | First step |
|---|---|
| Blocked rotor | Set $E_A=0$, calculate $R_A$ |
| No-load measurements | Estimate rotational losses |
| Rated hp or shaft torque | Find mechanical output power |
| Efficiency and output power | Find $P_{in}=P_{out}/\eta$ (decimal efficiency) |
| Load changes | Combine KVL with $\tau_{ind}=K\phi I_A$ |
| No-load and full-load speed | Calculate speed regulation |
| Field current changes | Use $E_A=K\phi\omega_m$ and magnetization relationship |

## 1. DC Motor Types

Separately excited, shunt, permanent-magnet, series and compound. 

| Quantity | Separately excited | Shunt |
|---|---|---|
| Field supply | Independent $V_F$ | Same supply $V_T$ |
| Field current | $I_F=V_F/(R_F+R_{adj})$ | $I_F=V_T/(R_F+R_{adj})$ |
| Line current | $I_L=I_A$ (armature supply) | $I_L=I_A+I_F$ |

Both have the same torque-speed characteristic for matching constant flux, armature voltage and resistance. 

## 2. Shunt Motor Equations

At steady state, neglecting brush voltage drop:

$$
V_T=E_A+I_AR_A,\qquad E_A=K\phi\omega_m=K'\phi n
$$

$$
\tau_{ind}=K\phi I_A,\qquad P_{conv}=E_AI_A=\tau_{ind}\omega_m
$$

$$
\omega_m=\frac{2\pi n}{60}
$$

For linear magnetization, $\phi\propto I_F$.

## 3. Torque-Speed Characteristic 

Substitute $I_A=\tau_{ind}/(K\phi)$ into the voltage equation:

$$
\boxed{\omega_m=\frac{V_T}{K\phi}-\frac{R_A}{(K\phi)^2}\tau_{ind}}
$$

- Constant flux: straight line with negative slope.
- Shunt motors have fairly constant speed under load.
- Armature reaction weakens flux, which can offset the speed drop or even cause a speed rise.
- Compensating windings reduce armature reaction.

**Load increase at constant supply and flux:**

$$
\tau_L\uparrow\Rightarrow\omega_m\downarrow\Rightarrow E_A\downarrow\Rightarrow I_A\uparrow\Rightarrow\tau_{ind}\uparrow
$$

The motor settles at a lower speed when torque balances the load and losses.

## 4. Speed Calculations

For the same machine:

$$
\boxed{\frac{n_2}{n_1}=\frac{E_{A2}}{E_{A1}}\frac{\phi_1}{\phi_2}}
$$

At constant flux, $n_2=n_1E_{A2}/E_{A1}$. If no-load armature current is negligible, $E_{A,NL}\approx V_T$.

**If rated horsepower and speed are given instead of a reference no-load speed** (slides 14–16), and rotational losses are zero:

$$
P_{out}=746\,P_{hp}=P_{conv}=(V_T-I_AR_A)I_A
$$

Solve the quadratic for the physically relevant armature current (normally the lower-current root), calculate reference $E_A$, then use the speed ratio. Calculate induced torque using $\tau_{ind}=E_AI_A/\omega_m$ at nonzero speed.

## 5. Open Field Circuit 

$$
n=\frac{V_T-I_AR_A}{K'\phi}
$$

- Field loss: $I_F\downarrow$, flux decreases, and dangerous overspeed may occur.
- The formula is not valid as a finite-speed prediction at exactly zero flux.
- Field-loss relay protects against loss of excitation.
- Severe armature reaction can also cause runaway; compensating windings mitigate this mechanism.

## 6. Motor Starting 

At standstill, $\omega_m=0$ and $E_A=0$. Neglecting inductive transients:

$$
I_{A,start}=\frac{V_T}{R_A}
$$

Small armature resistance leads to very large starting current. Add a series starting resistor:

$$
I_A=\frac{V_T-E_A}{R_A+R_{start}}
$$

For a specified maximum starting armature current (derived):

$$
\boxed{R_{start}=\frac{V_T}{I_{A,max}}-R_A}
$$

As speed increases, back EMF increases and current decreases; progressively remove starting resistance. 

Automatic starter: fuses (short circuit), M (main relay), TD (time-delay relays), OL (overload protection), FL (field-loss protection).

## 7. Exam Problem Recognition

| Given / asked | First step |
|---|---|
| Line current in shunt motor | $I_A=I_L-I_F$ |
| New speed, constant field | Calculate old and new $E_A$, use speed ratio |
| Rated hp and rpm, no rotational losses | Solve $P_{conv}=E_AI_A$ |
| Torque-speed plot | Calculate $\tau_{ind}$ and $n$ at each load |
| Starting current or resistance | Set $E_A=0$ |
| Open field circuit | Explain flux loss and overspeed |

## 1. Speed Control

Ignoring brush drop, the steady-state motor equations are

$$
E_A=V_A-I_AR_A=K\phi\omega_m,\qquad \tau_{ind}=K\phi I_A
$$

$$
\boxed{\omega_m=\frac{V_A}{K\phi}-\frac{R_A}{(K\phi)^2}\tau_{ind}}
$$

For direct supply, $V_A=V_T$. Include any added armature resistance in $R_A$ when using this equation.

| Method | Effect on speed at normal load | Torque-speed curve |
|---|---|---|
| Increase armature resistance | Decreases | Steeper; ideal no-load speed unchanged |
| Increase field resistance | Increases | Steeper; no-load speed increases |
| Increase armature voltage at fixed flux | Increases | Shifts upward; slope unchanged |

- Armature resistance control: simple but inefficient due to extra copper loss; poorer speed regulation.
- Field control: allows higher speeds, but poorer speed regulation; excessive weakening reduces torque capability.
- Armature voltage control: no added series-resistor loss; retains nearly constant-speed characteristic.

## 2. Field Resistance Control

For a shunt field with linear magnetization:

$$
I_F=\frac{V_T}{R_F+R_{adj}},\qquad \phi\propto I_F
$$

At normal load, increasing field resistance weakens flux, lowers back EMF at the original speed, raises armature current and produces accelerating torque. The motor settles at a higher speed.

For constant load torque and negligible rotational losses:

$$
\boxed{I_{A2}=I_{A1}\frac{\phi_1}{\phi_2}}
$$

$$
\boxed{n_2=n_1\frac{E_{A2}}{E_{A1}}\frac{\phi_1}{\phi_2}}
$$

Use $I_L=P_{in}/V_T$, $I_A=I_L-I_F$, then calculate the old and new back EMFs. Extra field resistor loss: $P_{adj}=I_{F2}^2R_{adj}$.


## 3. Sudden Flux Change vs. Steady State

| Condition | What remains constant? | Approach |
|---|---|---|
| Immediately after flux change (lecture approximation) | Rotor speed | Scale $E_A$ by flux ratio, find $I_A$ using KVL, then torque |
| New steady state, constant load torque, negligible rotational losses | Induced torque | Use $\phi_1I_{A1}=\phi_2I_{A2}$, then find speed |

## 4. Armature Voltage Control and DC-to-DC Converter

Change armature voltage independently of field voltage. At constant flux and load torque, steady-state $I_A$ is constant.

$$
n_2=n_1\frac{V_{A2}-I_AR_A}{V_{A1}-I_AR_A}
$$

A chopper uses a semiconductor switch and freewheeling diode. Armature inductance smooths current, and rotor inertia smooths speed. For the ideal chopper model:

$$
\boxed{d=\frac{t_{ON}}{T_s},\qquad V_{A,avg}=dV_T}
$$

For a lossless converter with the shunt field directly across the supply:

$$
P_F=V_TI_F,\qquad P_{in}-P_F=V_{A,avg}I_A
$$

$$
P_{conv}=E_AI_A,\qquad P_{out}\approx P_{conv}\quad\text{(negligible rotational losses)}
$$

$1\,hp=746\,W$.


## Exam Recognition

- Changed field resistance / constant torque: find flux ratio, new armature current, back EMF, speed.
- Sudden flux change: distinguish fixed-speed approximation from final constant-torque condition.
- Changed duty cycle: find average armature voltage, then back EMF, speed and output power.
- Changed armature resistance: use the torque-speed equation with total series resistance.
