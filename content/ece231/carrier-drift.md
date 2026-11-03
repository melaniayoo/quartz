---
title: Carrier Drift
---

## Carrier Drift

**Drift** is the average motion of carriers caused by an electric field.

- Without a field, random thermal motion produces **no net current**.
- With a field, carriers gain a net drift motion while continuing to move randomly.

$$
\mathbf v_{dn}=-\mu_n\mathbf E,
\qquad
\mathbf v_{dp}=\mu_p\mathbf E
$$

Electrons drift **opposite** to the field; holes drift **with** it.

## Mobility and Scattering

Carriers accelerate between scattering events. In a simple transport model:

$$
\mu_n=\frac{q\tau_n}{m_n^*},
\qquad
\mu_p=\frac{q\tau_p}{m_p^*}
$$

- $\tau$: average momentum relaxation time.
- $m^*$: transport effective mass.
- Mobility units: $\text{cm}^2/(\text{V}\cdot\text{s})$.
- Longer relaxation time or smaller effective mass → higher mobility.

### Main Scattering Mechanisms

| Mechanism | Dominant region | Approximate mobility dependence |
| --- | --- | --- |
| Ionized impurities | Lower temperature | $\mu\propto T^{3/2}/N_I$ |
| Lattice vibrations (phonons) | Higher temperature | $\mu\propto T^{-3/2}$ |

For singly ionized donors and acceptors:

$$
N_I=N_D^++N_A^-
$$

Mobility can initially rise with temperature, reach a maximum, then decrease as phonon scattering becomes dominant.

Typical values for lightly doped Si at 300 K:

$$
\mu_n\approx1350,
\qquad
\mu_p\approx480
\quad\text{cm}^2/(\text{V}\cdot\text{s})
$$

## Drift Current Density

Current density is current per cross-sectional area:

$$
J=\frac{I}{A}
$$

Electron and hole contributions are:

$$
\mathbf J_n=-qn\mathbf v_{dn}
=qn\mu_n\mathbf E
$$

$$
\mathbf J_p=qp\mathbf v_{dp}
=qp\mu_p\mathbf E
$$

Therefore:

$$
\boxed{\mathbf J_{\mathrm{drift}}
=q(n\mu_n+p\mu_p)\mathbf E
=\sigma\mathbf E}
$$

## Conductivity and Resistivity

$$
\boxed{\sigma=q(n\mu_n+p\mu_p)},
\qquad
\boxed{\rho=\frac{1}{\sigma}}
$$

Using concentrations in $\text{cm}^{-3}$ and mobilities in $\text{cm}^2/(\text{V}\cdot\text{s})$ gives:

- $\sigma$ in $\text{S/cm}$.
- $\rho$ in $\Omega\cdot\text{cm}$.

> **Remember:** Electrons and holes drift in opposite directions, but both contribute conventional current in the direction of the electric field.