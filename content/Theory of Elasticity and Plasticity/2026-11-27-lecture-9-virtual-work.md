---
title: "Lecture 9: Virtual Work"
course: Theory of Elasticity and Plasticity
date: 2026-11-27
tags: [virtual-work, virtual-displacements, virtual-forces, torsion, coil-spring, worked-examples]
source: GoogleDrive/GoodNotes/Theory Of Elasticity And Plasticity/Lecture 9.pdf
status: final
---

## Virtual displacements

- **Real:** $\rho\underline{b}$, $\underline{t}^{n}$, $\underline{\underline{\sigma}}$
- **Virtual:** $\delta\underline{u}$, $\delta\underline{\underline{\epsilon}}$ (compatible)

$$
\delta W_{ext} = \int_\Omega \rho\underline{b} \cdot \delta\underline{u} \, d\Omega + \int_\Gamma \underline{t}^{n} \cdot \delta\underline{u} \, d\Gamma
\qquad
\delta W_{int} = \int_\Omega \underline{\underline{\sigma}} : \delta\underline{\underline{\epsilon}} \, d\Omega
$$

$$
\forall \, \delta\underline{u}, \delta\underline{\underline{\epsilon}}: \ \delta W_{ext} = \delta W_{int}
\quad \Longleftrightarrow \quad \text{all equations of equilibrium}
$$

## Virtual forces

- **Real:** $\underline{u}$, $\underline{\underline{\epsilon}}$
- **Virtual:** $\rho\,\delta\underline{b}$, $\delta\underline{t}^{n}$, $\delta\underline{\underline{\sigma}}$ (in equilibrium)

$$
\delta W^*_{ext} = \int_\Omega \rho\,\delta\underline{b} \cdot \underline{u} \, d\Omega + \int_\Gamma \delta\underline{t}^{n} \cdot \underline{u} \, d\Gamma
\qquad
\delta W^*_{int} = \int_\Omega \delta\underline{\underline{\sigma}} : \underline{\underline{\epsilon}} \, d\Omega
$$

$$
\forall \, \rho\,\delta\underline{b}, \delta\underline{t}^{n}, \delta\underline{\underline{\sigma}}: \ \delta W^*_{ext} = \delta W^*_{int}
\quad \Longleftrightarrow \quad \text{compatibility}
$$

## Example 1: thin-walled rod in torsion

![Thin-walled rod of length L loaded by a torque T](assets/2026-11-27-lecture-9-virtual-work/thin-walled-rod-torsion.png)

Average diameter $\varnothing 2R$, wall thickness $t$, material $E, G, \nu$. What is the deformation of the rod? $\varphi$: angular deformation.

$$
\delta W^*_{ext} = \delta T \, \varphi \qquad \delta T = 1
\qquad
\delta W^*_{int} = \int_\Omega \delta\sigma_{ij} \, \epsilon_{ij} \, d\Omega
$$

$$
\delta\sigma_{ij} \rightarrow \delta\sigma_{z\theta} = \delta\sigma_{\theta z} = \frac{dT / R}{2\pi R t} = \frac{1}{2\pi R^2 t}
$$

$$
\epsilon_{ij} \rightarrow \epsilon_{z\theta} = \epsilon_{\theta z} = \frac{T / R}{2\pi R t \, 2G} = \frac{T}{4\pi R^2 t G}
$$

$d\Omega = dr \, r \, d\theta \, dz$, with bounds:

- $r$: $R - 0.5t \rightarrow R + 0.5t$
- $\theta$: $0 \rightarrow 2\pi$
- $z$: $0 \rightarrow L$

$$
\delta W^*_{int} = \frac{1}{2\pi R^2 t} \cdot \frac{T}{4\pi R^2 t G} \cdot 2L \cdot 2\pi t R^2
$$

Equate $\delta W_{int} = \delta W_{ext}$:

$$
\boxed{\varphi = \frac{TL}{2A^* G t R}} \qquad A^* = \pi R^2
$$

## Example 2: thin-walled rectangular tube

![Rectangular tube of width B, height H, wall thickness t and length L](assets/2026-11-27-lecture-9-virtual-work/rectangular-box-torsion.png)

Angular deformation $\varphi$?

$$
A^* = BH \qquad \tau = \frac{T}{2A^* t} \quad \text{(constant and aligned with the contour)}
$$

$$
\delta W^*_{int} = \int_\Omega \delta\sigma_{ij} \, \epsilon_{ij} \, d\Omega
\qquad
\delta\sigma_{ij} = \delta\sigma_{zx} = \delta\sigma_{xz} = \frac{dT}{2A^* t}
$$

$$
\epsilon_{ij} = \epsilon_{xz} = \epsilon_{zx} = \frac{T}{2A^* t G}
\qquad
\delta W^*_{ext} = \delta T \, \varphi
$$

With $\delta T = 1$ and $dT = 1$:

$$
\delta T \, \varphi = \iiint \frac{T \, dT}{4A^* A^* t^2 G} \, dx \, dy \, dz
$$

$$
\varphi = 2\int_0^L \int_{-B/2}^{B/2} \frac{T}{4B^2H^2t^2G} \, dx \, t \, dz
+ 2\int_0^L \int_{-H/2}^{+H/2} \frac{T}{4B^2H^2t^2} \, t \, dy \, dz
$$

$$
\varphi = \frac{TL}{2BH^2 t G} + \frac{TL}{2B^2 H t G}
$$

$$
\varphi = \frac{TL(B + H)}{2(A^*)^2 t G}
$$

## Example 3: coil spring

![Coil spring of diameter D loaded by a force F](assets/2026-11-27-lecture-9-virtual-work/coil-spring.png)

![Wire cross-section of diameter d](assets/2026-11-27-lecture-9-virtual-work/wire-cross-section.png)

Wire cross-section $\varnothing d$, $n$ windings, isotropic material $G$. What is the spring stiffness?

$$
F = k \cdot x
\qquad
\frac{x / n}{D / 2} = d\theta
$$

$$
\delta W_{ext} = \delta F \cdot x \qquad \delta F = 1 \qquad T = \frac{D}{2} F
$$

$$
\delta W_{int} = \delta\sigma_{ij} \, \epsilon_{ij} \, d\Omega
$$

$$
\delta\sigma_{ij} = \delta\sigma_{z\theta} = \delta\sigma_{\theta z} = \frac{2(0.5)D \, \delta F}{\pi r^3} = \frac{16 D r}{\pi d^4}
$$

$$
\epsilon_{ij} \rightarrow \epsilon_{\theta z} = \epsilon_{z\theta} = \frac{T}{\pi r^2 \, 2G} = \frac{8 F d r}{\pi d^4}
\qquad
d = 2r, \quad D = 2R
$$

![Unwound wire: length z, rise L over n pi D](assets/2026-11-27-lecture-9-virtual-work/helix-unwound.png)

$$
n\pi D \gg L \quad \Rightarrow \quad z \cong n\pi D
$$

Volume element $dr \cdot r \, d\theta \cdot dz$:

$$
\delta W^*_{int} = \int_0^{n\pi D} dz \int_0^{2\pi} d\theta \int_0^{0.5d} dr \, \frac{16 D r}{\pi d^4} \, \frac{8 F D r}{\pi d^4 G} \, 2r
$$

$$
\boxed{u = \frac{8 n D^3}{G d^4} F}
$$
