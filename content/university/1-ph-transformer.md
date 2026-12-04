---
title: 1-ph Transformer
---

## What we tested

The **60 VA, 60 Hz** transformer has two 120 V, 0.5 A windings (terminals 1–2 and 5–6) and one 208 V, 0.3 A winding (3–4). Voltage at a given frequency sets the core flux, and current sets winding heating through $I^2R$. The rating is in VA because real output power also depends on load power factor, $P=VI\,\mathrm{PF}$.

![ECE260 Lab 3](./images/transformer.png)

| Test | What we set | What we learned |
| --- | --- | --- |
| Saturation | Sweep the primary voltage at 60 Hz | Magnetizing current rises sharply near saturation |
| Polarity | Apply about 104 V to 3–4 | Two roughly 60 V windings add or oppose |
| Open circuit (OC) | Apply about 120 V to 1–2 with the secondary open | Core loss and the shunt branch |
| Short circuit (SC) | Short 1–2 and raise the voltage on 3–4 until about 0.30 A flows | Full-load copper loss and the series branch |
| Load test | Vary the resistive load and keep the primary near 120 V | Output voltage and efficiency versus load |
| Voltage regulation | Compare full load and no load at nearly the same primary voltage | Percentage change in secondary voltage |

## Saturation and polarity

**Saturation.** At fixed frequency, increasing winding voltage increases peak flux. As the core saturates, it takes a much larger increase in magnetizing current to produce a given increase in flux. At Station 8, primary current rose from **0.108 A at 91.92 V** to **0.255 A at 113.7 V**. With voltage on the vertical axis and current on the horizontal axis, the curve flattens near saturation.

**Polarity.** At 103.7 V on the HV winding, the two LV readings were 60.22 V and 59.93 V. In series opposition, the combined meter read 0.487 V, close to zero. Swapping terminals 5 and 6 gives series aiding, so the expected reading is about 120 V. The combined meter is set to $E_2+E_3$ and uses the specified polarity for $E_3$.

## Equivalent circuit and losses

| Station 8 measurement | Voltage | Current | Input real power |
| --- | ---: | ---: | ---: |
| OC, measured on the LV side | 118.9 V | 0.023 A | 1.879 W |
| SC, measured on the HV side | 17.86 V | 0.299 A | 4.861 W |

### Open circuit gives the shunt branch

The secondary carries zero load current. The primary still draws current to magnetize the core and supply hysteresis and eddy-current losses. The winding loss is small, so $P_{\rm core}\approx P_{\rm OC}=1.879\,\text{W}$. Subtracting the energized winding's $I^2R$ using $R_{12}=9.25\,\Omega$ gives about **1.874 W**.

$$
I_c=\frac{P_{\rm OC}}{V_{\rm OC}},\qquad
I_m=\sqrt{I_{\rm OC}^2-I_c^2},\qquad
R_c=\frac{V_{\rm OC}}{I_c},\qquad X_m=\frac{V_{\rm OC}}{I_m}
$$

### Short circuit gives the series branch

The shorted transformer draws nearly rated current at a small applied voltage. The low core flux makes core loss small, so $P_{\rm cu,FL}\approx P_{\rm SC}=4.861\,\text{W}$.

$$
|Z_{\rm eq}|=\frac{V_{\rm SC}}{I_{\rm SC}}\approx59.73\,\Omega,\qquad
R_{\rm eq}=\frac{P_{\rm SC}}{I_{\rm SC}^2}\approx54.37\,\Omega
$$

$$
X_{\rm eq}=\sqrt{|Z_{\rm eq}|^2-R_{\rm eq}^2}\approx24.73\,\Omega
$$

Refer both branches to the same side before drawing one equivalent circuit. To refer an LV impedance to the HV side, multiply by $(208/120)^2$.

### Total loss at a given load

$$
P_{\rm loss}\approx P_{\rm OC}
+P_{\rm SC}\left(\frac{I_{\rm load}}{I_{\rm SC}}\right)^2
$$

Use currents referred to the same winding side. This assumes approximately constant core loss at rated voltage and frequency. At the SC test current, the total estimate is **6.74 W**, made up of about **1.88 W core loss** and **4.86 W copper loss**. The two tests supply estimates of different loss components under normal operation. The meter's $VI$ product is apparent power in VA. Use the wattmeter readings for real losses.

## Load test and regulation

**Load test.** The resistor branches are parallel within each bank. The three banks are in series in this setup. For the nominal full-load setting, use $300+(600\parallel300)+(600\parallel300)=700\,\Omega$. With the primary held near 120 V, the secondary fell from **208.3 V** at no load to **187.4 V** at the heaviest recorded load. The internal series impedance causes a larger drop as current rises.

**Efficiency.** Calculate $\eta=100P_{\rm out}/P_{\rm in}$. The highest recorded efficiency in the load sweep was **91.4%** at $I_2=0.165\,\text{A}$. Efficiency starts at zero with no load, rises as output power grows, and eventually falls as copper loss grows with current squared. In the usual model, efficiency peaks when copper loss equals core loss.

**Voltage regulation.** Set the loaded secondary near its rated voltage, record the primary voltage, then remove the load and restore the same primary voltage before measuring the secondary again.

| Regulation reading | Primary | Secondary |
| --- | ---: | ---: |
| Full load | 129.0 V | 206.7 V |
| After removing the load | 128.8 V | 223.8 V |

$$
\%\mathrm{VR}=\frac{V_{\rm NL}-V_{\rm FL}}{V_{\rm FL}}\times100\%
=\frac{223.8-206.7}{206.7}\times100\%
=8.27\%
$$

The 208.3 V no-load reading belongs to the separate load sweep at about 120 V primary. For the regulation run's full-load efficiency, use $100(62.09/68.75)=90.31\%$.
![ECE260 Lab 3](./images/ece260-lab3.png)
![ECE260 Lab 3](./images/ece260-lab3-circuit.jpeg)

## Before the quiz

- **OC sets rated voltage** and isolates core loss. **SC sets rated current** and isolates copper loss. The SC safety talk gives a **15% dial limit**.
- **Load sweep** holds primary voltage near 120 V across several settings. **Regulation** compares two secondary readings taken at nearly the same primary voltage.
- **Saturation** causes a rapid rise in magnetizing current. **Polarity** determines whether series winding voltages add or cancel.
- **Lab setup reminders.** Use AC, start with the control knob at zero, and remember both yellow switches are on for saturation and off for the load test.
