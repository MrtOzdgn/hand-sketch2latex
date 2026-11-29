---
title: "Plasticity Lecture 1: Material Models and Elastic-Plastic Beam Bending"
course: Theory of Elasticity and Plasticity
date: 2026-11-29
tags: [plasticity, bauschinger-effect, elastic-perfectly-plastic, linear-hardening, ramberg-osgood, hardening, beam-bending, residual-stress, springback]
source: GoogleDrive/GoodNotes/Theory Of Elasticity And Plasticity/Plasticity Lecture 1.pdf
status: final
---

## Bauschinger effect

![Bauschinger effect](assets/2026-11-29-plasticity-lecture-1/bauschinger-effect.png)

$$
f_y \neq f_y' \neq f_y''
$$

Strain hardening depends on load history and occurs at different levels.

## Elastic-perfectly plastic material

![Elastic-perfectly plastic material](assets/2026-11-29-plasticity-lecture-1/elastic-perfectly-plastic.png)

- **Linear regime:** $-f_y < \sigma < f_y$, $\quad \sigma = E\varepsilon$
- **Plastic regime:** $|\sigma| = f_y$

$$
\sigma = +f_y : \quad \epsilon = \frac{f_y}{E} + \lambda
\qquad\qquad
\sigma = -f_y : \quad \epsilon = \frac{-f_y}{E} - \lambda
$$

- **Unphysical:** $|\sigma| > f_y$

$\lambda$ is a positive number, undefined magnitude.

## Elastic-linear hardening

![Elastic-linear hardening](assets/2026-11-29-plasticity-lecture-1/elastic-linear-hardening.png)

- $-f_y < \sigma < f_y \;\Rightarrow\; \sigma = E\varepsilon$
- $|\sigma| > f_y$:

$$
\sigma > +f_y : \quad \epsilon = \frac{f_y}{E} + \frac{1}{E_t}(\sigma - f_y)
$$

$$
\sigma < -f_y : \quad \epsilon = \frac{-f_y}{E} + \frac{1}{E_t}(\sigma + f_y)
$$

## Ramberg-Osgood model

![Ramberg-Osgood curve](assets/2026-11-29-plasticity-lecture-1/ramberg-osgood-curve.png)

$$
\epsilon = \epsilon^e + \epsilon^p = \frac{\sigma}{E} + \left(\frac{\sigma}{K}\right)^{\frac{1}{n}}
$$

$E$, $K$ and $n$ are identified from $m$ physical experiments $(\sigma_i, \epsilon_i)$, $i = 1, \dots, m$:

1. $E \to$ from low $\sigma, \epsilon$ experiments.
2. Split large amplitude experiments into elastic and plastic parts:
   $$
   e_i^e = \sigma_i / E \qquad \epsilon_i^p = \epsilon_i - e_i^e
   $$
3. Linear regression on $(\sigma_i, \epsilon_i^p)$ in log:

![Log-log regression](assets/2026-11-29-plasticity-lecture-1/ramberg-osgood-regression.png)

$$
\log\sigma = K' + n\log\epsilon^p \;\Rightarrow\; \sigma = K(\epsilon^p)^n, \qquad K' = \log K
$$

## Hardening (from the lecture slides, retyped)

Hardening: the yield stress seems to increase with increasing strain.

- **Isotropic:** yield in tension $\propto$ yield in compression.
- **Kinematic:** the interval between tension and compression yield remains constant.
- **Independent:** tension and compression yield evolve independently.

## Application: beam bending (from the lecture slides, retyped)

Rectangular section $B \times H$, elastic-perfectly plastic material.

**Partially plastic, $M_{max} = BH^2 f_y/5$:** the elastic core $h$ follows from

$$
M_{max} = \int_{-0.5H}^{0.5H} \sigma y \, dA = \frac{Bh^2 f_y}{6} + \frac{H-h}{2}\,\frac{H+h}{2}\,B f_y = \left(\frac{H^2}{4} - \frac{h^2}{12}\right) B f_y
\;\Rightarrow\; h = \sqrt{\tfrac{3}{5}}\,H = 0.775H
$$

Load reversal $\Delta M = -M_{max}$ is elastic: $\Delta\sigma_{max} = \dfrac{M \cdot 0.5H}{I} = 1.2 f_y$, which as an increment does not exceed the elastic limit. Superposing the two profiles gives a non-zero stress profile with $M = 0$ (extreme fibres at $\mp 0.2 f_y$, reversed sign) $\Rightarrow$ residual stress, **or eigenstress**.

**Fully plastic, $M_{max} = BH^2 f_y/4$:** no elastic core left; reversal gives $\Delta\sigma_{max} = 1.5 f_y$ and a residual profile reaching $\mp 0.5 f_y$ at the extreme fibres.

### Why?

Flat section remains flat (Euler beam theory), regardless of material state:

$$
\epsilon = \chi \cdot y \qquad y \to \text{distance from the neutral fiber}
$$

Direct relation between stress and strain is only applicable in the elastic range: $\sigma = E \cdot \epsilon$.

### Elastic regime

$$
M = \frac{BH^2 f_y}{6} \quad \text{(elastic limit)}
$$

![Elastic stress profile](assets/2026-11-29-plasticity-lecture-1/elastic-stress-profile.png)

At the extreme fiber of the beam $y = +0.5H$:

$$
\sigma = f_y \;\Rightarrow\; \chi = \frac{2 f_y}{EH}
$$

Below the elastic limit $\chi = \dfrac{M}{EI}$; after unloading $\chi = 0$.

### Elastic-plastic regime

Say

$$
M = 0.2\,BH^2 f_y \;>\; \underbrace{\tfrac{1}{6} BH^2 f_y}_{\text{elastic limit}}
$$

![Elastic-plastic stress profile](assets/2026-11-29-plasticity-lecture-1/elastic-plastic-stress-profile.png)

At transition $y = +0.5h \; (= 0.387H)$:

$$
\sigma = f_y \;\Rightarrow\; \chi = \frac{2 f_y}{Eh}
$$

At unloading: elastic springback

$$
\chi = \frac{2 f_y}{Eh} - \frac{M}{EI} = (2.58 - 2.4)\,\frac{f_y}{EH}
$$

## Conclusion

After unloading, the stress field differs from before loading: residual stresses remain within the body (cancelling out globally but not locally), so elastic-plastic analysis has to take load history into account.
