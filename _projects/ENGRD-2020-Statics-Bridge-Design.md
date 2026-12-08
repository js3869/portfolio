<img width="900" height="444" alt="Screenshot 2026-12-08 at 4 20 59 PM" src="https://github.com/user-attachments/assets/d4353db2-732c-4347-9809-2d2521909b99" />
---
layout: project
title: ENGRD-2020-Statics-Bridge-Design
description: Bridge Design given parameters
---

# Truss Design Analysis
 
## 1. Requirements
 
| Parameter | Value |
|---|---|
| Span, $L$ | $12\ \text{m}$ |
| Height, $h$ | $2\ \text{m}$ |
| Width, $w$ | $2\ \text{m}$ |
| Factor of safety |  2 |
| Vertical load, $P$ | $30\ \text{kN}$ |
| Max vertical deflection, $y_{max}$ | $0.025\ \text{m}$ |
 
The factor of safety is defined against buckling:
 
$$\text{FOS} = 2 = \frac{P_{cr}}{P_{axial}}$$
 
where $P_{axial}$ is found in relation to the vertical load $P = 30\ \text{kN}$.
 
**Deflection criteria.** The maximum deflection satisfies $y_{max} = 0.025\ \text{m}$, found from either
 
$$EI\,y'' = M(x) \quad (y' = 0 \text{ at the maximum}) \qquad \text{or} \qquad 0.025 = \frac{FL}{AE}$$
 
## 2. Buckling Setup
 
Euler's critical load and the resulting required second moment of area:
 
$$P_{cr} = \frac{\pi^2 E I}{L^2}$$
 
$$\text{FOS} = 2 = \frac{P_{cr}}{F} = \frac{\pi^2 E I}{F L^2} \quad\Longrightarrow\quad I = \frac{2 F L^2}{\pi^2 E}$$
 
### Member lengths
 
The truss uses two member lengths:
 
$$6\ \text{m} \qquad \text{and} \qquad \sqrt{3^2 + 2^2} = 3.6\ \text{m}$$
 
### Material: structural steel
 
| Density | Yield tension, $\sigma_y$ | Yield shear, $\tau_y$ | $E$ | $G$ |
|---|---|---|---|---|
| $7860\ \text{kg/m}^3$ | $250\ \text{MPa}$ | $145\ \text{MPa}$ | $200\ \text{GPa}$ ($29\times10^6\ \text{psi}$) | $77\ \text{GPa}$ |
 
### Prototype
 <img width="900" height="444" alt="Screenshot 2026-12-08 at 4 20 59 PM" src="https://github.com/user-attachments/assets/cf4e2a5f-7233-40d1-bcb2-7e04c21e53c3" />

The prototype is doubled on the other side to form **two trusses**.
 
Joints are labelled $A$–$E$: supports at $A$ and $D$, bottom-chord joint $E$ at midspan, top-chord joints $B$ and $C$. The bottom chord spans $12\ \text{m}$ ($6\ \text{m}$ each side of $E$), the top chord $BC$ is $6\ \text{m}$ with $3\ \text{m}$ overhangs in plan, and the truss height is $2\ \text{m}$.
 
## 3. Loading and Bending Check
 
Each truss carries half the load, i.e. $15$ over the $12\ \text{m}$ span, giving a distributed load
 
$$w = \frac{15}{12\ \text{m}} = 1.25 \ \text{per m}$$
 
with reactions of $7.5$ at each end. Taking a cut at distance $x$ from $A$:
 
$$\sum M_{cut} = -7.5x + wx\left(\frac{x}{2}\right) + M(x) = 0$$
 
$$M(x) = 7.5x - \frac{wx^2}{2}$$
 
Maximum moment occurs where $\dfrac{dM}{dx} = 0$:
 
$$\frac{dM}{dx} = 7.5 - 1.25x = 0 \quad\Longrightarrow\quad x = \frac{7.5}{1.25} = 6\ \text{m}$$
 
$$M_{max} = 7.5(6) - \frac{1.25(6)^2}{2} = 22.5$$
 
## 4. Method of Joints
 
The distributed load is lumped into joint loads: $3.75$ at $A$, $7.5$ at $E$, $3.75$ at $D$ (as drawn in the free-body diagram), with reactions of $7.5$ at $A$ and $D$. Diagonal members have direction cosines based on the $2\ \text{m}$ rise and $3\ \text{m}$ run, with $\sqrt{2^2+3^2} = \sqrt{13}$.
 
### Joint $A$
 
$$\sum F_y:\quad 7.5 - 3.75 + AB\left(\frac{2}{\sqrt{2^2+3^2}}\right) = 0 \quad\Rightarrow\quad AB = -6.76$$
 
$$\sum F_x:\quad AE + AB\left(\frac{3}{\sqrt{2^2+3^2}}\right) = 0 \quad\Rightarrow\quad AE = 5.624$$
 
### Joint $B$
 
$$\sum F_y:\quad BE + AB\left(\frac{2}{\sqrt{2^2+3^2}}\right) = 0 \quad\Rightarrow\quad BE = 6.76$$
 
$$\sum F_x:\quad -AB\left(\frac{3}{\sqrt{2^2+3^2}}\right) + BC + BE\left(\frac{3}{\sqrt{2^2+3^2}}\right) = 0 \quad\Rightarrow\quad BC = -11.25$$
 
### Joint $E$
 
$$BE\left(\frac{2}{\sqrt{2^2+3^2}}\right) + CE\left(\frac{2}{\sqrt{2^2+3^2}}\right) = 7.5 \quad\Rightarrow\quad CE = 6.76$$
 
### Joint $C$
 
$$7.5 + CD\left(\frac{2}{\sqrt{2^2+3^2}}\right) = 3.75 \quad\Rightarrow\quad CD = -6.76$$
 
### Joint $D$
 
$$ED + CD\left(\frac{3}{\sqrt{2^2+3^2}}\right) = 0 \quad\Rightarrow\quad ED = 5.625$$
 
### Member force summary
 
($T$ = tension, $C$ = compression)
 
| Member | Type | Force (kip) | Force (N) |
|---|---|---|---|
| $AE$ | $T$ | $5.624$ | $25{,}021$ |
| $AB$ | $C$ | $6.76$ | $30{,}066$ |
| $BC$ | $C$ | $11.25$ | $50{,}043$ |
| $BE$ | $T$ | $6.76$ | $30{,}066$ |
| $CE$ | $T$ | $6.76$ | $30{,}066$ |
| $CD$ | $C$ | $6.76$ | $30{,}066$ |
| $ED$ | $T$ | $5.624$ | $25{,}021$ |
 
## 5. Buckling Analysis (Members in Compression)
 
For a solid circular member of radius $r$, $I = \dfrac{\pi}{4} r^4$, so
 
$$\text{FOS} = \frac{P_{cr}}{P_{axial}} = \frac{\pi^2 E I}{L^2\,P_{axial}} = \frac{\dfrac{\pi^3 E r^4}{4L^2}}{P_{axial}}$$
 
Member $BC$ governs because it carries the highest compressive axial load ($P_{axial} = 50{,}043\ \text{N}$):
 
$$\text{FOS} = 2 = \frac{\dfrac{\pi^3 E r^4}{4L^2}}{BC}
\quad\Longrightarrow\quad
r = \left(\frac{2\,(BC)\,(4L^2)}{\pi^3 E}\right)^{1/4} = 39\ \text{mm}$$
 
Using $L = 6\ \text{m}$ and $E = 200\ \text{GPa}$, this rounds up to $r = 40\ \text{mm}$ "just in case". Check:
 
$$\text{FOS} = \frac{\pi^2\,(200\times10^9)\left(\dfrac{\pi}{4}(0.04)^4\right)}{4L^2}\Bigg/ P_{axial}$$
 
## 6. Fracture (Yield) Analysis
 
$$\text{FOS} = \frac{\sigma_y}{\sigma} = \frac{\sigma_y}{\dfrac{P}{\pi r^2}}, \qquad \sigma_y = 250\ \text{MPa (steel)}$$
 
Members $BE$, $CE$, $AB$, and $CD$ carry $P = 6.76\ \text{kip} = 30{,}066\ \text{N}$, so they set the required radius:
 
$$2 = \frac{250\times10^6}{\dfrac{30{,}066}{\pi r^2}}
\quad\Longrightarrow\quad
r = \sqrt{\frac{2\,(30{,}066)}{\pi\,(250\times10^6)}} = 8.75\ \text{mm}$$
 
## 7. Result
 
Buckling governs over yielding, so the larger radius from the buckling analysis is used:
 
$$\boxed{r = 40\ \text{mm}}$$
 
