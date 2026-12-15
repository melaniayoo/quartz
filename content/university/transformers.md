---
title: Transformers 
---

## 1. Ideal Transformer

Transfers AC power through mutual magnetic flux without changing frequency. Applications: voltage conversion, isolation, measurement and impedance matching.

Assumptions: infinite core permeability, no leakage flux, no winding resistance or core losses.

$$
\boxed{a=\frac{N_1}{N_2}=\frac{V_1}{V_2}=\frac{I_2}{I_1}}
$$

- $a<1$: step-up; $a>1$: step-down; $a=1$: isolation.
- Sinusoidal flux: $V=4.44fN\phi_p$ (RMS).
- Ideal complex power: $S_1=S_2$, where $S=VI^*$.
- Inductance: $L=N^2/\mathcal R$.
- Dot convention: dotted terminals have the same voltage polarity; current entering one dot corresponds to current leaving the other dot.

## 2. Practical Transformer

| Parameter | Meaning |
|---|---|
| $R_1,R_2$ | Winding resistance (copper losses) |
| $X_1,X_2$ | Leakage reactance |
| $R_c$ | Core losses (hysteresis and eddy currents) |
| $X_m$ | Magnetizing reactance |

$$
E_1=aE_2,\qquad I_e=I_c+I_m=\frac{E_1}{R_c}+\frac{E_1}{jX_m}
$$

### Impedance Referral

| Quantity | Secondary to primary | Primary to secondary |
|---|---|---|
| Voltage | $V'_2=aV_2$ | $V'_1=V_1/a$ |
| Current | $I'_2=I_2/a$ | $I'_1=aI_1$ |
| Impedance | $Z'_2=a^2Z_2$ | $Z'_1=Z_1/a^2$ |

### Exact Equivalent Circuit (Primary-Referred)

$$
E_1=V'_2+I'_2(R'_2+jX'_2)
$$
$$
I_1=I'_2+I_e,\qquad V_1=E_1+I_1(R_1+jX_1)
$$

### Approximate Equivalent Circuit

Exciting current is typically 3–5% of full-load primary current. Move the excitation branch to the input and combine series impedances:

$$
R_{eq,1}=R_1+a^2R_2,\qquad X_{eq,1}=X_1+a^2X_2
$$
$$
R_{eq,2}=\frac{R_{eq,1}}{a^2},\qquad X_{eq,2}=\frac{X_{eq,1}}{a^2}
$$

$$
V_1\approx aV_2+\frac{I_2}{a}(R_{eq,1}+jX_{eq,1})
$$

## 3. Open-Circuit (OC) Test

- Apply rated voltage to LV side; HV side open.
- Exciting current is small, so copper loss is negligible.
- Measures core loss and excitation branch parameters referred to LV side.

$$
P_{core}\approx P_{OC},\qquad R_c=\frac{V_{OC}^2}{P_{OC}}
$$
$$
\lvert Y_{OC}\rvert=\frac{I_{OC}}{V_{OC}},\qquad X_m=\frac{1}{\sqrt{\lvert Y_{OC}\rvert^2-1/R_c^2}}
$$

## 4. Short-Circuit (SC) Test

- Short LV side; apply reduced voltage to HV side until rated current flows.
- Low flux makes core loss negligible.
- Measures series parameters referred to HV side.

$$
\lvert Z_{eq}\rvert=\frac{V_{SC}}{I_{SC}},\qquad R_{eq}=\frac{P_{SC}}{I_{SC}^2}
$$
$$
X_{eq}=\sqrt{\lvert Z_{eq}\rvert^2-R_{eq}^2}
$$

At rated test current, $P_{cu,FL}\approx P_{SC}$. Individual winding parameters cannot be separated without extra assumptions (e.g. equal referred resistances/reactances).

> [!important] Keep all circuit parameters on the same side
> OC gives LV parameters and SC gives HV parameters in the lecture setup. Refer impedances by the square of the turns ratio before combining them.

## 5. Voltage Regulation

At fixed primary voltage and frequency:

$$
VR=\frac{\lvert V_{2,NL}\rvert-\lvert V_{2,FL}\rvert}{\lvert V_{2,FL}\rvert}\times100\%
$$

Neglecting the excitation branch:

$$
VR\approx\frac{\lvert V_1\rvert/a-\lvert V_2\rvert}{\lvert V_2\rvert}\times100\%
$$

Use $V_2$ as reference and $\theta=\cos^{-1}(PF)$:
- Lagging: $I_2=I\angle(-\theta)$.
- Leading: $I_2=I\angle(+\theta)$.
- Ideal transformer: $VR=0$.

## 6. Efficiency

$$
\eta=\frac{P_{out}}{P_{out}+P_{core}+P_{cu}}\times100\%
$$

For load fraction $x$ (e.g. 50% means $x=0.5$), at rated voltage and specified PF:

$$
P_{out}=xS_{rated}PF,\qquad P_{cu}=x^2P_{SC,FL}
$$
$$
\boxed{\eta_x\approx\frac{xS_{rated}PF}{xS_{rated}PF+P_{OC}+x^2P_{SC,FL}}\times100\%}
$$

Core loss is approximately constant at fixed voltage and frequency; copper loss varies with current squared.

## 7. Exam Problem Recognition

| Given / asked | First step |
|---|---|
| Rated kVA and voltage | Single-phase $I_{rated}=S_{rated}/V_{rated}$ |
| Turns ratio and load impedance | Refer impedance using $a^2$ |
| OC test data | Find $R_c,X_m$ |
| SC test data | Find $R_{eq},X_{eq}$ |
| Rated secondary voltage and PF | Find $I_2$, refer to primary, apply KVL |
| Partial-load efficiency | Scale copper loss by $x^2$ |
