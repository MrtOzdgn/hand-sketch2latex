---
title: "Lecture 6: 2D Elasticity Problems and the Airy Stress Function"
course: Theory of Elasticity and Plasticity
date: 2026-11-27
tags: [2d-elasticity, airy-stress-function, plane-stress, boundary-conditions, beam-bending, mohr-circle, worked-examples]
source: GoogleDrive/GoodNotes/Theory Of Elasticity And Plasticity/Lecture 6.pdf
status: final
---

## Example: square sheet with edge length $L$

![Square sheet with edge tractions and the three displacement constraints](assets/2026-11-27-lecture-6-airy-stress-function-2d/square-sheet-tractions.png)

$A$ and $B$ are constant numbers $[\text{Pa}]$. Find $\underline{u}(\underline{x})$.

$$
\underline{t}^{e_x} = \begin{Bmatrix} A \\ B \end{Bmatrix}
\qquad
\underline{t}^{e_y} = \left\{ B, \frac{Ax}{L} \right\}^T
\qquad
\underline{t}^{-e_x} = \begin{Bmatrix} -B \end{Bmatrix}
\qquad
\underline{t}^{-e_y} = \begin{Bmatrix} -B \\ -\frac{A^2}{L} \end{Bmatrix}
$$

Constraints:

$$
\frac{\partial u_x}{\partial y}(0,0) = 0
\qquad
u_x(0,L) = 0
\qquad
u_y(L,0) = 0
$$

Displacement ansatz:

$$
u_x(x,y) = \alpha_1 + \alpha_2 x + \alpha_3 y + \alpha_4 x^2 + \alpha_5 xy + \alpha_6 y^2
$$

$$
u_y(x,y) = \beta_1 + \beta_2 x + \beta_3 y + \beta_4 x^2 + \beta_5 xy + \beta_6 y^2
$$

Strains:

$$
\epsilon_{xx} = \frac{\partial u_x}{\partial x} = \alpha_2 + 2\alpha_4 x + \alpha_5 y
\qquad
\epsilon_{yy} = \frac{\partial u_y}{\partial y} = \beta_3 + \beta_5 x + 2\beta_6 y
$$

$$
\epsilon_{xy} = 0.5\left(\alpha_3 + \alpha_5 x + 2\alpha_6 y + \beta_2 + 2\beta_4 x + \beta_5\right)
$$

Stresses:

$$
\sigma_{xx} = \frac{E}{1-\nu^2}\left[\alpha_2 + \nu\beta_3 + (2\alpha_4 + \nu\beta_5)x + (\alpha_5 + 2\beta_6\nu)y\right] \quad \leftarrow A
$$

$$
\sigma_{yy} = \frac{E}{1-\nu^2}\left[\nu\alpha_2 + \beta_3 + (2\nu\alpha_4 + \beta_5)x + (\nu\alpha_5 + 2\beta_6)y\right] \quad \leftarrow \frac{Ax}{L}
$$

$$
\sigma_{xy} = \frac{E}{2(1+\nu)}\left[\alpha_3 + \beta_2 + (\alpha_5 + 2\beta_4)x + (2\alpha_6 + \beta_5)y\right] \quad \leftarrow B
$$

$\Rightarrow$ 9 equations from stress, plus 3 equations from displacement:

$$
\begin{aligned}
\alpha_2 + \nu\beta_3 &= \frac{1-\nu^2}{E}A & \nu\alpha_2 + \beta_3 &= 0 & \alpha_3 + \beta_2 &= \frac{2(1+\nu)B}{E} \\
2\alpha_4 + \nu\beta_5 &= 0 & 2\nu\alpha_4 + \beta_5 &= \frac{1-\nu^2}{EL}A & \alpha_5 + 2\beta_4 &= 0 \\
\alpha_5 + 2\nu\beta_6 &= 0 & \nu\alpha_5 + 2\beta_6 &= 0 & 2\alpha_6 + \beta_5 &= 0
\end{aligned}
$$

$$
\alpha_3 = 0
\qquad
\beta_1 + \beta_2 L + \beta_4 L^2 = 0
\qquad
\alpha_1 + \alpha_3 L + \alpha_6 L^2 = 0
$$

$$
\underline{u}(\underline{X}) = \begin{Bmatrix}
\frac{Ax}{E}\left(1 - \frac{\nu x}{2L}\right) - \frac{Ay^2}{2EL} - \frac{AL}{2E} \\
\frac{Ay}{E}\left(\frac{x}{L} - \nu\right) + \frac{2B}{E}(1+\nu)(x - L)
\end{Bmatrix}
$$

Sketch of the deformation:

![Undeformed square and the deformed shape](assets/2026-11-27-lecture-6-airy-stress-function-2d/deformed-square.png)

## Example: rectangular prismatic body $L \times H$

![Prismatic body of length L, height H and unit thickness](assets/2026-11-27-lecture-6-airy-stress-function-2d/prismatic-body.png)

Unit thickness $\rightarrow$ plane stress.

$$
\phi(x,y) = \alpha x y^3 + \beta x y
$$

Which load case is this?

$$
\frac{\partial^2 \phi}{\partial y^2} = \sigma_{xx} = 6\alpha xy + \beta x = x(6\alpha y + \beta)
\qquad
\frac{\partial^2 \phi}{\partial x^2} = \sigma_{yy} = 0
\qquad
-\frac{\partial^2 \phi}{\partial x \partial y} = \sigma_{xy} = -3\alpha y^2 - \beta
$$

$$
\underline{\underline{\sigma}} = \begin{bmatrix} 6\alpha xy + \beta x & -3\alpha y^2 - \beta \\ -3\alpha y^2 - \beta & 0 \end{bmatrix}
$$

![Values of the axial stress at points along the body](assets/2026-11-27-lecture-6-airy-stress-function-2d/corner-stresses.png)

**Edge $x = 0$**, $\underline{n} = \{-1, 0\}^T$: $\sigma_{xx} = 0$, $\sigma_{yy} = 0$, $\sigma_{xy} = -3\alpha y^2 - \beta$.

$$
\underline{t}^{-e_x} = \begin{Bmatrix} 0 \\ 3\alpha y^2 + \beta \end{Bmatrix}
$$

Effect of this traction on the edge:

$$
\underline{F} = \int_\Gamma \underline{t}^{-e_x} \, d\Gamma = \int_{-0.5H}^{+0.5H} (3\alpha y^2 + \beta) \, dy \, \underline{e}_y = \left\{ \tfrac{1}{4}\alpha H^3 + \beta H \right\}
$$

$$
\underline{M} = \int_{-0.5H}^{0.5H} \underline{r} \times \underline{t}^{-e_x} \, d\Gamma = \underline{0}
\quad \rightarrow \text{the integrand is odd, therefore zero.}
$$

**Edge $x = L$:** $\sigma_n = \sigma_{xx}$, $\sigma_s = \sigma_{xy}$.

$$
\underline{t}^{e_x} = \begin{Bmatrix} 6\alpha L y \\ -3\alpha y^2 + \beta \end{Bmatrix}
\qquad
\underline{F} = \begin{Bmatrix} 0 \\ -\frac{1}{4}\alpha H^3 - \beta H \end{Bmatrix}
$$

$$
M = \int_{-0.5H}^{+0.5H} 6\alpha L y \, dy = \Big[ 3\alpha L y^2 \Big]_{-0.5H}^{+0.5H} = 1.5 \alpha L H^2
$$

**Top and bottom edges:**

| Edge $y = +0.5H$ | Edge $y = -0.5H$ |
| --- | --- |
| $\underline{n} = \{0, 1\}^T$ | $\underline{n} = \{0, -1\}^T$ |
| $\underline{t}^{e_y} = \{-\frac{3}{4}\alpha H^2 - \beta, \ 0\}^T$ | $\underline{t}^{-e_y} = \{\frac{3}{4}\alpha H^2 + \beta, \ 0\}^T$ |

This case is a **beam bending**. If $\frac{3}{4}\alpha H^2 + \beta = 0$, the top and bottom shears come out zero.

![Beam with opposite end forces and an end moment](assets/2026-11-27-lecture-6-airy-stress-function-2d/beam-bending.png)

$$
M = -FL \, \underline{e}_z
$$

$$
\underline{\underline{\sigma}} = \begin{bmatrix}
\dfrac{6Fxy}{H^2} & \dfrac{3F}{2H} - \dfrac{6Fy^2}{H^3} \\
\dfrac{3F}{2H} - \dfrac{6Fy^2}{H^3} & 0
\end{bmatrix}
$$

## Example: triangular wall under hydrostatic load

![Triangular wedge of height H and angle beta with a linearly increasing pressure on the vertical face](assets/2026-11-27-lecture-6-airy-stress-function-2d/dam-wedge.png)

What is $\underline{\underline{\sigma}}$?

$$
\phi(x,y) = \alpha_1 x^3 + \alpha_2 x^2 y + \alpha_3 x y^2 + \alpha_4 y^3
$$

Edge $x = 0$: $\underline{n} = \{-1, 0\}^T$, $\underline{t}^{-e_x} = \rho g y \, \underline{e}_x$.

**Solution**

$$
\sigma_{xx} = \frac{\partial^2 \phi}{\partial y^2} = 2\alpha_3 x + 6\alpha_4 y
\qquad
\sigma_{yy} = \frac{\partial^2 \phi}{\partial x^2} = 6\alpha_1 x + 2\alpha_2
\qquad
\sigma_{xy} = -\frac{\partial^2 \phi}{\partial x \partial y} = -2\alpha_2 x - 2\alpha_3 y
$$

$$
\underline{\underline{\sigma}} = \begin{Bmatrix}
2a_3 x + 6a_4 y & -2a_2 x - 2a_3 y \\
-2a_2 x - 2a_3 y & 6a_1 x + 2a_2
\end{Bmatrix}
$$

$$
\underline{t}^{-e_x} = \underline{\underline{\sigma}} \cdot \underline{n} = \begin{Bmatrix} -2a_3 x - 6a_4 y \\ 2a_2 x + 2a_3 y \end{Bmatrix} = \rho g y \, \underline{e}_x
$$

With $x = 0$:

$$
\boxed{a_4 = \frac{-\rho g}{6}} \qquad \boxed{a_3 = 0}
$$

Resultant force and moment on this face:

$$
\underline{t}^{-e_x} = \begin{Bmatrix} -\rho g y \\ 0 \end{Bmatrix}
\qquad
F = \int_0^H \underline{t}^{-e_x} \, dy = \left[ \frac{-\rho g y^2}{2} \right]_0^H = \frac{-\rho g H^2}{2}
$$

$$
M = \int_0^H -\rho g y^2 \, dy = \left[ \frac{-\rho g y^3}{3} \right]_0^H = \frac{-\rho g H^3}{3}
$$

**On the free edge:** $x = y \tan\beta$, $y = x \cot\beta$, and $\underline{t}^{n} = \underline{\underline{\sigma}} \cdot \underline{n}$.

![Outward normal of the inclined free edge](assets/2026-11-27-lecture-6-airy-stress-function-2d/free-edge-normal.png)

$$
\underline{n} = \begin{Bmatrix} \cos\beta \\ -\sin\beta \end{Bmatrix}
$$

$$
\sigma_{xx} = -\rho g y
\qquad
\sigma_{yy} = (6a_1 \tan\beta + 2a_2) y
\qquad
\sigma_{xy} = -2a_2 \tan\beta \, y
$$

$$
\underline{\underline{\sigma}} \cdot \underline{n} = \begin{bmatrix}
-\rho g y & -2a_2 \tan\beta \, y \\
-2a_2 \tan\beta \, y & (6a_1 \tan\beta + 2a_2) y
\end{bmatrix}
\begin{Bmatrix} \cos\beta \\ -\sin\beta \end{Bmatrix}
$$

$$
\underline{t}^{n} = \begin{Bmatrix}
-\rho g y \cos\beta + 2a_2 \tan\beta \, y \sin\beta \\
-2a_2 \tan\beta \, y \cos\beta - y \sin\beta \, (6a_1 \tan\beta + 2a_2)
\end{Bmatrix}
$$

First component set to zero:

$$
-\rho g y \cos\beta + 2a_2 \tan\beta \, y \sin\beta = 0
\quad \Rightarrow \quad
\boxed{a_2 = \frac{\rho g \cos\beta}{2 \tan\beta \sin\beta} = \frac{\rho g}{2\tan^2\beta}}
$$

Substituting into the second component:

$$
-\frac{2 \rho g}{2\tan\beta} \tan\beta \, y \cos\beta - y \sin\beta \left( 6a_1 \tan\beta + \frac{2 \rho g}{2\tan^2\beta} \right)
$$

$$
\boxed{a_1 = \frac{-\rho g}{6 \tan^3\beta}}
$$

**Result**, valid in the entire domain:

$$
\underline{\underline{\sigma}} = \begin{pmatrix}
-\rho g y & -\cot^2\beta \, \rho g x \\
-\cot^2\beta \, \rho g x & (-2\cot^3\beta \, x + \cot^2\beta \, y) \rho g
\end{pmatrix}
$$

### Special case $\beta = 45^\circ$

$$
\sigma_{xx} = -\rho g y
\qquad
\sigma_{yy} = (-2x + y) g
\qquad
\sigma_{xy} = \rho g x
$$

Draw Mohr's circles for both points.

![The two points: one on the inclined edge at (x, x), one at the bottom corner (0, H)](assets/2026-11-27-lecture-6-airy-stress-function-2d/special-case-points.png)

At $\{0, H\}$:

$$
\begin{pmatrix} -\rho g H & 0 \\ 0 & \rho H g \end{pmatrix}
$$

![Mohr's circle at the bottom corner](assets/2026-11-27-lecture-6-airy-stress-function-2d/mohr-circle-base.png)

At $\{x, x\}$:

$$
\begin{pmatrix} -\rho g x & \rho g x \\ \rho g x & -3\rho x g \end{pmatrix}
$$

![Mohr's circle on the inclined edge](assets/2026-11-27-lecture-6-airy-stress-function-2d/mohr-circle-slope.png)
