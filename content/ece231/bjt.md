---
title: BJT
---

This was ECE231's fifth lab on Bipolar Junction Transistors. 

## Downward and upward operation

| Mode | Emitter–base junction | Collector–base junction |
| --- | --- | --- |
| Downward (forward-active) | Forward-biased | Reverse-biased |
| Upward (reverse-active) | Reverse-biased | Forward-biased |

The junction names refer to the physical device. To measure upward operation, swap the collector and emitter connections and keep the base branch in place. Compute $\beta=|I_{\mathrm{out}}|/|I_B|$, using the current in the output branch. The original collector is a less efficient injector, and the smaller collection area can leave more injected carriers uncollected.

## Gummel plot

Plot $I_C$ on a logarithmic axis against measured terminal $V_{BE}$ on a linear axis. In the straight region, $I_C\approx I_{CS}e^{V_{BE}/V_T}$. Extrapolate that line to $V_{BE}=0$ to estimate $I_{CS}$. Two points on the line give $V_T=\Delta V_{BE}/\ln(I_{C,2}/I_{C,1})$.

## Base resistance and measured gain

Sheet resistance is $R_\square=R/(L/W)$. The lab geometries give **$0.625\,\mathrm{k\Omega/\square}$** for the extrinsic base and **$12\,\mathrm{k\Omega/\square}$** under the emitter, where the conducting p-type layer is thinner. At high current, internal resistance reduces the voltage available for injection: $V_{BE,\mathrm{eff}}=V_{BE}-I_Br_{bb}-I_Er_e$. This can make the Gummel plot bend below the ideal line.

