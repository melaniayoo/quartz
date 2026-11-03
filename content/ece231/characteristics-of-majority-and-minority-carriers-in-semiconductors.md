---
title: Characteristics of Majority and Minority Carriers in Semiconductors
---

## What This Lab Is About

Lab 2 explored **majority- and minority-carrier transport** in semiconductors through two experiments:

- **Hall effect:** determine semiconductor type, carrier concentration, and majority-carrier mobility.
- **Haynes–Shockley:** study injected minority carriers and calculate drift velocity, mobility, and diffusion coefficient.

## Hall Effect — Majority Carriers

### What I Did

- Passed currents of **5, 10, 20, 30, and 50 mA** through a silicon sample.
- Measured the Hall voltage without a magnet and with both magnetic-field directions.
- Corrected the Hall voltage for the offset measured without a magnet.
- Calculated carrier concentration, electric field, mobility, and drift velocity.
- Plotted drift velocity against electric field and estimated mobility from the slope.

### What I Learned

A magnetic field deflects moving carriers, creating a transverse **Hall voltage**. Its polarity, together with the current direction, magnetic-field direction, and voltmeter connections, identifies the majority-carrier type.

Reversing the magnetic field reverses the Hall-voltage polarity.

#### Correcting the Hall Voltage

The measured voltage may be nonzero even without a magnetic field because of sample or contact asymmetry.

$$
V_{Hp}=V_{HBp}-V_{HB0}
$$

$$
V_{Hn}=V_{HBn}-V_{HB0}
$$

$$
V_H=\frac{V_{Hp}-V_{Hn}}{2}
$$

#### Carrier Concentration

$$
E_y=\frac{V_H}{W_p}
$$

$$
N=\left|\frac{I_xB_z}{qE_yWd}\right|
$$

Here, $N$ represents the majority-carrier concentration: $n$ for electrons or $p$ for holes. It approximately equals the dopant density when dopants are fully ionized and compensation is negligible.

My calculated concentration was approximately:

$$
N\approx2.81\times10^{15}\ \text{cm}^{-3}
$$

Changing the current does **not** change the actual dopant density of the sample.

#### Electric Field and Contact Resistance

$$
E_x=\frac{V_{EFM}}{L_p}
$$

The smaller internal measurement pads reduce the influence of voltage drops at the large current contacts, giving a better estimate of the field inside the sample.

For the Hall setup, the sample voltage excludes the drop across the series resistor:

$$
V_s=V_{DC}-I_x(270\,\Omega)
$$

#### Mobility and Drift Velocity

$$
\mu=\frac{|I_x|}{qNE_xWd}
$$

$$
v_d=\mu E_x
$$

At low fields, approximately constant mobility gives a linear relationship between drift velocity and electric field.

Using the endpoints of my graph:

$$
\mu_{\text{slope}}
=\frac{\Delta v_d}{\Delta E_x}
\approx1032.92\ \text{cm}^2/(\text{V}\cdot\text{s})
$$

At very high fields, drift velocity can approach saturation because of increased carrier scattering.

## Haynes–Shockley — Minority Carriers

### What I Did

- Injected short pulses of **minority electrons into a p-type silicon sample**.
- Used an oscilloscope to measure the delay between injection and the collected pulse peak.
- Repeated the measurements for $V_{EFM}$ from **1 to 2 V**.
- Calculated electron drift velocity, mobility, and diffusion coefficient.

### Experimental Setup

![Haynes–Shockley sample and contact wiring](./images/haynes-shockley.jpeg)
![Haynes–Shockley Setup](./images/haynes-shockley-setup.jpeg)
![Haynes–Shockley Oscilloscope](./images/haynes-shockley-oscilloscope.jpeg)

![signal](./images/injected-minority-electron-signal.jpeg)

### What I Learned

The injected carrier pulse changes through three processes:

- **Drift:** moves the pulse under the applied electric field.
- **Diffusion:** spreads the pulse.
- **Recombination:** reduces the number of excess carriers.

At lower electric fields, carriers take longer to reach the collection contact. The pulse therefore arrives later and has more time to spread and undergo recombination.

> A longer transit time does not necessarily mean a longer recombination lifetime.

### Transit Time, Velocity, and Mobility

For this sample:

$$
d=0.05\ \text{cm},\qquad X=0.20\ \text{cm}
$$

Here, $d$ is the injection-to-collection distance.

$$
E_f=\frac{V_{EFM}}{X}
$$

$$
v_d=\frac{d}{t_0}
$$

$$
\mu_n=\frac{d}{t_0E_f}
$$

As the field increased, my measured transit time decreased from **11.90 to 9.32 µs**, and drift velocity increased from approximately **4202 to 5365 cm/s**.

### Einstein Relation

Mobility and diffusion coefficient are related by:

$$
\frac{D_n}{\mu_n}=\frac{kT}{q}
$$

Assuming $T=300\ \text{K}$:

$$
D_n=0.0259\mu_n
$$

Therefore, a graph of **diffusion coefficient versus mobility** is linear, with slope:

$$
\frac{kT}{q}\approx0.0259\ \text{V}
$$

In this lab, diffusion coefficient was calculated from mobility rather than independently measured from pulse spreading.

## Concepts I Should Remember

### Intrinsic vs. Extrinsic Semiconductors

- **Intrinsic:** pure, undoped semiconductor with equal electron and hole concentrations:
  $$
  n=p=n_i
  $$
- **Extrinsic:** semiconductor intentionally doped to modify its electrical properties.
- **n-type:** electrons are majority carriers; holes are minority carriers.
- **p-type:** holes are majority carriers; electrons are minority carriers.
- Doping does not mean the material has an overall net charge: the bulk remains approximately electrically neutral.

### What the Hall Effect Actually Is

The Hall effect is the development of a **transverse voltage** across a current-carrying material in a perpendicular magnetic field.

1. Current flows through the sample.
2. The magnetic force deflects moving carriers toward one side:
   $$
   \mathbf{F}_B=q\mathbf{v}\times\mathbf{B}
   $$
3. Charge separation creates an opposing electric field.
4. The electric and magnetic forces eventually balance.

The Hall-voltage polarity identifies the carrier type only when the current direction, magnetic-field direction, and voltmeter polarity are known.

**Applications:** current sensing, position sensing, and speed sensing.

### Two Relationships to Keep Separate

**Drift velocity and electric field:**

$$
v_d=\mu E
$$

Mobility describes how readily carriers drift under an electric field.

**Einstein relation:**

$$
\frac{D}{\mu}=\frac{kT}{q}
$$

This connects diffusion coefficient and mobility. At approximately 300 K:

$$
D\approx0.0259\mu
$$

### Interpreting the Haynes–Shockley Pulse

- **Pulse movement:** drift.
- **Pulse spreading:** diffusion.
- **Loss of excess carriers:** recombination.
- **Transit time:** time for carriers to travel between injection and collection.
- **Lifetime:** characteristic time for excess carriers to disappear through recombination.

Transit time and carrier lifetime are different quantities.