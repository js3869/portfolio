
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
 
### Member lengths
 
The truss uses two member lengths:
 
$$6\ \text{m} \qquad \text{and} \qquad \sqrt{3^2 + 2^2} = 3.6\ \text{m}$$
 
### Material: structural steel
 
| Density | Yield tension, $\sigma_y$ | $E$ |
|---|---|---|
| $7860\ \text{kg/m}^3$ | $250\ \text{MPa}$ | $200\ \text{GPa}$ ($29\times10^6\ \text{psi}$) |
 
### Prototype
 <img width="900" height="444" alt="Screenshot 2026-12-08 at 4 20 59 PM" src="https://github.com/user-attachments/assets/cf4e2a5f-7233-40d1-bcb2-7e04c21e53c3" />

The prototype is doubled on the other side to form **two trusses** so each truss takes on 15kip load.
 
Joints are labelled $A$–$E$: supports at $A$ and $D$. The bottom chord spans $12\ \text{m}$ ($6\ \text{m}$ each side of $E$), the top chord $BC$ is $6\ \text{m}$ and the truss height is $2\ \text{m}$.
 
 
## 2. Method of Joints
 <img width="1026" height="479" alt="Screenshot 2026-12-08 at 5 00 59 PM" src="https://github.com/user-attachments/assets/0d1d19bb-fe11-455c-8381-509f1e952409" />

The distributed load is lumped into joint loads: $3.75$ at $A$, $7.5$ at $E$, $3.75$ at $D$ , with reactions of $7.5$ at $A$ and $D$. Diagonal members have direction cosines based on the $2\ \text{m}$ rise and $3\ \text{m}$ run, with $\sqrt{2^2+3^2} = \sqrt{13}$.
 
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
 
## 3. Buckling Analysis (Members in Compression)
 
For a solid circular member of radius $r$, $I = \dfrac{\pi}{4} r^4$, so
 
$$\text{FOS} = \frac{P_{cr}}{P_{axial}} = \frac{\pi^2 E I}{L^2\,P_{axial}} = \frac{\dfrac{\pi^3 E r^4}{4L^2}}{P_{axial}}$$
 
### Sizing the radius
 
Member $BC$ governs because it carries the highest compressive axial load ($P_{axial} = 50{,}043\ \text{N}$):
 
$$\text{FOS} = 2 = \frac{\dfrac{\pi^3 E r^4}{4L^2}}{BC}
\quad\Longrightarrow\quad
r = \left(\frac{2\,(BC)\,(4L^2)}{\pi^3 E}\right)^{1/4} = 39\ \text{mm}$$
 
Using $L = 6\ \text{m}$ and $E = 200\ \text{GPa}$, this rounds up to $r = 40\ \text{mm}$ "just in case".
 
### FOS for each compression member with $r = 40\ \text{mm}$
 
With $r = 0.04\ \text{m}$ and $E = 200\ \text{GPa}$:
 
$$I = \frac{\pi}{4}(0.04)^4 = 2.011\times10^{-6}\ \text{m}^4$$
 
$$\text{FOS} = \frac{\pi^2 (200\times10^9)(2.011\times10^{-6})}{L^2\,P_{axial}} = \frac{3.969\times10^{6}}{L^2\,P_{axial}}$$

Worked calculation for each member:
 
**Member $AB$:**
 
$$P_{cr} = \frac{\pi^2 (200\times10^9)(2.011\times10^{-6})}{(3.606)^2} = 305{,}293\ \text{N}
\qquad
\text{FOS} = \frac{305{,}293}{30{,}066} = 10.15$$
 
**Member $BC$:**
 
$$P_{cr} = \frac{\pi^2 (200\times10^9)(2.011\times10^{-6})}{6^2} = 110{,}245\ \text{N}
\qquad
\text{FOS} = \frac{110{,}245}{50{,}043} = 2.20$$
 
**Member $CD$:**
 
$$P_{cr} = \frac{\pi^2 (200\times10^9)(2.011\times10^{-6})}{(3.606)^2} = 305{,}293\ \text{N}
\qquad
\text{FOS} = \frac{305{,}293}{30{,}066} = 10.15$$
 
All three members exceed the required $\text{FOS} = 2$, and $BC$ is the critical one.

 
| Member | $L$ (m) | $P_{axial}$ (N) | $P_{cr}$ (N) | FOS |
|---|---|---|---|---|
| $AB$ | $\sqrt{13} = 3.606$ | $30{,}066$ | $305{,}293$ | $10.15$ |
| $BC$ | $6$ | $50{,}043$ | $110{,}245$ | $2.20$ |
| $CD$ | $\sqrt{13} = 3.606$ | $30{,}066$ | $305{,}293$ | $10.15$ |
 

 
## 4. Fracture (Yield) Analysis (Members in Tension)
 
$$\text{FOS} = \frac{\sigma_y}{\sigma} = \frac{\sigma_y}{\dfrac{P}{\pi r^2}}, \qquad \sigma_y = 250\ \text{MPa (steel)}$$
 
### Sizing the radius
 
Members $BE$ and $CE$ carry the highest tensile load ($P = 6.76\ \text{kip} = 30{,}066\ \text{N}$), so they set the required radius:
 
$$2 = \frac{250\times10^6}{\dfrac{30{,}066}{\pi r^2}}
\quad\Longrightarrow\quad
r = \sqrt{\frac{2\,(30{,}066)}{\pi\,(250\times10^6)}} = 8.75\ \text{mm}$$
 
### FOS for each tension member with $r = 40\ \text{mm}$
 
Cross-sectional area:
 
$$A = \pi r^2 = \pi (0.04)^2 = 5.027\times10^{-3}\ \text{m}^2$$

Worked calculation for each member:
 
**Member $AE$:**
 
$$\sigma = \frac{25{,}021}{5.027\times10^{-3}} = 4.98\ \text{MPa}
\qquad
\text{FOS} = \frac{250}{4.98} = 50.2$$
 
**Member $BE$:**
 
$$\sigma = \frac{30{,}066}{5.027\times10^{-3}} = 5.98\ \text{MPa}
\qquad
\text{FOS} = \frac{250}{5.98} = 41.8$$
 
**Member $CE$:**
 
$$\sigma = \frac{30{,}066}{5.027\times10^{-3}} = 5.98\ \text{MPa}
\qquad
\text{FOS} = \frac{250}{5.98} = 41.8$$
 
**Member $ED$:**
 
$$\sigma = \frac{25{,}021}{5.027\times10^{-3}} = 4.98\ \text{MPa}
\qquad
\text{FOS} = \frac{250}{4.98} = 50.2$$
 
All tension members are far above the required $\text{FOS} = 2$.
 
| Member | $P$ (N) | $\sigma = P/A$ (MPa) | FOS $= \sigma_y/\sigma$ |
|---|---|---|---|
| $AE$ | $25{,}021$ | $4.98$ | $50.2$ |
| $BE$ | $30{,}066$ | $5.98$ | $41.8$ |
| $CE$ | $30{,}066$ | $5.98$ | $41.8$ |
| $ED$ | $25{,}021$ | $4.98$ | $50.2$ |

## 5. Loading and Bending Check
 
Each truss carries half the load, i.e. $15$ over the $12\ \text{m}$ span, giving a distributed load
 
$$w = \frac{15}{12\ \text{m}} = 1.25 \ \text{per m}$$
 
with reactions of $7.5$ at each end. Taking a cut at distance $x$ from $A$:
 
$$\sum M_{cut} = -7.5x + wx\left(\frac{x}{2}\right) + M(x) = 0$$
 
$$M(x) = 7.5x - \frac{wx^2}{2}$$
 
Maximum moment occurs where $\dfrac{dM}{dx} = 0$:
 
$$\frac{dM}{dx} = 7.5 - 1.25x = 0 \quad\Longrightarrow\quad x = \frac{7.5}{1.25} = 6\ \text{m}$$
 
$$M_{max} = 7.5(6) - \frac{1.25(6)^2}{2} = 22.5$$
 
## 6. Result

  <img width="900" height="444" alt="Screenshot 2026-12-08 at 4 20 59 PM" src="https://github.com/user-attachments/assets/f876c346-7dd8-4dcd-afee-1dee57716cf6" />

Final Bridge design is the same as the prototype with a determined radius of 40mm
  
Buckling governs over yielding, so the radius from the buckling analysis is used for every member:
 
$$\boxed{r = 40\ \text{mm}}$$
 
The lowest factor of safety in the truss is $\text{FOS} = 2.20$, in compression member $BC$.
 
## 7. AI usage: 
Ai used solely to turn handwritten work in latex format for github. Then manually checked and edited

<img width="567" height="700" alt="Screenshot 2026-12-08 at 5 10 30 PM" src="https://github.com/user-attachments/assets/0fad8b44-5670-4329-b7c8-cc9b6aa090f6" />

