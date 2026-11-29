---
title: "Pneumatic Basics, Compressor Efficiencies and Valves"
course: Pneumatic and Hydraulic
date: 2026-11-30
tags: [pneumatics, ideal-gas, polytropic, compressor-efficiency, work, flow-coefficient, directional-valves, shuttle-valve, check-valve]
source: GoogleDrive/GoodNotes/Pneumatic And Hydraulic/Pneumatic Lecture Slides 2.pdf
status: final
---

## Definitions

- bar(a) $\to$ absolute pressure
- bar(g) $\to$ gauge pressure

$$
\Delta P = \rho g \Delta h \qquad \rho = 1.2\ \mathrm{kg/m^3}
$$

Air $\to$ compressible.

**Standard conditions** $\to$ $p = 1\ \text{bar}$, $t = 20^\circ\mathrm{C}$

**Volumetric flow** $\to$ free air delivered (f.a.d.) $[\mathrm{m^3/s}]$

### Ideal gas

$$
pv = RT \qquad v \to 1/\rho \qquad \text{air} \to 0.286\ \mathrm{kJ/kgK}
$$

$$
pV = n\bar{R}T \qquad \bar{R}: 8.31\ \mathrm{J/mole\,K}
$$

## Processes

- **Isothermal:** $pV = C$
- **Isentropic or adiabatic:** $pV^{1.4} = \text{constant}$ (1.4 for air)
- **Polytropic:** $pV^{n} = \text{constant}$, $\quad 1 < n < 1.4$

## Compressor efficiencies

**Volumetric efficiency**

$$
\eta_{vol} = \frac{V \text{ of free air per unit time}}{\text{displaced volume per unit time}}
$$

**Isothermal efficiency**

$$
\eta_{iso} = \frac{\text{isothermal power}}{\text{real compression power}}
$$

**Mechanical efficiency**

$$
\eta_{M} = \frac{\text{compression power}}{\text{shaft input power}}
$$

$$
\eta_{total} = \eta_{iso} \cdot \eta_{M}
$$

## Pneumatic basics

![Compression p-V diagram](assets/2026-11-30-pneumatic-basics-and-valves/compression-pv-diagram.png)

Work expression:

$$
A = \int_{V_2}^{V_1} p \, dV + p_2 V_2 - p_1 V_1
$$

### Work done

$$
A = \frac{n}{n-1}\left(p_2 V_2 - p_1 V_1\right) \quad \text{(polytropic)}
\qquad\qquad
A = p_1 V_1 \ln\frac{p_2}{p_1} \quad \text{(isothermal)}
$$

## Nominal flow $Q_n$

$k_v$ = flow coefficient $[\text{flowrate}/\text{bar}]$ $\to$ in SI $\Rightarrow$ American $\Rightarrow C_V$

$$
Q_n = 28.2\, K_v \sqrt{\Delta p \cdot p_2}
$$

## Directional valves

**X/Y valve:** X $\to$ number of ports, Y $\to$ number of positions.

![Hydraulic and pneumatic flow arrows](assets/2026-11-30-pneumatic-basics-and-valves/hydraulic-pneumatic-arrows.png)

Filled arrowhead: hydraulic. Open arrowhead: pneumatic.

![4/3 valve, load free in center](assets/2026-11-30-pneumatic-basics-and-valves/valve-4-3-load-free-center.png)

4/3 valve, load free in center.

- P $\to$ Pressure
- T $\to$ Tank (hydraulic)
- R/S $\to$ Vent (pneumatic)

## Logic operators

**Shuttle valve** $\to$ logic OR

![Shuttle valve](assets/2026-11-30-pneumatic-basics-and-valves/shuttle-valve.png)

**Check valve** $\to$ diode (one-way valve)
