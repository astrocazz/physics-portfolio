# viscosity-of-air-capillary

> 🌐 Русская версия: [README.md](./README.md)

- **Domain:** `physics`
- **Category:** `standard_lab`
- **Section:** `labs/viscosity-of-air-capillary/`
- **Status:** title page and metadata stripped; calculations and sources preserved.

## Problem Statement
Verification of the applicability of the ideal gas laminar flow law through a capillary for air and determination of its dynamic viscosity coefficient at room temperature.

## Methods & Working Formulas
- Newton's law of viscous friction: $F_x = -\eta \frac{dV_x}{dy} \Delta S$
- Poiseuille's formula for an incompressible fluid: $\frac{dV}{dt} = \frac{\pi R^4}{8\eta l}(P_1 - P_2)$
- Differential form of Poiseuille's formula for a compressible gas: $\frac{dV}{dt} = -\frac{\pi R^4}{8\eta} \frac{dP}{dx}$
- Transition to mass gas flow rate: $\frac{dm}{dt} = \frac{\rho dV}{dt} = -\frac{\pi R^4 \rho}{8\eta} \frac{dP}{dx}$
- Mendeleev-Clapeyron equation and density: $PV = \frac{m}{M} R_{\text{m}} T, \quad \rho = \frac{PM}{R_{\text{m}} T}$
- Differential equation of pressure variation in the vessel: $\frac{dP_v}{dt} = -\frac{R_{\text{m}} T}{V_v M} \frac{dm}{dt} = -\alpha (P_v^2 - P_a^2), \quad \alpha = \frac{\pi R^4}{16\eta V_v L}$
- Integration of the differential equation: $\frac{1}{2P_a}\left[\ln\left(\frac{P_v - P_a}{P_v + P_a}\right) - \ln\left(\frac{P_{v0} - P_a}{P_{v0} + P_a}\right)\right] = -\alpha t$
- Linearization of the dependence: $X = \ln\left(\frac{P_v - P_a}{P_v + P_a}\right) = \ln\left(\frac{\Delta P}{\Delta P + 2P_a}\right), \quad X = X_0 - C t, \quad C = 2P_a \alpha$
- Working formulas for viscosity and volume: $\eta = \frac{\pi R^4 P_a}{8 V_v L C}, \quad V_v = \frac{1}{4}\pi D_v^2 H_v$
- Weighted average of coefficient C: $\langle C \rangle = \frac{w_1 C_1 + w_2 C_2 + w_3 C_3}{w_1 + w_2 + w_3}, \quad \Delta\langle C \rangle = \frac{1}{\sqrt{w_1 + w_2 + w_3}}, \quad w_i = \frac{1}{(\Delta C_i)^2}$

## Derivations & Theory
- Stationary flow condition and constant K: $\frac{dP}{dx} = \frac{K}{P}, \quad P dP = K dx$
- Integration over capillary length: $\frac{1}{2}(P_a^2 - P_v^2) = KL, \quad K = -\frac{P_v^2 - P_a^2}{2L}$
- Least squares method for approximation parameters: $C = \frac{\sum t_i \sum X_i - n \sum t_i X_i}{n \sum t_i^2 - (\sum t_i)^2}, \quad X_0 = \frac{\sum X_i + C \sum t_i}{n}$
- Random error of C: $\Delta C_{\text{rand}} = t_{0.95, 14} \cdot S_0 \sqrt{\frac{n}{D}}, \quad S_0 = \sqrt{\frac{\sum (X_i - X_0 + C t_i)^2}{n - 2}}, \quad D = n \sum t_i^2 - (\sum t_i)^2$
- Instrumental error of C: $\Delta C_{\text{inst}} = \sqrt{\sum_{i=1}^{n} \left(\frac{\partial C}{\partial X_i} \delta X_i\right)^2 + \sum_{i=1}^{n} \left(\frac{\partial C}{\partial t_i} \delta t\right)^2}, \quad \Delta C = \sqrt{\Delta C_{\text{rand}}^2 + \Delta C_{\text{inst}}^2}$
- Relative error of vessel volume: $\frac{\Delta V_v}{V_v} = \sqrt{\left(\frac{2\Delta D_v}{D_v}\right)^2 + \left(\frac{\Delta H_v}{H_v}\right)^2}$
- Relative error of dynamic viscosity: $\frac{\Delta\eta}{\eta} = \sqrt{\left(\frac{4\Delta R}{R}\right)^2 + \left(\frac{\Delta P_a}{P_a}\right)^2 + \left(\frac{\Delta V_v}{V_v}\right)^2 + \left(\frac{\Delta L}{L}\right)^2 + \left(\frac{\Delta\langle C\rangle}{\langle C\rangle}\right)^2}$

## Calculations & Uncertainties
- Example calculation of X for the first point of the first series: $X_1 = \ln\left(\frac{13.4}{13.4 + 2 \cdot 101.7}\right) = \ln\left(\frac{13.4}{216.8}\right) = \ln(0.061808) = -2.784$
- Calculation of cylindrical vessel volume: $V_v = \frac{\pi \cdot (0.0930)^2 \cdot 0.2390}{4} = 1.6235 \cdot 10^{-3} \text{ m}^3$
- Calculation of absolute error of vessel volume: $\Delta V_v = 1.6235 \cdot 10^{-3} \cdot 0.0110 = 0.018 \cdot 10^{-3} \text{ m}^3$
- Calculation of dynamic viscosity coefficient: $\eta = \frac{\pi \cdot (3.35 \cdot 10^{-4})^4 \cdot 1.017 \cdot 10^5}{8 \cdot 1.6235 \cdot 10^{-3} \cdot 0.237 \cdot 0.07177} = 18.215 \cdot 10^{-6} \text{ Pa}\cdot\text{s}$
- Error contributions to \eta: $4\Delta R / R = 11.94\%, \quad \Delta V_v / V_v = 1.10\%, \quad \Delta\langle C\rangle / \langle C\rangle = 0.83\%, \quad \Delta L / L = 0.42\%, \quad \Delta P_a / P_a = 0.05\%$
- Total relative and absolute viscosity errors: $\frac{\Delta\eta}{\eta} = 12.0\%, \quad \Delta\eta = 2.19 \text{ uPa}\cdot\text{s} \approx 2.2 \text{ uPa}\cdot\text{s}$

## Measurements Table
| No. | ΔP₁, kPa | t₁, s | X₁ | ΔP₂, kPa | t₂, s | X₂ | ΔP₃, kPa | t₃, s | X₃ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 13.4 | 0.1 | -2.784 | 13.0 | 0.4 | -2.812 | 13.0 | 0.7 | -2.812 |
| 2 | 13.1 | 0.6 | -2.805 | 12.2 | 1.3 | -2.872 | 12.0 | 1.5 | -2.888 |
| 3 | 12.4 | 1.5 | -2.857 | 11.0 | 2.4 | -2.970 | 11.0 | 2.7 | -2.970 |
| 4 | 10.8 | 2.6 | -2.987 | 10.2 | 3.6 | -3.042 | 10.0 | 3.7 | -3.061 |
| 5 | 9.6 | 4.4 | -3.100 | 9.0 | 5.1 | -3.161 | 9.1 | 5.2 | -3.151 |
| 6 | 8.5 | 6.0 | -3.216 | 8.0 | 6.7 | -3.274 | 8.0 | 6.8 | -3.274 |
| 7 | 7.9 | 7.0 | -3.286 | 7.6 | 7.5 | -3.324 | 7.5 | 7.8 | -3.336 |
| 8 | 7.0 | 8.6 | -3.403 | 7.0 | 8.6 | -3.403 | 7.0 | 8.7 | -3.403 |
| 9 | 6.5 | 9.5 | -3.475 | 6.5 | 9.6 | -3.475 | 6.5 | 9.7 | -3.475 |
| 10 | 6.0 | 10.8 | -3.552 | 6.0 | 10.6 | -3.552 | 6.0 | 10.8 | -3.552 |
| 11 | 5.5 | 11.9 | -3.637 | 5.5 | 11.9 | -3.637 | 5.5 | 12.1 | -3.637 |
| 12 | 5.0 | 13.3 | -3.730 | 5.0 | 13.2 | -3.730 | 5.0 | 13.3 | -3.730 |
| 13 | 4.5 | 14.8 | -3.833 | 4.5 | 14.4 | -3.833 | 4.5 | 14.5 | -3.833 |
| 14 | 4.0 | 16.2 | -3.948 | 4.0 | 16.2 | -3.948 | 4.0 | 16.6 | -3.948 |
| 15 | 3.5 | 17.9 | -4.079 | 3.5 | 18.3 | -4.079 | 3.5 | 18.3 | -4.079 |
| 16 | 3.0 | 20.2 | -4.231 | 3.0 | 20.1 | -4.231 | 3.0 | 20.1 | -4.231 |

## Key Results
- Vessel volume: $V_v = (1.624 \pm 0.018) \cdot 10^{-3} \text{ m}^3$
- Least squares parameters for series 1: $C_1 = (0.0724 \pm 0.0012) \text{ s}^{-1}, \quad X_{01} = -2.775, \quad R^2 = 0.99932$
- Least squares parameters for series 2: $C_2 = (0.0715 \pm 0.0009) \text{ s}^{-1}, \quad X_{02} = -2.789, \quad R^2 = 0.99966$
- Least squares parameters for series 3: $C_3 = (0.0716 \pm 0.0011) \text{ s}^{-1}, \quad X_{03} = -2.779, \quad R^2 = 0.99942$
- Weighted average value of coefficient C: $\langle C \rangle = (0.0718 \pm 0.0006) \text{ s}^{-1}$
- Experimental value of air dynamic viscosity at 22 ^\circ\text{C}: $\eta = (18.2 \pm 2.2) \text{ uPa}\cdot\text{s}$

## Summary Table
| Parameter | Hᵥ, mm | Dᵥ, mm | R, mm | L, mm | tₗₐb, °C | Pₐ, kPa |
| --- | --- | --- | --- | --- | --- | --- |
| Value | 239.0 | 93.0 | 0.335 | 237 | 22.0 | 101.7 |
| Error | 0.5 | 0.5 | 0.01 | 1 | 0.5 | 0.05 |

## Fit & Series Parameters
| Series | X₀ | C, s⁻¹ | R² | S₀ | ΔCᵣₐₙd, s⁻¹ | ΔCᵢₙₛₜ, s⁻¹ | ΔC, s⁻¹ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | -2.775 | 0.07238 | 0.99932 | 0.0124 | 0.00108 | 0.00046 | 0.00117 |
| 2 | -2.789 | 0.07151 | 0.99966 | 0.0082 | 0.00075 | 0.00049 | 0.00090 |
| 3 | -2.779 | 0.07162 | 0.99942 | 0.0107 | 0.00099 | 0.00049 | 0.00110 |

## Figures & Visualization
![Figure 1](./figures/2_08_setup.png.png)
![Figure 2](./figures/image2.png)
![Figure 3](./figures/photo_2026-11-23_10-14-58.jpg)

## Sanitized Sources
- [2.08.tex](./sources/Tex files/2.08.tex)

## Conclusions
- The experimental dependencies X(t) in all series are excellently described by a linear function with coefficients of determination $R^2$ > 0.9993, confirming the applicability of the ideal gas laminar flow law through a capillary.
- The obtained dynamic viscosity of air \eta = (18.2 \pm 2.2) \text{ uPa}\cdot\text{s} is in full agreement with the tabulated value \eta_{\text{tab}} = 18.22 \text{ uPa}\cdot\text{s}.
- The main contribution to the total error (11.94% out of 12.03%) is made by the error in measuring the capillary radius R due to its presence in the calculation formula to the fourth power.

## Methodological Notes
- Gas is considered ideal
- Gas flow in the capillary is laminar and stationary
- Air temperature during the experiment is maintained constant
