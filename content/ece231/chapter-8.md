---
title: Chapter 8 — The pn Junction Diode
---

*Neamen §§8.1.1–8.1.6 · §8.2

## 8.1.1 How bias controls carrier flow

Put p on the left and n on the right. Define $V_a=V_p-V_n$ and $V_T=kT/q\approx25.9\,\mathrm{mV}$ at 300 K.

| Bias | Barrier energy | What happens |
| --- | --- | --- |
| Zero | $qV_{bi}$ | Drift balances diffusion. Net current is zero. |
| Forward | $q(V_{bi}-V_a)$ | The barrier falls. Electrons cross from n to p and holes from p to n. Both contribute conventional current to the right. |
| Reverse | $q(V_{bi}+V_R)$ | The barrier rises. Few majority carriers cross, but the field sweeps arriving minority carriers across. |

## 8.1.2–3 Ideal model and boundary conditions

Assume abrupt depletion edges, nondegenerate statistics, complete ionization, low injection and steady state. Neglect generation and recombination **inside the depletion region**. Recombination still occurs in the neutral regions.

Lowering the barrier by $qV_a$ multiplies both minority concentrations at the edges by $e^{V_a/V_T}$.

| Minority carrier | Equilibrium | Total at depletion edge |
| --- | --- | --- |
| Electrons in p | $n_{p0}=n_i^2/N_A$ | $n_p(-x_p)=n_{p0}e^{V_a/V_T}$ |
| Holes in n | $p_{n0}=n_i^2/N_D$ | $p_n(x_n)=p_{n0}e^{V_a/V_T}$ |

**Low injection check.** Compare $\delta n_p$ with $N_A$ and $\delta p_n$ with $N_D$. Excess carriers can greatly exceed their equilibrium minority density while remaining much less numerous than majority carriers.

## 8.1.4 Sketch the minority profiles (Figs. 8.5–8.6)

Let $c$ represent either minority concentration. Measure $s$ from its depletion edge outward into the neutral region. With negligible minority drift and no external generation,

$$
\frac{d^2\delta c}{ds^2}-\frac{\delta c}{L^2}=0,
\qquad L=\sqrt{D\tau}.
$$

For a long diode, $\delta c(\infty)=0$ eliminates the growing exponential. Subtract the equilibrium density at the edge to obtain

$$
\delta c(s)=c_0\left(e^{V_a/V_T}-1\right)e^{-s/L},
\qquad c(s)=c_0+\delta c(s).
$$

- **Forward bias** — Draw peaks at both edges. Moving away, the excess falls to $1/e$ of its edge value after one diffusion length.
- **Strong reverse bias** — At each edge, total concentration approaches zero and excess approaches $-c_0$. Far away, total concentration returns to $c_0$.
- **Quasi-Fermi levels** — Near the ideal junction, $E_{Fn}-E_{Fp}=qV_a$. The levels merge far from injection as excess carriers disappear.

## 8.1.5 From slopes to the diode equation

Use the original $x$ axis increasing to the right. Under forward bias the electron profile slopes up on the left and the hole profile slopes down on the right.

$$
J_n(-x_p)=qD_n\left.\frac{dn_p}{dx}\right|_{-x_p},
\qquad
J_p(x_n)=-qD_p\left.\frac{dp_n}{dx}\right|_{x_n}.
$$

Both currents are positive. Each stays constant across the ideal depletion region, so their values at opposite edges can be added.

$$
J=J_s\left(e^{V_a/V_T}-1\right),\qquad
J_s=qn_i^2\left(\frac{D_n}{L_nN_A}+\frac{D_p}{L_pN_D}\right),
\qquad I=AJ.
$$

**I–V sketch.** Before breakdown, strong reverse bias gives $J\approx-J_s$. For $V_a\gg V_T$, the $\ln J$ plot has slope $1/V_T$ and extrapolated intercept $\ln J_s$. At 300 K, about 60 mV more forward bias gives ten times the ideal current.

## 8.1.6 Why total current stays flat (Fig. 8.10)

Draw $J_n+J_p$ as a horizontal line. Away from the junction, injected minority carriers recombine, so their diffusion current decays. Majority carriers carry the balance. Their high density means even a tiny neutral-region field can sustain this drift current.

> [!question] What if the minority lifetime quadruples?
> At fixed bias, doping, temperature and diffusivity, $L$ doubles. The edge concentration stays fixed, the profile spreads farther and its edge slope halves. That carrier's diffusion current therefore halves.

The ideal diode model assumes negligible generation and recombination in the depletion region and low injection in the neutral regions. Relaxing these assumptions explains three features of the measured I–V curve.

## 8.2.1 Generation and recombination

For trap-assisted processes, the sign of $np-n_i^2$ tells you which process dominates. Let $V_T=kT/q$.

| Condition | Net process | Physical reason |
| --- | --- | --- |
| Reverse bias, $np<n_i^2$ | Generation | The field sweeps electrons and holes out, keeping both densities low. |
| Equilibrium, $np=n_i^2$ | Zero net rate | Generation and recombination balance. |
| Forward bias, $np>n_i^2$ | Recombination | Injection supplies both carriers, allowing traps to capture them in sequence. |

### Reverse bias (Fig. 8.12)

For midgap traps with nearly uniform generation across depletion width $W$, let $\tau_0=(\tau_{p0}+\tau_{n0})/2$.

$$
G=\frac{n_i}{2\tau_0},\qquad
J_{\mathrm{gen}}=qGW,\qquad
|J_R|\approx J_s+J_{\mathrm{gen}}.
$$

****Sketch the reverse branch.**** The ideal reverse current saturates. In an abrupt junction, $W\propto\sqrt{V_{bi}+V_R}$, so a larger reverse bias exposes more volume for pair generation. Reverse current magnitude rises even before breakdown. In Example 8.6, $J_{\mathrm{gen}}$ is about 7,000 times $J_s$.

### Forward bias (Figs. 8.14–8.16)

Recombination peaks where electrons and holes are both plentiful. For equal lifetimes and midgap traps, this occurs where $n=p$, at the centre in Fig. 8.14. The area under $R(x)$ multiplied by $q$ gives $J_{\mathrm{rec}}$.

Some injected carriers recombine before reaching the neutral region. Extra carriers must replace them to maintain the same edge concentration. This **adds** to the measured forward current.

$$
J=J_{\mathrm{rec}}+J_D
\approx J_{r0}e^{V_a/(2V_T)}+J_s e^{V_a/V_T}.
$$

This approximation applies above a few thermal voltages and before high injection. Recombination can dominate initially, but diffusion grows faster.

## 8.2.2 High-level injection

Once injected carriers greatly exceed the equilibrium majority density, both carrier populations rise together. Since $\delta n\approx\delta p$,

$$
np\approx\delta n\,\delta p=n_i^2e^{V_a/V_T}
\quad\Rightarrow\quad
\delta n\approx\delta p\approx n_i e^{V_a/(2V_T)}.
$$

Current follows the excess density, so the semilog slope halves again.

## Sketch Fig. 8.17 from memory

| Forward bias | Dominant physics | Ideality factor | Slope of $\ln I$ vs. $V_a$ |
| --- | --- | --- | --- |
| Low | Depletion-region recombination | 2 | $1/(2V_T)$ |
| Moderate | Minority carrier diffusion | 1 | $1/V_T$ |
| High | High-level injection | 2 | $1/(2V_T)$ |

> [!tip] Check the horizontal axis
> For $\ln I$ against $V_a/V_T$, the slopes become **½ → 1 → ½**. The first and last slopes match for different reasons. At low bias, traps help carriers recombine. At high bias, both carrier densities increase together. Use the position on the curve to tell them apart.
