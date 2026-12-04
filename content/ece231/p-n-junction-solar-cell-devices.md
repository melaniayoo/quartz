---
title: P–N Junction Solar Cell Devices
---

## What we tested

We measured how illumination and temperature change a silicon solar cell’s output. We also used a light pulse and an oscilloscope to estimate how long excess minority carriers persist after illumination ends.

| Test | What we changed | What we measured |
| --- | --- | --- |
| Illumination | Lamp voltage using a Variac | Irradiance, open-circuit voltage, short-circuit current, and thermistor resistance |
| Temperature | Cell temperature using a hot-air blower | Open-circuit voltage, thermistor resistance, and temperature with an IR thermometer |
| I–V sweep | Cell terminal voltage using a source-measure unit (SMU) | Current versus voltage in the dark and at several lamp settings |
| Carrier lifetime | Illumination from a stroboscope | Voltage decay after the light pulse |

## How a solar cell delivers power

Absorbed photons generate electron–hole pairs. The depletion-region field sweeps electrons toward the n side and holes toward the p side. Carriers generated outside the depletion region can also contribute if they diffuse to the junction before recombining. With a load attached, conventional current leaves the p terminal and returns to the n terminal through the load.

Using positive current for power delivered to the load, the ideal cell equation is

$$
I=I_L-I_0\left[\exp\left(\frac{qV}{nkT}\right)-1\right].
$$

Here $I_L$ is the photocurrent, $I_0$ is the dark saturation current, and $n$ is the diode ideality factor. The forward diode current grows with $V$ and subtracts from the photocurrent. With diode current defined positive into the p terminal, this same power-generating region appears in the fourth quadrant.

| Point | Condition | Output power |
| --- | --- | --- |
| Short circuit | $V=0$, $I=I_{SC}=I_L$ in the ideal model | $0$ |
| Open circuit | $I=0$, $V=V_{OC}$ | $0$ |
| Maximum power | $(V_m,I_m)$ near the knee of the curve | $P_m=V_m I_m$ |

At open circuit, the internal diode current balances the photocurrent. Setting $I=0$ gives

$$
V_{OC}=\frac{nkT}{q}\ln\left(1+\frac{I_L}{I_0}\right).
$$

## Effect of illumination and temperature

At fixed temperature and light spectrum, increasing irradiance raises $I_{SC}$ approximately in proportion to irradiance. $V_{OC}$ increases more slowly because it depends logarithmically on photocurrent at ordinary operating intensities. Using positive output current, brighter illumination shifts the I–V curve upward.

| Variac setting (V) | Irradiance (W/m²) | $V_{OC}$ (V) | $I_{SC}$ (mA) |
| ---: | ---: | ---: | ---: |
| 120 | 295 | 2.33 | 4.670 |
| 90 | 154 | 2.18 | 1.600 |
| 60 | 47 | 1.99 | 0.430 |
| 40 | 13 | 1.87 | 0.151 |
| 20 | 1 | 1.78 | 0.130 |
| 10 | 0 | 1.83 | 0.145 |

The Variac controls the **lamp** voltage. The lamp also heats the cell, so changing its setting can change both irradiance and temperature. At the lowest settings, ambient light or meter resolution could have contributed to the residual readings.

During the separate heating test, $V_{OC}$ fell from **2.0006 V at 27.5 °C** to **1.7670 V at 79.0 °C**, an average change of about **−4.54 mV/°C** across those endpoints. The thermistor resistance fell from **4.42 kΩ to 1.4533 kΩ**, consistent with a negative temperature coefficient (NTC). At fixed illumination, warming a silicon cell increases $I_0$ strongly and generally lowers $V_{OC}$. The change in $I_{SC}$ is usually much smaller and slightly positive.

## Fill factor, efficiency, and internal resistance

$$
FF=\frac{V_mI_m}{V_{OC}I_{SC}},\qquad
P_{\mathrm{in}}=LA,\qquad
\eta=\frac{P_m}{P_{\mathrm{in}}}\times100\%.
$$

On the I–V plot, $V_mI_m$ is the area of the largest rectangle that fits under the curve. The reference rectangle has area $V_{OC}I_{SC}$. A squarer curve gives a higher fill factor.

Our cell measured **4.7 cm × 4.4 cm**, giving $A=0.002068\,\mathrm{m^2}$. For the $295\,\mathrm{W/m^2}$ measurement, the workbook’s assumed $FF=0.70$ gives

$$
P_{\mathrm{in}}=295(0.002068)=0.61006\,\mathrm W,\qquad
P_m\approx0.70(2.33)(4.670\times10^{-3})=7.62\,\mathrm{mW}.
$$

The estimated efficiency was **1.249%**. At $1\,\mathrm{W/m^2}$, the same calculation gives **7.833%**, but the tiny denominator makes that estimate sensitive to background illumination and measurement resolution. At zero recorded irradiance the ratio is undefined.

A real cell has a **series resistance** $R_s$ that drops voltage and dissipates $I^2R_s$, and a **shunt resistance** $R_{sh}$ that models an internal leakage path. Low $R_s$ and high $R_{sh}$ help preserve fill factor. With output current plotted against voltage, the lab approximates $R_s$ by $-\Delta V/\Delta I$ near $V_{OC}$ and $R_{sh}$ by the same ratio near $I_{SC}$.

For a measured sweep, calculate $P=VI$ at each point using the output-current convention. The highest value gives $P_m$, and the voltage and current from that same row give $V_m$ and $I_m$. Read $V_{OC}$ and $I_{SC}$ from the axis intercepts, interpolating between neighboring points as needed. These values give a sweep-based fill factor, whereas the irradiance table used an assumed fill factor.

## Minority-carrier lifetime

A strobe pulse creates excess carriers. After the pulse ends, recombination drives the excess concentration toward zero. In the simple exponential model, $\Delta n(t)=\Delta n(0)e^{-t/\tau}$. If the measured voltage excursion tracks excess carrier concentration, its decay has the same time constant.

$$
V(\tau)=V_{\mathrm{base}}+\frac{V_{\mathrm{peak}}-V_{\mathrm{base}}}{e}.
$$

On the scope, measure from the start of the decay to the point where **36.8% of the initial excursion above baseline remains**. We recorded a **2.7 V peak** and a **298 µs decay time**. For a zero baseline, the target level is about **0.99 V**.

Silicon’s room-temperature bandgap is about **1.12 eV**, corresponding to a wavelength near **1107 nm**. Visible light contains photons with $hc/\lambda>E_g$, so it can generate electron–hole pairs. Both carrier types are generated, but the change is proportionally larger for minority carriers because their equilibrium concentration is small. With constant illumination, generation and recombination eventually balance. Surface defects can provide additional recombination paths and shorten the measured effective lifetime.

