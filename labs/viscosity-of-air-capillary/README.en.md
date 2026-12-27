# viscosity-of-air-capillary

> 🌐 Русская версия: [README.md](./README.md)

- **Domain:** `physics`
- **Category:** `standard_lab`
- **Section:** `labs/viscosity-of-air-capillary/`
- **Status:** title page and metadata stripped; calculations and sources preserved.

## Problem Statement
Verification of the applicability of the ideal gas laminar flow law in a capillary for air and determination of its dynamic viscosity coefficient at room temperature.

## Methods & Working Formulas
- Newton's law of viscous friction: $F_x = -\eta \frac{dV_x}{dy} \Delta S$
- Poiseuille formula for a compressible gas: $\frac{dV}{dt} = -\frac{\pi R^4}{8\eta} \frac{dP}{dx}$
- Transition to mass gas flow: $\frac{dm}{dt} = \frac{\rho dV}{dt} = -\frac{\pi R^4 \rho}{8\eta} \frac{dP}{dx}$
- Mendeleev--Clapeyron equation and density: $PV = \frac{m}{M} R_{\text{u}} T, \rho = \frac{PM}{R_{\text{u}} T}$
- Steady flow condition and constant K: $\frac{dP}{dx} = \frac{K}{P}, \frac{1}{2}(P_a^2 - P_c^2) = KL$
- Differential equation of pressure change in the vessel: $\frac{dP_c}{dt} = -\alpha (P_c^2 - P_a^2), \alpha = \frac{\pi R^4}{16\eta V_c L}$
- Integration of the pressure equation: $\frac{1}{2P_a} \left[\ln\left(\frac{P_c - P_a}{P_c + P_a}\right) - \ln\left(\frac{P_{c0} - P_a}{P_{c0} + P_a}\right)\right] = -\alpha t$
- Linearized variable and straight line equation: $X = \ln\left(\frac{P_c - P_a}{P_c + P_a}\right) = \ln\left(\frac{\Delta P}{\Delta P + 2P_a}\right), X = X_0 - C t, C = 2P_a \alpha$
- Working formula for viscosity and vessel volume: $\eta = \frac{\pi R^4 P_a}{8 V_c L C}, V_c = \frac{1}{4}\pi D_c^2 H_c$
- Weighted average formulas: $\langle C \rangle = \frac{w_1 C_1 + w_2 C_2 + w_3 C_3}{w_1 + w_2 + w_3}, \Delta\langle C \rangle = \frac{1}{\sqrt{w_1 + w_2 + w_3}}, w_i = \frac{1}{(\Delta C_i)^2}$

## Derivations & Theory
- Least squares approximation parameter estimation: $C = \frac{\sum t_i \sum X_i - n \sum t_i X_i}{n \sum t_i^2 - (\sum t_i)^2}, X_0 = \frac{\sum X_i + C \sum t_i}{n}$
- Random error calculation of coefficient C: $\Delta C_{\text{rand}} = t_{0.95, 14} S_0 \sqrt{\frac{n}{D}}, S_0 = \sqrt{\frac{\sum (X_i - X_0 + C t_i)^2}{n - 2}}, D = n \sum t_i^2 - (\sum t_i)^2$
- Instrumental error by error propagation method: $\Delta C_{\text{instr}} = \sqrt{\sum_{i=1}^{n} \left(\frac{\partial C}{\partial X_i} \delta X_i\right)^2 + \sum_{i=1}^{n} \left(\frac{\partial C}{\partial t_i} \delta t\right)^2}$
- Total error of coefficient C: $\Delta C = \sqrt{\Delta C_{\text{rand}}^2 + \Delta C_{\text{instr}}^2}$
- Cylindrical vessel volume error: $\frac{\Delta V_c}{V_c} = \sqrt{\left(\frac{2\Delta D_c}{D_c}\right)^2 + \left(\frac{\Delta H_c}{H_c}\right)^2}$
- Relative error of the viscosity coefficient: $\frac{\Delta\eta}{\eta} = \sqrt{\left(\frac{4\Delta R}{R}\right)^2 + \left(\frac{\Delta P_a}{P_a}\right)^2 + \left(\frac{\Delta V_c}{V_c}\right)^2 + \left(\frac{\Delta L}{L}\right)^2 + \left(\frac{\Delta\langle C\rangle}{\langle C\rangle}\right)^2}$

## Calculations & Uncertainties
- Example of calculating X for the first point of the first series: $X_1 = \ln\left(\frac{13.4}{13.4 + 2 \cdot 101.7}\right) = \ln\left(\frac{13.4}{216.8}\right) = \ln(0.061808) = -2.784$
- Calculation of cylindrical vessel volume: $V_c = \frac{\pi \cdot (0.0930)^2 \cdot 0.2390}{4} = 1.6235 \cdot 10^{-3} \text{ m}^3$
- Calculation of absolute volume error: $\Delta V_c = 1.6235 \cdot 10^{-3} \cdot 0.0110 = 0.018 \cdot 10^{-3} \text{ m}^3$
- Calculation of the dynamic viscosity coefficient of air: $\eta = \frac{\pi \cdot (3.35 \cdot 10^{-4})^4 \cdot 1.017 \cdot 10^5}{8 \cdot 1.6235 \cdot 10^{-3} \cdot 0.237 \cdot 0.07177} = 18.215 \cdot 10^{-6} \text{ Pa}\cdot\text{s}$
- Contributions of individual quantities to the relative viscosity error: $4\Delta R / R = 11.94\%, \Delta V_c / V_c = 1.10\%, \Delta\langle C\rangle / \langle C\rangle = 0.83\%, \Delta L / L = 0.42\%, \Delta P_a / P_a = 0.05\%$
- Final relative and absolute errors of viscosity: $\frac{\Delta\eta}{\eta} = 12.0\%, \Delta\eta = 2.19 \text{ uPa}\cdot\text{s} \approx 2.2 \text{ uPa}\cdot\text{s}$

## Measurements Table
No. | \Delta P_1 \text{ (kPa)} | t_1 \text{ (s)} | X_1 | \Delta P_2 \text{ (kPa)} | t_2 \text{ (s)} | X_2 | \Delta P_3 \text{ (kPa)} | t_3 \text{ (s)} | X_3
---|---|---|---|---|---|---|---|---|---
1 | 13.4 | 0.1 | -2.784 | 13.0 | 0.4 | -2.812 | 13.0 | 0.7 | -2.812
2 | 13.1 | 0.6 | -2.805 | 12.2 | 1.3 | -2.872 | 12.0 | 1.5 | -2.888
3 | 12.4 | 1.5 | -2.857 | 11.0 | 2.4 | -2.970 | 11.0 | 2.7 | -2.970
4 | 10.8 | 2.6 | -2.987 | 10.2 | 3.6 | -3.042 | 10.0 | 3.7 | -3.061
5 | 9.6 | 4.4 | -3.100 | 9.0 | 5.1 | -3.161 | 9.1 | 5.2 | -3.151
6 | 8.5 | 6.0 | -3.216 | 8.0 | 6.7 | -3.274 | 8.0 | 6.8 | -3.274
7 | 7.9 | 7.0 | -3.286 | 7.6 | 7.5 | -3.324 | 7.5 | 7.8 | -3.336
8 | 7.0 | 8.6 | -3.403 | 7.0 | 8.6 | -3.403 | 7.0 | 8.7 | -3.403
9 | 6.5 | 9.5 | -3.475 | 6.5 | 9.6 | -3.475 | 6.5 | 9.7 | -3.475
10 | 6.0 | 10.8 | -3.552 | 6.0 | 10.6 | -3.552 | 6.0 | 10.8 | -3.552
11 | 5.5 | 11.9 | -3.637 | 5.5 | 11.9 | -3.637 | 5.5 | 12.1 | -3.637
12 | 5.0 | 13.3 | -3.730 | 5.0 | 13.2 | -3.730 | 5.0 | 13.3 | -3.730
13 | 4.5 | 14.8 | -3.833 | 4.5 | 14.4 | -3.833 | 4.5 | 14.5 | -3.833
14 | 4.0 | 16.2 | -3.948 | 4.0 | 16.2 | -3.948 | 4.0 | 16.6 | -3.948
15 | 3.5 | 17.9 | -4.079 | 3.5 | 18.3 | -4.079 | 3.5 | 18.3 | -4.079
16 | 3.0 | 20.2 | -4.231 | 3.0 | 20.1 | -4.231 | 3.0 | 20.1 | -4.231

## Key Results
- Vessel volume: $V_c = (1.624 \pm 0.018) \cdot 10^{-3} \text{ m}^3$
- Slope coefficients by series: $C_1 = (0.0724 \pm 0.0012) \text{ s}^{-1}, C_2 = (0.0715 \pm 0.0009) \text{ s}^{-1}, C_3 = (0.0716 \pm 0.0011) \text{ s}^{-1}$
- Weighted average value of the slope coefficient: $\langle C \rangle = (0.0718 \pm 0.0006) \text{ s}^{-1}$
- Experimental value of dynamic viscosity of air at 22 ^\circ\text{C}: $\eta = (18.2 \pm 2.2) \text{ uPa}\cdot\text{s}$
- Tabulated value of dynamic viscosity of air: $\eta_{\text{tab}} = 18.22 \text{ uPa}\cdot\text{s}$

## Summary Table
Parameter | H_c \text{ (mm)} | D_c \text{ (mm)} | R \text{ (mm)} | L \text{ (mm)} | T_{\text{lab}} \text{ (°C)} | P_a \text{ (kPa)}
---|---|---|---|---|---|---
Value | 239.0 | 93.0 | 0.335 | 237 | 22.0 | 101.7
Uncertainty | 0.5 | 0.5 | 0.01 | 1 | 0.5 | 0.05

## Fit & Series Parameters
Series | X_0 | C \text{ (s}^{-1}\text{)} | R^2 | S_0 | \Delta C_{\text{rand}} \text{ (s}^{-1}\text{)} | \Delta C_{\text{instr}} \text{ (s}^{-1}\text{)} | \Delta C \text{ (s}^{-1}\text{)}
---|---|---|---|---|---|---|---
1 | -2.775 | 0.07238 | 0.99932 | 0.0124 | 0.00108 | 0.00046 | 0.00117
2 | -2.789 | 0.07151 | 0.99966 | 0.0082 | 0.00075 | 0.00049 | 0.00090
3 | -2.779 | 0.07162 | 0.99942 | 0.0107 | 0.00099 | 0.00049 | 0.00110

## Figures & Visualization
![Figure 1](./figures/2_08_setup.png.png)
![Figure 2](./figures/image2.png)
![Figure 3](./figures/photo_2026-11-23_10-14-58.jpg)

## Sanitized Sources
- [2.08.tex](./sources/Tex files/2.08.tex)

## Conclusions
- $The experimental dependencies X(t) in all series are excellently described by a linear function with coefficients of determination R^2 > 0.9993.$
- The confidence intervals of the three series overlap, confirming high reproducibility of the results and the applicability of the ideal gas laminar flow model.
- The obtained value of the dynamic viscosity of air is in excellent agreement with the tabulated value at room temperature.
- The main contribution to the viscosity measurement error (11.94% out of 12.03%) is made by the uncertainty of the capillary radius R due to the fourth power in the formula.

## Methodological Notes
- The gas is considered ideal, and its flow is stationary and laminar
- The air temperature remained constant during the measurement process
- Gas compressibility effects are accounted for through the differential form of Poiseuille's formula
