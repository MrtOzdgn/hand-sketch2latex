---
title: "Lecture 8: Semi-Infinite and Wedge-Like Domains"
course: Theory of Elasticity and Plasticity
date: 2026-11-27
tags: [airy-stress-function, semi-infinite-domain, point-load, wedge, mohr-circle, symmetry]
source: GoogleDrive/GoodNotes/Theory Of Elasticity And Plasticity/Lecture 8.pdf
status: final
---

## Semi-infinite domain under a uniform load

![Half-plane with a distributed load q on the left half of the surface](assets/2026-11-27-lecture-8-semi-infinite-and-wedge-domains/uniform-load-half-plane.png)

$$
\phi(r,\theta) = \alpha r^2 \sin\theta\cos\theta + \beta r^2 \theta
$$

Question: the $\underline{\underline{\sigma}}$ field and Mohr's circles.

$$
\frac{\partial \phi}{\partial r} = 2r\alpha\sin\theta\cos\theta + 2\beta r\theta
\qquad
\frac{\partial \phi}{\partial \theta} = r^2\left[\alpha\cos^2\theta - \alpha\sin^2\theta + \beta\right]
$$

$$
\frac{\partial^2 \phi}{\partial r^2} = 2\alpha\sin\theta\cos\theta + 2\beta\theta
\qquad
\frac{\partial^2 \phi}{\partial \theta \, \partial r} = 2r\left[\alpha\cos^2\theta - \alpha\sin^2\theta + \beta\right]
\qquad
\frac{\partial^2 \phi}{\partial \theta^2} = -4r^2\alpha\sin\theta\cos\theta
$$

$$
\sigma_{rr} = \frac{1}{r}\frac{\partial \phi}{\partial r} + \frac{1}{r^2}\frac{\partial^2 \phi}{\partial \theta^2} = 2\alpha\sin\theta\cos\theta + 2\beta\theta - 4\alpha\sin\theta\cos\theta = -2\alpha\sin\theta\cos\theta + 2\beta\theta
$$

$$
\boxed{\sigma_{rr} = -\alpha\sin 2\theta + 2\beta\theta}
\qquad
\boxed{\sigma_{\theta\theta} = \alpha\sin 2\theta + 2\beta\theta}
$$

$$
\sigma_{r\theta} = \left(\alpha\cos^2\theta - \alpha\sin^2\theta + \beta\right) - 2\left[\alpha\cos^2\theta - \alpha\sin^2\theta + \beta\right]
\quad \Rightarrow \quad
\boxed{\sigma_{r\theta} = -\alpha\cos 2\theta - \beta}
$$

### Traction boundary conditions

**$\theta = 0$, $0 < r < \infty$** (solution from the board), with $\underline{n} = -\underline{e}_\theta$:

$$
\underline{t}^{-e_\theta} = \begin{pmatrix} \sigma_{rr} & \sigma_{r\theta} \\ \sigma_{r\theta} & \sigma_{\theta\theta} \end{pmatrix} \begin{Bmatrix} 0 \\ -1 \end{Bmatrix} = \begin{Bmatrix} -\sigma_{r\theta} \\ -\sigma_{\theta\theta} \end{Bmatrix} = \underline{0}
$$

This explains which stress components must equate to zero.

$$
\sigma_{\theta\theta} = \alpha\sin 2\theta + 2\beta\theta = 0 \quad \text{(no new information)}
$$

$$
\sigma_{r\theta} = -\alpha\cos 2\theta - \beta = 0 \quad \Rightarrow \quad -\alpha - \beta = 0 \quad \Rightarrow \quad \boxed{\alpha = \frac{q}{2\pi}}
$$

**$\theta = \pi$, $0 < r < \infty$:**

$$
\sigma_{\theta\theta} = \alpha\sin 2\theta + 2\beta\theta = -q
\quad \Rightarrow \quad
\alpha\sin 2\pi + 2\beta\pi = -q
\quad \Rightarrow \quad
\boxed{\beta = \frac{-q}{2\pi}}
$$

With $\underline{n} = +\underline{e}_\theta$:

$$
\underline{t}^{e_\theta} = \begin{Bmatrix} \sigma_{r\theta}(r,\pi) \\ \sigma_{\theta\theta}(r,\pi) \end{Bmatrix} = \begin{Bmatrix} 0 \\ -q \end{Bmatrix}
\quad \rightarrow \quad
\sigma_{r\theta}(r,\pi) = -\alpha - \beta = 0, \quad \sigma_{\theta\theta}(r,\pi) = 2\beta\pi = -q
$$

$$
\alpha = \frac{+q}{2\pi} \qquad \beta = \frac{-q}{2\pi}
$$

$$
\sigma_{rr}(r,\theta) = \frac{-q}{2\pi}\left(\sin 2\theta + 2\theta\right)
\qquad
\sigma_{\theta\theta}(r,\theta) = \frac{q}{2\pi}\left(\sin 2\theta - 2\theta\right)
\qquad
\sigma_{r\theta}(r,\theta) = \frac{-q}{2\pi}\left(\cos 2\theta - 1\right)
$$

### Mohr's circles at $\theta = \{0, \frac{\pi}{4}, \frac{\pi}{2}, \frac{3\pi}{4}, \pi\}$

At $\theta = \frac{\pi}{4}$:

$$
\sigma_{rr} = \frac{-q}{2\pi}\left(1 + \frac{\pi}{2}\right) = -0.41\, q
\qquad
\sigma_{\theta\theta} = \frac{q}{2\pi}\left(1 - \frac{\pi}{2}\right) = -0.09\, q
\qquad
\sigma_{r\theta} = \frac{q}{2\pi} = 0.16\, q
$$

![Mohr's circle at theta = 45 degrees, centre -0.25, radius 0.226](assets/2026-11-27-lecture-8-semi-infinite-and-wedge-domains/mohr-circle-45deg.png)

## Semi-infinite domain under a point load

![Half-plane with a point load P on the surface](assets/2026-11-27-lecture-8-semi-infinite-and-wedge-domains/point-load-half-plane.png)

Thickness $t$. Find the $\underline{\underline{\sigma}}$ state.

$$
\phi(r,\theta) = \alpha r \theta \sin\theta
$$

$$
\frac{\partial \phi}{\partial r} = \alpha\theta\sin\theta
\qquad
\frac{\partial \phi}{\partial \theta} = \alpha r (\sin\theta + \theta\cos\theta)
$$

$$
\frac{\partial^2 \phi}{\partial r^2} = 0
\qquad
\frac{\partial^2 \phi}{\partial \theta^2} = \alpha r \left[\cos\theta + \cos\theta - \theta\sin\theta\right] = \alpha r \left[2\cos\theta - \theta\sin\theta\right]
\qquad
\frac{\partial^2 \phi}{\partial \theta \, \partial r} = \alpha \left[\sin\theta + \theta\cos\theta\right]
$$

Boundary condition: $\theta = \frac{\pi}{2}$, $0 \leq r < \infty$, $\underline{n} = +\underline{e}_\theta = \{0, 1\}^T$.

$$
\underline{t}^{e_\theta} = \begin{pmatrix} \sigma_{rr} & \sigma_{r\theta} \\ \sigma_{r\theta} & \sigma_{\theta\theta} \end{pmatrix} \begin{Bmatrix} 0 \\ 1 \end{Bmatrix} = \begin{Bmatrix} \sigma_{r\theta} \\ \sigma_{\theta\theta} \end{Bmatrix} = \underline{0}
$$

$$
\sigma_{rr} = \frac{\alpha\theta\sin\theta}{r} + \frac{\alpha}{r}(2\cos\theta - \theta\sin\theta) = \frac{2\alpha\cos\theta}{r}
$$

$$
\sigma_{\theta\theta} = 0
\qquad
\sigma_{r\theta} = \frac{\alpha}{r}(\sin\theta + \theta\cos\theta) - \frac{\alpha}{r}(\sin\theta + \theta\cos\theta) = 0
$$

We need more information.

![Half-disc cut out around the load, with radial stresses on the curved surface](assets/2026-11-27-lecture-8-semi-infinite-and-wedge-domains/half-disc-equilibrium.png)

**Force equilibrium:**

$$
P + \int_{-0.5\pi}^{0.5\pi} \sigma_{rr} \, t \cos\theta \, r \, d\theta = 0
$$

$$
P + \int_{-\pi/2}^{+\pi/2} \frac{2\alpha\cos\theta}{r} \, t \cos\theta \, r \, d\theta = 0
$$

$$
\int_{-\pi/2}^{+\pi/2} \cos^2\theta \, d\theta = \left[\frac{\theta}{2} + \frac{\sin 2\theta}{4}\right]_{-\pi/2}^{+\pi/2}
$$

$$
P + 2\alpha t + (\text{integral result}) = 0
\quad \Rightarrow \quad
\boxed{\alpha = \frac{-P}{\pi t}}
\qquad
\sigma_{rr}(r,\theta) = \frac{-2P}{\pi r t}\cos\theta
$$

## Wedge-like domain (cutting tool)

![Wedge with a point load P at the tip](assets/2026-11-27-lecture-8-semi-infinite-and-wedge-domains/wedge-point-load.png)

Thickness $t$ is small. Find the stress field.

$$
\phi(r,\theta) = \alpha_1 r\theta\cos\theta + \alpha_2 r\theta\sin\theta + \alpha_3\theta + \alpha_4\sin 2\theta
$$

$$
\frac{\partial \phi}{\partial r} = \alpha_1\theta\cos\theta + \alpha_2\theta\sin\theta
\qquad
\frac{\partial^2 \phi}{\partial r^2} = 0
$$

$$
\frac{\partial \phi}{\partial \theta} = \alpha_1 r(\cos\theta - \theta\sin\theta) + \alpha_2 r(\sin\theta + \theta\cos\theta) + \alpha_3 + 2\alpha_4\cos 2\theta
$$

$$
\frac{\partial^2 \phi}{\partial \theta^2} = \alpha_1 r\left[-\sin\theta - (\sin\theta - \theta\cos\theta)\right] + \alpha_2 r\left[\cos\theta + \cos\theta - \theta\sin\theta\right] - 4\alpha_4\sin 2\theta
$$

where the brackets reduce to $-2\sin\theta - \theta\cos\theta$ and $2\cos\theta - \theta\sin\theta$.

$$
\frac{\partial^2 \phi}{\partial \theta \, \partial r} = \alpha_1(\cos\theta - \theta\sin\theta) + \alpha_2(\sin\theta + \theta\cos\theta)
$$

$$
\sigma_{rr} = \frac{-2\alpha_1}{r}\sin\theta + \frac{2\alpha_2}{r}\cos\theta - \frac{4\alpha_4}{r^2}\sin 2\theta
\qquad
\sigma_{\theta\theta} = 0
\qquad
\sigma_{r\theta} = \frac{\alpha_3}{r^2} + \frac{2\alpha_4}{r^2}\cos 2\theta
$$

![Radial and shear stresses on the curved cut](assets/2026-11-27-lecture-8-semi-infinite-and-wedge-domains/wedge-stresses.png)

**Boundary conditions**

$0 < r < \infty$, $\theta = +\gamma$, $\underline{n} = -\underline{e}_\theta$:

$$
\sigma_{\theta\theta}(r,+\gamma) = 0
\qquad
\sigma_{r\theta}(r,\gamma) = \frac{\alpha_3 + 2\alpha_4\cos 2\gamma}{r^2} = 0
$$

$0 < r < \infty$, $\theta = -\gamma$, $\underline{n} = +\underline{e}_\theta$:

$$
\sigma_{\theta\theta}(r,-\gamma) = 0
\qquad
\sigma_{r\theta}(r,-\gamma) = \alpha_3 + 2\alpha_4\cos 2\gamma = 0
$$

Along $r$, $\theta = 0$:

$$
P + \int_{-\gamma}^{+\gamma} \sigma_{rr} \, r \, d\theta \, t\cos\theta - \int_{-\gamma}^{\gamma} \sigma_{r\theta} \, r \, d\theta \, t \sin\theta = 0
$$

Even and odd simplifications in the integral apply:

$$
\alpha_2 = \frac{P}{(2\gamma + \sin 2\gamma)\, t}
\qquad
\alpha_1 = \alpha_3 = \alpha_4 = 0
$$

$$
\boxed{\sigma_{rr} = \frac{-2P\cos\theta}{(2\gamma + \sin 2\gamma)\, t\, r}}
\qquad
\boxed{\sigma_{r\theta} = 0, \quad \sigma_{\theta\theta} = 0}
$$

## Remarks on the stress function $\phi(r,\theta)$

$$
\phi \sim r^n \quad \longrightarrow \quad \sigma \sim r^{n-2}
$$

In our case $n = 1 \rightarrow \sigma \sim \frac{1}{r}$: the area increases linearly with $r$, so the stress reduces with $\frac{1}{r}$, since $P$ is constant and finite.

**Symmetry and anti-symmetry of the $\underline{\underline{\sigma}}$ field in $\theta$:**

- If $\underline{\underline{\sigma}}$ is symmetric in $\theta$, then $\phi$ is symmetric.
- Symmetry $\rightarrow$ even functions in $\theta$.
- Anti-symmetry $\rightarrow$ odd functions in $\theta$.
