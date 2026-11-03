---
title: Fermi Level, Mass-Action Law, and Degeneracy
---

## Carrier Concentrations Relative to the Intrinsic Level

For a nondegenerate semiconductor at thermal equilibrium:

$$
\boxed{n_0=n_i\exp\left(\frac{E_F-E_{Fi}}{k_BT}\right)}
$$

$$
\boxed{p_0=n_i\exp\left(-\frac{E_F-E_{Fi}}{k_BT}\right)}
$$

| Fermi level | Material | Carrier concentrations |
| --- | --- | --- |
| $E_F>E_{Fi}$ | n-Type | $n_0>n_i$, $p_0<n_i$ |
| $E_F<E_{Fi}$ | p-Type | $p_0>n_i$, $n_0<n_i$ |
| $E_F=E_{Fi}$ | Intrinsic | $n_0=p_0=n_i$ |

Rearranging gives useful formulas for finding $E_F$:

$$
E_F-E_{Fi}=k_BT\ln\left(\frac{n_0}{n_i}\right)
$$

$$
E_{Fi}-E_F=k_BT\ln\left(\frac{p_0}{n_i}\right)
$$

> **Remember:** Electrons use a positive exponent for $E_F-E_{Fi}$; holes use a negative exponent.

## Mass-Action Law

Multiplying the electron and hole equations cancels the Fermi-level dependence:

$$
\boxed{n_0p_0=n_i^2}
$$

Equivalently:

$$
n_i^2=N_CN_V\exp\left(-\frac{E_g}{k_BT}\right)
$$

For a given material and temperature, increasing one equilibrium carrier concentration decreases the other:

$$
p_0=\frac{n_i^2}{n_0},
\qquad
n_0=\frac{n_i^2}{p_0}
$$

This relationship applies to **intrinsic and doped nondegenerate semiconductors at thermal equilibrium**.

## Nondegenerate vs. Degenerate Semiconductors

### Nondegenerate

The Fermi level lies sufficiently far inside the bandgap:

$$
E_C-E_F\gtrsim3k_BT,
\qquad
E_F-E_V\gtrsim3k_BT
$$

The **Maxwell–Boltzmann approximation** and the exponential concentration formulas are valid.

### Degenerate

Heavy doping moves $E_F$ close to or into a band:

- **Degenerate n-type:** $E_F$ approaches or enters the CB.
- **Degenerate p-type:** $E_F$ approaches or enters the VB.

When $E_F$ is within about $3k_BT$ of the relevant band edge, the Maxwell–Boltzmann approximation becomes less accurate. Use **Fermi–Dirac statistics** instead.

> Do not automatically apply the simple exponential formulas or $n_0p_0=n_i^2$ to degenerate material.

# Temperature Dependence of Carrier Concentration

For donor-doped **n-type silicon**, electron concentration passes through three main temperature regions.

## 1. Freeze-Out and Partial Ionization

At very low temperatures, electrons remain bound to donors because there is insufficient thermal energy to excite them into the CB.

- At 0 K, ideally $n_0\approx0$.
- As temperature rises, more donors ionize and release electrons.
- During partial ionization, $N_D^+<N_D$.

## 2. Extrinsic Region

At moderate temperatures, donors are almost completely ionized, while intrinsic generation remains small.

For uncompensated material with $N_D\gg n_i$:

$$
\boxed{n_0\approx N_D}
$$

Electron concentration is approximately constant, producing a **plateau** on the $n_0$ versus temperature graph.

## 3. Intrinsic Region

At high temperatures, thermal excitation across the bandgap generates many electron–hole pairs.

When $n_i\gg N_D$:

$$
\boxed{n_0\approx p_0\approx n_i}
$$

Carrier concentrations rise rapidly with temperature, and the material behaves approximately intrinsically.

![Temperature trend](./images/temperature-dependence.png)

| Region | Main source of conduction electrons | Temperature trend |
| --- | --- | --- |
| Freeze-out / partial ionization | Increasing donor ionization | $n_0$ rises |
| Extrinsic | Nearly fully ionized donors | $n_0\approx N_D$ |
| Intrinsic | Thermal electron–hole generation | $n_0$ rises rapidly |

> **Remember:** Increasing temperature changes donor **ionization** and intrinsic generation; the total donor concentration $N_D$ stays fixed. The transition temperatures depend on the material and doping.