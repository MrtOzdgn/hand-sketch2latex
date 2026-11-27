---
title: "Lecture 7: 2D Elasticity in Cylindrical Coordinates"
course: Theory of Elasticity and Plasticity
date: 2026-11-27
tags: [cylindrical-coordinates, airy-stress-function, thick-walled-vessel, shrink-fit, torsion, worked-examples]
source: GoogleDrive/GoodNotes/Theory Of Elasticity And Plasticity/Lecture 7.pdf
status: final
---

## Cylindrical reference frame

$$
\underline{u}(\underline{x}) = \begin{Bmatrix} u_r(r,\theta) \\ u_\theta(r,\theta) \end{Bmatrix}
$$

The tangential displacement also has units of length, not angle.

![Radial and tangential displacement components](assets/2026-11-27-lecture-7-2d-elasticity-cylindrical-coordinates/polar-displacement.png)

![Stress components on a polar element](assets/2026-11-27-lecture-7-2d-elasticity-cylindrical-coordinates/polar-stress-element.png)

$$
\epsilon_{rr} = \frac{\partial u_r}{\partial r}
\qquad
\epsilon_{\theta\theta} = \frac{u_r}{r} + \frac{1}{r}\frac{\partial u_\theta}{\partial \theta}
\qquad
\epsilon_{r\theta} = \frac{1}{2}\left(\frac{1}{r}\frac{\partial u_r}{\partial \theta} + \frac{\partial u_\theta}{\partial r}\right)
$$

Stresses from the Airy stress function in polar coordinates:

$$
\begin{aligned}
\sigma_{rr} &= \frac{1}{r}\frac{\partial \phi}{\partial r} + \frac{1}{r^2}\frac{\partial^2 \phi}{\partial \theta^2} \\
\sigma_{\theta\theta} &= \frac{\partial^2 \phi}{\partial r^2} \\
\sigma_{r\theta} &= \frac{1}{r^2}\frac{\partial \phi}{\partial \theta} - \frac{1}{r}\frac{\partial^2 \phi}{\partial r \, \partial \theta} = -\frac{\partial}{\partial r}\left(\frac{1}{r}\frac{\partial \phi}{\partial \theta}\right)
\end{aligned}
$$

## Example 1: thick-walled pressure vessel

![Thick-walled vessel with inner pressure](assets/2026-11-27-lecture-7-2d-elasticity-cylindrical-coordinates/thick-walled-vessel.png)

$E, \nu$, isotropy. $p$ = differential pressure. Airy stress function:

$$
\phi(r) = \alpha \ln r + \beta r^2
$$

Find the $\underline{\underline{\sigma}}$ field and profile.

$$
\sigma_{rr} = \frac{1}{r}\left(\frac{\alpha}{r} + 2r\beta\right) = \frac{\alpha}{r^2} + 2\beta
\qquad
\sigma_{\theta\theta} = \frac{-\alpha}{r^2} + 2\beta
\qquad
\sigma_{r\theta} = 0
$$

**Boundary conditions**

$$
r = r_i: \quad \sigma_{rr}(r_i) = -p \quad \Rightarrow \quad \frac{\alpha}{r_i^2} + 2\beta = -p
$$

$$
r = r_o: \quad \sigma_{rr}(r_o) = 0 \quad \Rightarrow \quad -\frac{\alpha}{r_o^2} - 2\beta = 0
$$

$$
\alpha \left(\frac{1}{r_i^2} - \frac{1}{r_o^2}\right) = -p
\quad \Rightarrow \quad
\alpha = -p \left(\frac{r_i^2 r_o^2}{r_o^2 - r_i^2}\right)
\qquad
\beta = \frac{0.5 \, p \, r_i^2}{r_o^2 - r_i^2}
$$

$$
\sigma_{rr} = \frac{r_i^2}{r_o^2 - r_i^2} \, p \left[1 - \left(\frac{r_o}{r}\right)^2\right]
\qquad
\sigma_{\theta\theta} = \frac{r_i^2}{r_o^2 - r_i^2} \, p \left[1 - \left(\frac{r_o}{r}\right)^2\right]
$$

![Radial and hoop stress profiles through the wall](assets/2026-11-27-lecture-7-2d-elasticity-cylindrical-coordinates/vessel-stress-profile.png)

## Example 2: gear shrink-fitted to a shaft

![Gear of outer diameter 160 mm on a 40 mm shaft](assets/2026-11-27-lecture-7-2d-elasticity-cylindrical-coordinates/gear-on-shaft.png)

- Gear thickness: 10 mm
- Gear and shaft: $E = 210$ GPa, $\nu = 0.3$
- Friction gear/shaft: $\mu = 0.25$
- Torque $T = 200$ Nm must be transmitted safely, with safety factor 2.
- Find the oversize of the shaft with respect to the gear.

![Sector of the gear at the contact surface](assets/2026-11-27-lecture-7-2d-elasticity-cylindrical-coordinates/gear-sector.png)

$$
\int_0^{2\pi} \frac{400 \ \text{Nm}}{2\pi \, r_i} \, d\theta = \int_0^{2\pi} \frac{N_r \cdot \mu}{2\pi} \, d\theta
\qquad (r_i = 20\text{e-}3, \ \mu = 0.25)
$$

$$
\frac{400}{20\text{e-}3} = N_r \cdot \frac{1}{4}
\quad \Rightarrow \quad
N_r = 80000 = 80 \ \text{kN}
$$

$$
p = \frac{N_r}{\text{Area}} = \frac{N_r}{2\pi r_i t} = \frac{80\text{e+}3}{2\pi (20\text{e-}3)(10\text{e-}3)} = 63.7 \ \text{MPa}
$$

![Gear stresses from r = 20 mm to 80 mm](assets/2026-11-27-lecture-7-2d-elasticity-cylindrical-coordinates/contact-stress-profile.png)

### For the shaft

$$
\begin{Bmatrix} \epsilon_{rr} \\ \epsilon_{\theta\theta} \\ \epsilon_{r\theta} \end{Bmatrix}
= \frac{1}{E} \begin{bmatrix} 1 & -\nu & 0 \\ -\nu & 1 & 0 \\ 0 & 0 & 1+\nu \end{bmatrix}
\begin{Bmatrix} \sigma_{rr} \\ \sigma_{\theta\theta} \\ \sigma_{r\theta} \end{Bmatrix}
$$

- $\sigma_{rr}$ at $r = 20\text{e-}3$: $+63.7$ MPa, compressive
- $\sigma_{\theta\theta}$ at $r = 20\text{e-}3$: $-72.5$ MPa

$$
\frac{\partial u_\theta}{\partial \theta} = 0 \quad \text{at the shaft}
$$

$$
\epsilon_{\theta\theta} = \frac{1}{E}\Big((\sigma_{rr})(-\nu) + \sigma_{\theta\theta}\Big) = \frac{(63.7\text{e}6)(-0.3) - 72.5\text{e}6}{210\text{e}9} = \frac{-91.61\text{e}6}{210\text{e}9} = -436 \ \mu\text{strain}
$$

Axisymmetric, so the $\partial u_\theta / \partial\theta$ term drops:

$$
\epsilon_{\theta\theta} = \frac{u_r}{r} + \frac{1}{r}\frac{\partial u_\theta}{\partial \theta} = -436 \ \mu\text{strain}
$$

$$
-436\text{e-}6 \times 20\text{e-}3 = u_r
\qquad
u_r = 8.72 \times 10^{-6} = 8.72 \ \text{microns (outward for the gear)}
$$

Oversize is measured on diameters: $= 17.4 \ \mu\text{m}$.

![Stresses in the shaft and the gear](assets/2026-11-27-lecture-7-2d-elasticity-cylindrical-coordinates/shaft-and-gear-stresses.png)

Shaft: $\epsilon_{\theta\theta}(r_i) = -213 \ \mu\text{strain} \ \rightarrow \ u_r(r_i) = -4.3 \ \mu\text{m}$ (shaft inwards).

**Oversize**

| Radial displacement | Value |
| --- | --- |
| Gear | $8.7 \ \mu\text{m}$ outward |
| Shaft | $-4.3 \ \mu\text{m}$ inward |
| Total | $13 \ \mu\text{m}$ radial |

$$
\boxed{26 \ \mu\text{m diametral oversize on nominal } \varnothing = 40 \ \text{mm}}
$$

## Exercise 3: ring subjected to torsion

![Ring with shear stress tau applied on the outer radius](assets/2026-11-27-lecture-7-2d-elasticity-cylindrical-coordinates/ring-torsion.png)

$r_i \leq r \leq r_o$, $0 \leq \theta \leq 2\pi$. Shear stress $\tau$ is applied at $r = r_o$. Find the traction at $r = r_i$ and the stress field.

Airy's stress function:

$$
\phi(r,\theta) = \alpha r \theta \sin\theta + \beta \sin 2\theta + \gamma \theta
$$

Normally you should verify $\nabla^4 \phi = 0$ (the biharmonic equation), but this time we know it is satisfied.

$$
\frac{\partial \phi}{\partial r} = \alpha\theta\sin\theta
\qquad
\frac{\partial \phi}{\partial \theta} = \alpha r \sin\theta + \alpha r \theta \cos\theta + 2\beta\cos 2\theta + \gamma
$$

$$
\frac{\partial^2 \phi}{\partial r^2} = 0
\qquad
\frac{\partial^2 \phi}{\partial \theta^2} = \alpha r\cos\theta + \alpha r\cos\theta - \alpha r\theta\sin\theta - 4\beta\sin 2\theta
\qquad
\frac{\partial^2 \phi}{\partial r \, \partial \theta} = \alpha\sin\theta + \alpha\theta\cos\theta
$$

$$
\sigma_{rr} = \frac{1}{r}\frac{\partial \phi}{\partial r} + \frac{1}{r^2}\frac{\partial^2 \phi}{\partial \theta^2} = \frac{2\alpha\cos\theta}{r} - \frac{4\beta\sin 2\theta}{r^2}
\qquad
\sigma_{\theta\theta} = \frac{\partial^2 \phi}{\partial r^2} = 0
$$

$$
\sigma_{r\theta} = \frac{1}{r^2}\frac{\partial \phi}{\partial \theta} - \frac{1}{r}\frac{\partial^2 \phi}{\partial r \, \partial \theta} = \frac{2\beta\cos 2\theta + \gamma}{r^2}
$$

**Boundary conditions**

$$
r = r_o \rightarrow \sigma_{rr} = \frac{2\alpha\cos\theta}{r_o^2} - \frac{4\beta\sin 2\theta}{r_o^2} = 0
$$

$$
r = r_o \rightarrow \sigma_{r\theta} = \frac{2\beta\cos 2\theta}{r_o^2} + \frac{\gamma}{r_o^2} = \tau
$$

This holds for any arbitrary $\tau$, so we can set some things to zero:

$$
\alpha = 0 \qquad \beta = 0 \qquad \gamma = \tau r_o^2
$$

**Therefore:**

$$
\sigma_{rr} = 0 \qquad \sigma_{\theta\theta} = 0 \qquad \sigma_{r\theta} = \tau\left(\frac{r_o}{r}\right)^2 \qquad \sigma_{r\theta}(r_i) = \tau\left(\frac{r_o}{r_i}\right)^2
$$

![Shear on the outer and inner surfaces](assets/2026-11-27-lecture-7-2d-elasticity-cylindrical-coordinates/ring-torsion-result.png)

The outer and inner shear stresses both have positive signs, because the normal vectors are different.
