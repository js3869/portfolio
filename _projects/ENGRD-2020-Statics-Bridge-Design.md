---
layout: project
title: ENGRD-2020-Statics-Bridge-Design
description: Bridge Design given parameters

featured: True
image: assets/images/m-bridge.png
imagealt: M bridge
---

<script>
  window.MathJax = { tex: { inlineMath: [['$', '$'], ['\\(', '\\)']], displayMath: [['$$', '$$']] } };
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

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

## 6. Deflection analysis
 
To check the deflection at midspan, the $15\ \text{kip}$ distributed load is removed and a single **virtual load of $1\ \text{kip}$** is applied downward at joint $E$. The force in each member caused by this virtual load is called $n$.
 
### Setup
 
By symmetry the reactions are equal:
 
$$R_A = R_D = \frac{1\ \text{kip}}{2} = 0.5\ \text{kip}$$
 
Member directions use the $2\ \text{m}$ rise and $3\ \text{m}$ run, with $\sqrt{2^2+3^2} = \sqrt{13}$:
 
$$\sin\theta = \frac{2}{\sqrt{13}} = 0.5547 \qquad \cos\theta = \frac{3}{\sqrt{13}} = 0.8321$$
 
<img width="1368" height="770" alt="Screenshot 2026-12-08 at 11 21 34 PM" src="https://github.com/user-attachments/assets/74927fe0-0c73-4373-8223-8ba691c4648a" />

 
### Joint $A$
 
$$\sum F_y = 0:\quad 0.5 + n_{AB}\left(\frac{2}{\sqrt{13}}\right) = 0 \quad\Rightarrow\quad n_{AB} = -\frac{0.5\sqrt{13}}{2} = -0.901$$
 
$$\sum F_x = 0:\quad n_{AE} + n_{AB}\left(\frac{3}{\sqrt{13}}\right) = 0 \quad\Rightarrow\quad n_{AE} = -(-0.901)(0.8321) = +0.75$$
 
### Joint $B$
 
 
$$\sum F_y = 0:\quad -n_{AB}\left(\frac{2}{\sqrt{13}}\right) - n_{BE}\left(\frac{2}{\sqrt{13}}\right) = 0 \quad\Rightarrow\quad n_{BE} = -n_{AB} = +0.901$$
 
$$\sum F_x = 0:\quad -n_{AB}\left(\frac{3}{\sqrt{13}}\right) + n_{BE}\left(\frac{3}{\sqrt{13}}\right) + n_{BC} = 0$$
 
$$n_{BC} = (n_{AB} - n_{BE})\left(\frac{3}{\sqrt{13}}\right) = (-0.901 - 0.901)(0.8321) = -1.5$$
 
### Joint $E$
 
 
$$\sum F_y = 0:\quad n_{BE}\left(\frac{2}{\sqrt{13}}\right) + n_{CE}\left(\frac{2}{\sqrt{13}}\right) - 1 = 0$$
 
$$n_{CE} = \frac{1}{0.5547} - 0.901 = 1.803 - 0.901 = +0.901$$
 
$$\sum F_x = 0:\quad -n_{AE} - n_{BE}\left(\frac{3}{\sqrt{13}}\right) + n_{CE}\left(\frac{3}{\sqrt{13}}\right) + n_{ED} = 0$$
 
$$n_{ED} = 0.75 + (0.901)(0.8321) - (0.901)(0.8321) = +0.75$$
 
### Joint $C$
 

$$\sum F_y = 0:\quad -n_{CE}\left(\frac{2}{\sqrt{13}}\right) - n_{CD}\left(\frac{2}{\sqrt{13}}\right) = 0 \quad\Rightarrow\quad n_{CD} = -n_{CE} = -0.901$$
 
 
### Converting $n$ to newtons
 
The virtual load is $1\ \text{kip} = 4448.22\ \text{N}$, so $n$ in newtons is $n \times 4448.22$:
 
$$n_{AE} = n_{ED} = 0.75 \times 4448.22 = 3{,}336\ \text{N}$$
 
$$n_{AB} = n_{CD} = -0.9014 \times 4448.22 = -4{,}010\ \text{N}$$
 
$$n_{BC} = -1.5 \times 4448.22 = -6{,}672\ \text{N}$$
 
$$n_{BE} = n_{CE} = 0.9014 \times 4448.22 = 4{,}010\ \text{N}$$
 
## Deflection at $E$: $\dfrac{F\,n\,L}{A\,E}$ for Each Member
 
The vertical deflection at $E$ is the sum of the contribution of every member:
 
$$\delta_E = \sum \frac{F\,n\,L}{A\,E}$$
 
Here $F$ is the real member force from the $15\ \text{kip}$ load (in N), $n$ is the unitless member force from the $1\ \text{kip}$ virtual load at $E$, and $L$ is the member length.
 
### Axial stiffness
 
All members have $r = 40\ \text{mm}$ and $E = 200\ \text{GPa}$:
 
$$A = \pi r^2 = \pi (0.04)^2 = 5.027\times10^{-3}\ \text{m}^2$$
 
$$AE = (5.027\times10^{-3})(200\times10^9) = 1.005\times10^{9}\ \text{N}$$
 
 
### Calculation for each member
 
**Member $AE$:**
 
$$\frac{F\,n\,L}{AE} = \frac{(25{,}021)(0.75)(6)}{1.005\times10^{9}} = \frac{112{,}594}{1.005\times10^{9}} = 1.120\times10^{-4}\ \text{m}$$
 
**Member $AB$:**
 
$$\frac{F\,n\,L}{AE} = \frac{(-30{,}066)(-0.901)(3.606)}{1.005\times10^{9}} = \frac{97{,}714}{1.005\times10^{9}} = 9.72\times10^{-5}\ \text{m}$$
 
**Member $BC$:**
 
$$\frac{F\,n\,L}{AE} = \frac{(-50{,}043)(-1.5)(6)}{1.005\times10^{9}} = \frac{450{,}387}{1.005\times10^{9}} = 4.480\times10^{-4}\ \text{m}$$
 
**Member $BE$:**
 
$$\frac{F\,n\,L}{AE} = \frac{(30{,}066)(0.901)(3.606)}{1.005\times10^{9}} = \frac{97{,}714}{1.005\times10^{9}} = 9.72\times10^{-5}\ \text{m}$$
 
**Member $CE$:**
 
$$\frac{F\,n\,L}{AE} = \frac{(30{,}066)(0.901)(3.606)}{1.005\times10^{9}} = \frac{97{,}714}{1.005\times10^{9}} = 9.72\times10^{-5}\ \text{m}$$
 
**Member $CD$:**
 
$$\frac{F\,n\,L}{AE} = \frac{(-30{,}066)(-0.901)(3.606)}{1.005\times10^{9}} = \frac{97{,}714}{1.005\times10^{9}} = 9.72\times10^{-5}\ \text{m}$$
 
**Member $ED$:**
 
$$\frac{F\,n\,L}{AE} = \frac{(25{,}021)(0.75)(6)}{1.005\times10^{9}} = \frac{112{,}594}{1.005\times10^{9}} = 1.120\times10^{-4}\ \text{m}$$
 

### Member force summary with $n$ and $\dfrac{F\,n\,L}{AE}$
 
| Member | Type | Force (kip) | Force (N) | $n$ (kip) | $n$ (N) | $L$ (m) | $\dfrac{F\,n\,L}{AE}$ (m) | $\dfrac{F\,n\,L}{AE}$ (mm) |
|---|---|---|---|---|---|---|---|---|
| $AE$ | $T$ | $5.624$ | $25{,}021$ | $+0.75$ | $+3{,}336$ | $6$ | $1.120\times10^{-4}$ | $0.1120$ |
| $AB$ | $C$ | $6.76$ | $30{,}066$ | $-0.901$ | $-4{,}010$ | $3.606$ | $9.72\times10^{-5}$ | $0.0972$ |
| $BC$ | $C$ | $11.25$ | $50{,}043$ | $-1.5$ | $-6{,}672$ | $6$ | $4.480\times10^{-4}$ | $0.4480$ |
| $BE$ | $T$ | $6.76$ | $30{,}066$ | $+0.901$ | $+4{,}010$ | $3.606$ | $9.72\times10^{-5}$ | $0.0972$ |
| $CE$ | $T$ | $6.76$ | $30{,}066$ | $+0.901$ | $+4{,}010$ | $3.606$ | $9.72\times10^{-5}$ | $0.0972$ |
| $CD$ | $C$ | $6.76$ | $30{,}066$ | $-0.901$ | $-4{,}010$ | $3.606$ | $9.72\times10^{-5}$ | $0.0972$ |
| $ED$ | $T$ | $5.624$ | $25{,}021$ | $+0.75$ | $+3{,}336$ | $6$ | $1.120\times10^{-4}$ | $0.1120$ |
| | | | | | | **Sum** | $1.061\times10^{-3}$ | $1.061$ |
 
### Sum
 
$$\delta_E = \sum \frac{F\,n\,L}{AE} = 2(1.120\times10^{-4}) + 4(9.72\times10^{-5}) + 4.480\times10^{-4}$$
 
$$\delta_E = 2.240\times10^{-4} + 3.888\times10^{-4} + 4.480\times10^{-4} = 1.061\times10^{-3}\ \text{m} = 1.06\ \text{mm}$$
 
The truss meets the deflection requirement with a large margin so nothing needs to be changed from the original design
 
## 7. Result

  <img width="900" height="444" alt="Screenshot 2026-12-08 at 4 20 59 PM" src="https://github.com/user-attachments/assets/f876c346-7dd8-4dcd-afee-1dee57716cf6" />

Final Bridge design is the same as the prototype with a determined radius of 40mm
  
Buckling governs over yielding, so the radius from the buckling analysis is used for every member:
 
$$\boxed{r = 40\ \text{mm}}$$
 
The lowest factor of safety in the truss is $\text{FOS} = 2.20$, in compression member $BC$.

The truss experiences a deflection of 1.06mm which is below the maximum 25mm deflection. 

All calculations on this was done one one side of the two truss bridge. Since they are symmetric, all calculations would be the same on the other side for a total load of 30 Kips.
 
## 7. AI usage: 
Ai used solely to turn handwritten work in latex format for github. Then manually checked and edited

<img width="567" height="700" alt="Screenshot 2026-12-08 at 5 10 30 PM" src="https://github.com/user-attachments/assets/018ad2f6-2c0c-477a-b1c9-468d5287b678" />

<img width="737" height="626" alt="Screenshot 2026-12-09 at 12 19 59 AM" src="https://github.com/user-attachments/assets/680b2210-3a3f-498a-a596-8d21dc68671b" />

