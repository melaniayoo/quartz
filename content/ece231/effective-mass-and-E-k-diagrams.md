---
title: Effective Mass and E-k Diagrams
---

## Effective Mass

Electrons in a crystal experience forces from the lattice. **Effective mass** ($m^*$) accounts for these effects when relating external force to acceleration:

$$
F_{\mathrm{ext}}=m^*a
$$

A smaller effective mass means greater acceleration under the same force.

The free-electron mass is:

$$
m_0=9.11\times10^{-31}\ \text{kg}
$$

## Wave–Particle Relationships

The de Broglie wavelength relates a particle’s wavelength to its momentum:

$$
\lambda=\frac{h}{p}
$$

Using the wavevector $k$:

$$
k=\frac{2\pi}{\lambda},
\qquad
p=\hbar k,
\qquad
\hbar=\frac{h}{2\pi}
$$

For a free, nonrelativistic electron:

$$
E=\frac{p^2}{2m_0}
=\frac{\hbar^2k^2}{2m_0}
$$

Its **E–k diagram is a parabola**.

![E-k diagram](./images/e-k-diagram.png)

## Effective Mass from an E–k Diagram

An E–k diagram plots electron energy against wavevector, which represents crystal momentum.

The band curvature determines effective mass along the plotted direction:

$$
\boxed{m^*=\frac{\hbar^2}{d^2E/dk^2}}
$$

- **Greater curvature** → smaller effective mass.
- **Flatter band** → larger effective mass.
- Near the CB minimum, electron effective mass is positive.
- Near the VB maximum, electron curvature is negative; holes are described using a positive effective mass.

GaAs conduction electrons have a smaller effective mass than Si electrons. For equal electric field and scattering time, this gives a higher drift speed:

$$
|v_d|=\mu E,
\qquad
\mu=\frac{q\tau}{m^*}
$$

Here, $\tau$ is the average time between scattering events.

## Direct and Indirect Bandgaps

| Property | Direct bandgap | Indirect bandgap |
| --- | --- | --- |
| CB minimum and VB maximum | Same $k$ | Different $k$ |
| Transition near the bandgap | Photon can drive the transition | Requires phonon participation |
| Light emission | Efficient | Much less efficient |
| Examples | GaAs, InP | Si, Ge |

A **phonon** is a quantum of lattice vibration that can supply or absorb the required crystal momentum.

Photon energy is:

$$
E_{\mathrm{photon}}=h\nu=\frac{hc}{\lambda}
$$

For a direct transition, the photon must supply at least the bandgap energy. In an indirect transition, phonon energy and momentum also participate.

![Bandgap](./images/direct-indirect-bandgap.png)

> **Remember:** Band curvature determines effective mass; the locations of the band extrema determine whether the gap is direct or indirect.