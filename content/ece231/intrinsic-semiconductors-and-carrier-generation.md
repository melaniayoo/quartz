---
title: Intrinsic Semiconductors and Carrier Generation
---

## Electron–Hole Pair Generation

Energy can excite an electron from the valence band into the conduction band, leaving a hole behind.

- **Thermal generation:** energy comes from lattice vibrations.
- **Optical generation:** energy comes from absorbed photons with sufficient energy to cross the bandgap.

Each excitation creates **one electron–hole pair**.

At 300 K, $k_BT\approx0.026$ eV, much smaller than silicon’s bandgap. Thermal generation still occurs because **thermal energies follow a distribution; $k_BT$ is not a maximum energy**.

## Intrinsic Semiconductor

An intrinsic semiconductor is a pure semiconductor without intentional doping. At thermal equilibrium:

$$
\boxed{n_0=p_0=n_i}
$$

Here, $n_i$ is the **intrinsic carrier concentration**.

For silicon at 300 K, using the course value:

$$
n_i\approx1\times10^{10}\ \text{cm}^{-3}
$$

## Intrinsic Carrier Concentration

Multiplying the equilibrium electron and hole concentration equations eliminates the Fermi level:

$$
n_0p_0=N_CN_V\exp\left(-\frac{E_g}{k_BT}\right)=n_i^2
$$

Therefore:

$$
\boxed{
n_i=\sqrt{N_CN_V}
\exp\left(-\frac{E_g}{2k_BT}\right)
}
$$

- At a given temperature, $n_i$ is a material property.
- Higher temperature → **larger $n_i$**.
- Larger bandgap → **smaller $n_i$**, with other factors fixed.

Since $N_C,N_V\propto T^{3/2}$ for constant effective masses:

$$
n_i\propto T^{3/2}\exp\left(-\frac{E_g}{2k_BT}\right)
$$

> The equilibrium relationship $n_0p_0=n_i^2$ also applies to doped, nondegenerate semiconductors. Only intrinsic material has $n_0=p_0=n_i$.

## Intrinsic Fermi Level

For intrinsic material, $E_F=E_{Fi}$. Setting $n_0=p_0$ gives:

$$
\boxed{
E_{Fi}=\frac{E_C+E_V}{2}
+\frac{k_BT}{2}\ln\left(\frac{N_V}{N_C}\right)
}
$$

Equivalently, using DOS effective masses:

$$
E_{Fi}-E_{\mathrm{midgap}}
=\frac34k_BT\ln\left(\frac{m_p^*}{m_n^*}\right)
$$

- If $N_C=N_V$, $E_{Fi}$ is **exactly at midgap**.
- Otherwise, it is shifted slightly from midgap.

> **Remember:** $n_i$ increases strongly with temperature, and the intrinsic Fermi level is near—but not necessarily exactly at—the middle of the bandgap.