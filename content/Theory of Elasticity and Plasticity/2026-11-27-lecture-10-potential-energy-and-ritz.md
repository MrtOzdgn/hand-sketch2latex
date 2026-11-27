---
title: "Lecture 10: Potential Energy and the Ritz Method"
course: Theory of Elasticity and Plasticity
date: 2026-11-27
tags: [potential-energy, ritz-method, thin-disc, circular-plate, worked-examples]
source: GoogleDrive/GoodNotes/Theory Of Elasticity And Plasticity/Lecture 10.pdf
status: final
---

## Potential energy

**External forces** $W(\underline{u})$:

$$
\underline{f} = -\underline{\nabla} W
\qquad
W = -\underline{F} \cdot \underline{u}
$$

**Internal forces:**

$$
U(\underline{u}) = \frac{1}{2}\int \underline{\underline{\sigma}}(\epsilon) : \epsilon \, d\Omega
$$

## Thin disc with internal pressure $p$

![Thin disc with a central hole under internal pressure](assets/2026-11-27-lecture-10-potential-energy-and-ritz/thin-disc-pressure.png)

Approximate $u_r(r)$ with $t \ll r_i, r_o$, isotropic $E, \nu$, using potential energy and the **Ritz approximation**:

$$
\hat{u}_1(r) = \alpha_1
\qquad
\hat{u}_2(r) = \alpha_2 r
\qquad
\hat{u}_3(r) = \alpha_3 r + \alpha_4
\qquad
\hat{u}_4(r) = \frac{\alpha_5}{r}
\qquad
\hat{u}_5(r) = \alpha_6 r + \frac{\alpha_7}{r}
$$

$$
V(u_r(r)) = \underbrace{-2\pi p t \, u_r(r_i) \, r_i}_{W} + \underbrace{\frac{E\pi t}{1-\nu^2}\int_{r_i}^{r_o}\left[r\left(\frac{du_r}{dr}\right)^2 + 2\nu u_r \frac{du_r}{dr} + \frac{u_r^2}{r}\right] dr}_{U}
$$

### Using $\hat{u}_1 = \alpha_1$

$$
V_1 = -2\pi p t r_i \alpha_1 + \frac{E\pi t}{1-\nu^2} \ln\frac{r_o}{r_i} \, \alpha_1^2
\qquad
\alpha_1 = \frac{p r_i (1-\nu^2)}{E \ln\frac{r_o}{r_i}}
$$

$$
V = -1.313 \, \frac{\pi t p^2 r_i^2}{E}
\qquad
\sigma_{rr}(r_i) = \frac{\nu p}{\ln\frac{r_o}{r_i}}
\qquad
\sigma_{rr}(r_o) = \frac{\nu p \, r_i}{r_o \ln\frac{r_o}{r_i}}
$$

### Using $\hat{u}_2 = \alpha_2 r$

$$
V(\alpha_2) = -2\pi t p \alpha_2 r_i^2 + \frac{E\pi t}{1-\nu}\alpha_2^2 (r_o^2 - r_i^2)
\qquad
\alpha_2 = \frac{p r_i^2 (1-\nu)}{E(r_o^2 - r_i^2)} = 0.233 \, \frac{p}{E}
$$

$$
V = -0.233 \, \frac{\pi t p^2 r_i^2}{E}
\qquad
\sigma_{rr}(r_i) = \frac{1}{3}p
\qquad
\sigma_{rr}(r_o) = \frac{1}{3}p
$$

### Using $\hat{u}_3 = \alpha_3 r + \alpha_4$

$$
V(\alpha_3, \alpha_4) = -2\pi t r_i p (\alpha_3 r_i + \alpha_4)
+ \frac{E\pi t}{1-\nu^2}\left[(1+\nu)\alpha_3^2 (r_o^2 - r_i^2) + 2(1+\nu)\alpha_3\alpha_4 (r_o - r_i) + \alpha_4^2 \ln\frac{r_o}{r_i}\right]
$$

$$
\alpha_3 = -0.96 \, \frac{p}{E}
\qquad
\alpha_4 = 3.111 \, \frac{p \, r_i}{E}
$$

$$
V = -1.513 \, \frac{\pi t p^2 r_i^2}{E}
\qquad
\sigma_{rr}(r_i) = -0.438 p
\qquad
\sigma_{rr}(r_o) = -0.908 p
$$

### Using $\hat{u}_4 = \alpha_5 / r$

$$
V(\alpha_5) = -2\pi t p \alpha_5 + \frac{E\pi t}{1+\nu}\alpha_5^2\left(\frac{1}{r_i^2} - \frac{1}{r_o^2}\right)
\qquad
\alpha_5 = p \, \frac{1+\nu}{E} \, \frac{r_i^2 r_o^2}{r_o^2 - r_i^2}
$$

$$
V = -1.733 \, \frac{\pi t p^2 r_i^2}{E}
\qquad
\sigma_{rr}(r_i) = -1.333 p
\qquad
\sigma_{rr}(r_o) = -0.333 p
$$

### Using $\hat{u}_5 = \alpha_6 r + \alpha_7 / r$

$$
V(\alpha_6, \alpha_7) = \frac{E\pi t}{1-\nu}\alpha_6^2 (r_o^2 - r_i^2) + \frac{E\pi t}{1+\nu}\alpha_7^2\left(\frac{1}{r_i^2} - \frac{1}{r_o^2}\right) - 2\pi t p (\alpha_6 r_i^2 + \alpha_7)
$$

$$
\alpha_6 = \frac{p(1-\nu) r_i^2}{E(r_o^2 - r_i^2)}
\qquad
\alpha_7 = \frac{p(1+\nu) r_i^2 r_o^2}{E(r_o^2 - r_i^2)}
$$

$$
V = -1.966 \, \frac{\pi t p^2 r_i^2}{E}
\qquad
\sigma_{rr}(r_i) = -p
\qquad
\sigma_{rr}(r_o) = 0
$$

**This is the minimum potential energy among the $\hat{u}$, so it is the best approximation.**

## Example 2: simply supported circular plate

![Circular plate of diameter 2R, simply supported, under a pressure p(r)](assets/2026-11-27-lecture-10-potential-energy-and-ritz/simply-supported-plate.png)

Load $p(r)$, thickness $t$, isotropic $E, \nu$. $V(\underline{u}) = ?$

$$
\underline{u}(r,\theta,z) = \begin{Bmatrix} z\theta_r \\ 0 \\ u_z(r) \end{Bmatrix} = \begin{Bmatrix} z\dfrac{du_z}{dr} \\ 0 \\ u_z(r) \end{Bmatrix}
$$

$$
\epsilon_{rr} = z\frac{d^2 u_z}{dr^2}
\qquad
\epsilon_{\theta\theta} = \frac{z}{r}\frac{du_z}{dr}
$$

$$
\sigma_{rr} = \frac{E}{1-\nu^2}\left(z\frac{d^2 u_z}{dr^2} + \nu\frac{z}{r}\frac{du_z}{dr}\right)
\qquad
\sigma_{\theta\theta} = \frac{E}{1-\nu^2}\left(\nu z\frac{d^2 u_z}{dr^2} + \frac{z}{r}\frac{du_z}{dr}\right)
$$

$$
U = \frac{1}{2}\int \underline{\underline{\sigma}} : \underline{\underline{\epsilon}} \, d\Omega
$$

$$
U(u_z) = \pi D \int_0^R \left[r\left(\frac{d^2 u_z}{dr^2}\right)^2 + 2\nu\frac{du_z}{dr}\frac{d^2 u_z}{dr^2} + \frac{1}{r}\left(\frac{du_z}{dr}\right)^2\right] dr
$$

$$
W(u_z) = -\int_0^{2\pi} p(r) \, u_z(r) \, r \, dr \, d\theta = -2\pi\int_0^R p(r) \, u_z(r) \, r \, dr
\qquad
V = W + U
$$

Approximate the deflection using the Ritz approach, with $p(r) = p$ constant for $0 \leq r \leq R$.

**Kinematic boundary conditions:** $u_z(R) = 0$ and $\dfrac{du_z}{dr}(0) = 0$.

Starting from $\alpha_1 r^2 + \alpha_2 r + \alpha_3$, with derivative $2\alpha_1 r + \alpha_2$:

$$
\alpha_2 = 0
\qquad
R^2\alpha_1 + \alpha_3 = 0 \ \Rightarrow \ R^2\alpha_1 = -\alpha_3
$$

Two possible Ritz functions:

$$
\hat{u}_{z1}(r) = \alpha(r^2 - R^2)
\qquad
\hat{u}_{z2}(r) = \alpha_1(r^2 - R^2) + \alpha_2(r^3 - R^3)
$$

$$
V(\alpha) = \frac{1}{2}\pi p \alpha R^4 + 4\pi D \alpha^2 (1+\nu) R^2
$$

Equilibrium:

$$
\frac{dV}{d\alpha} = 0
\quad \rightarrow \quad
\alpha = \frac{-pR^2}{16D(1+\nu)} = \frac{-3pR^2(1-\nu)}{4Et^3}
$$

$$
D = \frac{Et^3}{12(1-\nu^2)}
\qquad
\chi_{rr} = \frac{d^2 u_z}{dr^2}
\qquad
\chi_{\theta\theta} = \frac{du_z}{r \, dr}
$$

$$
M_{rr} = D(\chi_{rr} + \nu\chi_{\theta\theta})
\qquad
M_{\theta\theta} = D(\nu\chi_{rr} + \chi_{\theta\theta})
$$

$$
u_z(r) \simeq \frac{-3pR^2(1-\nu)}{4Et^3}(r^2 - R^2)
$$

Are $\epsilon_{rr}$ and $\epsilon_{\theta\theta}$ constant? $(= 2\alpha z)$

## Moments $M_{rr}$ and $M_{\theta\theta}$

Dynamic boundary condition at $r = R$ (the normal vector is $\underline{e}_r$): is it $\sigma_{rr}(r = R) = 0$, or $M_{rr}(R) = 0$?
