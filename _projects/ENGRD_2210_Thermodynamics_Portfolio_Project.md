---
layout: project
title: ENGRD 2210 Thermodynamics Portfolio Project
description: A redesigned system automobile air-conditioning system to use R-1234yf instead of R-134a,

featured: True  # change to true to always show this project on your home page
image: /assets/images/function-graph.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

# Part A
Evaporator pressure at 5 ◦C = 3.73 bar = 373 KPa


Condenser pressure at 50 ◦C = 13.02 bar = 1302 KPa


Compressor pressure ratio = 13.02/3.73 = 3.49 KPa



# Part B 

**State 1** 

$h_{1}$ = 366.52 kJ/kg 
$s_{1}$ = 1.5987 kJ/kg·K 
$v_{1}$ = 0.0482 m³/kg 

**State 3**

$h_{3}$ = 269.85 kJ/kg 

**State 4**

h = $h_{f}$ + x($h_{g}$ - $h_{f}$)

x = $$\frac{s - s_f}{s_g - s_f}$$

x = $$\frac{269.85 - 206.51}{366.52 - 206.51 }$$

x = 0.396

**State 2s**

$s_{2s}$ = $s_{1}$ = 1.5987kJ/kg·K 

$x_{2s}$ = $$\frac{s_{2s} - s_f}{s_g - s_f}$$ = $$\frac{ 1.5987 - 1.2312}{1.6092-1.2312}$$ = 0.972

$h_{2s}$ = $h_{f}$ + $x_{2s}$($h_{g}$ - $h_{f}$) = 269.85 + 0.972(391.98 -269.85) = 388.5875 kJ/kg 

**State 2**

$n_{c}$  = $$\frac{h_{2s} - h_1}{h_2 - h_1}$$

$h_{2}$ = $$\frac{h_{2s} - h_1}{n_c}$$ + $h_{1}$ =  $$\frac{388.5875 - 366.52}{0.75}$$ + 366.52 = 398.94 kJ/kg

# Part C 

**Refrigeration effect**

$q_e = h_1 - h_4 = h_1 - h_3$ = 366.52 - 269.85 = 96.67 kJ/kg

**Refrigerant mass flow rate**

mass flow rate = $$\frac{Q_e}{q_e}$$ = 6.5/96.67 = 0.067 kg/s

**Compressor power**

$$\dot{W}_c = \dot{m}(h_2 - h_1) = 0.067(398.94 - 366.52)$$ = 2.18 kW

Cooling COP

$${COP}_R = \frac{\dot{Q}_e}{\dot{W}_c}$$ = 6.5/2.18 = 2.98


Condenser heat-rejection rate

$$\dot{Q}_c = \dot{Q}_e + \dot{W}_c$$ = 6.50 + 2.18 = 8.68 kW

Compressor inlet volumetric flow rate 

$$\dot{V}_1 = \dot{m}\,v_1$$ = (0.067)(0.0482) = 0.003229 m³/kg 

# part D 

**1. Mass flow rate change**

$\frac{\dot{m} - \dot{m}\_{134a}}{\dot{m}\_{134a}} \times 100$ = (0.067 - 0.05031)/0.05031 × 100 = 33.2%

The new R-1234yf system has a 33.2% increase in mass flow rate

**2. Compressor inlet volumetric flow rate change**

$\frac{\dot{V}\_1 - \dot{V}\_{1,134a}}{\dot{V}\_{1,134a}} \times 100$ = (0.003229 - 0.002830)/0.002830 × 100 = 14.1%

The new R-1234yf system has a 14.1% increase in compressor inlet volumetric flow rate

**3. Compressor displacement change**

$\frac{V\_d}{V\_{d,134a}} = \frac{\dot{V}\_1}{\dot{V}\_{1,134a}}$ = 0.003229/0.002830 = 1.141

The new R-1234yf system needs a compressor with 14.1% more displacement

**4. Compressor power change**

$\frac{\dot{W}\_c - \dot{W}\_{c,134a}}{\dot{W}\_{c,134a}} \times 100$ = (2.18 - 1.79)/1.79 × 100 = 21.8%

The new R-1234yf system has a 21.8% increase in compressor power

**5. Cooling COP change**

$\frac{\text{COP}\_R - \text{COP}\_{R,134a}}{\text{COP}\_{R,134a}} \times 100$ = (2.98 - 3.63)/3.63 × 100 = -17.9%

The new R-1234yf system has a 17.9% decrease in cooling COP

**6. Condenser heat-rejection rate change**

$\frac{\dot{Q}\_c - \dot{Q}\_{c,134a}}{\dot{Q}\_{c,134a}} \times 100$ = (8.68 - 8.29)/8.29 × 100 = 4.7%

The new R-1234yf system has a 4.7% increase in condenser heat-rejection rate

**7. pressure change**

$\frac{P\_1 - P\_{1,134a}}{P\_{1,134a}} \times 100$ = (3.731 - 3.626)/3.626 × 100 = 2.9%

The new R-1234yf system has a 2.9% increase in evaporator pressure

$\frac{P\_2 - P\_{2,134a}}{P\_{2,134a}} \times 100$ = (13.023 - 13.189)/13.189 × 100 = -1.3%

The new R-1234yf system has a 1.3% decrease in condenser pressure

8. R-1234yf has a 96.67 kJ/kg refrigeration effect compared tot eh original 129.20 kJ/kg. This means a higher mass flow rate and compressor inlet volume flow are needed to do the same amount of cooling.

# Tables
**R-1234yf state table**

| State | Description | P (bar) | T (°C) | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
|---|---|---|---|---|---|---|
| 1 | Saturated vapor | 3.73 | 5 | 366.52 | 1.5987 | 0.0482 |
| 2s | Wet mixture, x = 0.972 | 13.02 | 50 | 388.59 | 1.5987 | - |
| 2 | Superheated vapor | 13.02 | 55.5 | 398.94 | - | - |
| 3 | Saturated liquid | 13.02 | 50 | 269.85 | - | - |
| 4 | Two-phase mixture, x = 0.396 | 3.73 | 5 | 269.85 | - | - |


**R-134a vs R-1234yf comparison**

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar abs) | 3.626 | 3.73 | +2.9% |
| Condenser pressure (bar abs) | 13.189 | 13.02 | -1.3% |
| Pressure ratio | 3.64 | 3.49 | -4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -25.2% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.067 | +33.2% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 398.94 | not comparable* |
| Compressor power (kW) | 1.79 | 2.18 | +21.8% |
| Cooling COP | 3.63 | 2.98 | -17.9% |
| Condenser heat rejection (kW) | 8.29 | 8.68 | +4.7% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.62 | +14.1% |

