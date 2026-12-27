# 2-08-viscosity-of-air

> 🌐 Русская версия: [README.md](./README.md)

- **Domain:** `physics`
- **Category:** `standard_lab`
- **Section:** `labs/2-08-viscosity-of-air/`
- **Status:** title page and metadata stripped; calculations and sources preserved.

## Problem Statement
To verify the applicability of the laminar flow law for an ideal gas through a capillary for air and to determine the dynamic viscosity coefficient of air at room temperature.

## Methods & Working Formulas
- Newton's law of viscous friction: $F_x = -\eta \frac{dV_x}{dy} \Delta S$
- Poiseuille's formula for a compressible gas: $\frac{dV}{dt} = -\frac{\pi R^4}{8\eta} \frac{dP}{dx}$
- Mendeleev-Clapeyron equation and density: $PV = \frac{m}{M} R_u T, \quad \rho = \frac{PM}{R_u T}$
- Differential equation of pressure change in the vessel: $\frac{dP_c}{dt} = -\alpha (P_c^2 - P_a^2), \quad \alpha = \frac{\pi R^4}{16\eta V_c L}$
- Linearized dependence: $X = \ln\left(\frac{P_c - P_a}{P_c + P_a}\right) = \ln\left(\frac{\Delta P}{\Delta P + 2P_a}\right) = X_0 - C t$
- Working formula for dynamic viscosity: $\eta = \frac{\pi R^4 P_a}{8 V_c L C}$

## Derivations & Theory
- Integration of the stationary flow condition: $\frac{1}{2}(P_a^2 - P_c^2) = KL, \quad K = -\frac{P_c^2 - P_a^2}{2L}$
- Separation of variables: $\frac{dP_c}{P_c^2 - P_a^2} = -\alpha dt$
- Integration from initial pressure P_{c0} to P_c: $\frac{1}{2P_a}\left[\ln\left(\frac{P_c - P_a}{P_c + P_a}\right) - \ln\left(\frac{P_{c0} - P_a}{P_{c0} + P_a}\right)\right] = -\alpha t$
- Slope coefficient of the linearized line: $C = 2P_a \alpha$
- Least squares formulas for approximation: $C = \frac{\sum t_i \sum X_i - n \sum t_i X_i}{n \sum t_i^2 - (\sum t_i)^2}, \quad X_0 = \frac{\sum X_i + C \sum t_i}{n}$
- Weighted mean and uncertainty for C: $\langle C \rangle = \frac{\sum w_i C_i}{\sum w_i}, \quad \Delta\langle C \rangle = \frac{1}{\sqrt{\sum w_i}}, \quad w_i = \frac{1}{(\Delta C_i)^2}$

## Calculations & Uncertainties
- Example calculation of the linearized variable: $X_1 = \ln\left(\frac{13.4}{13.4 + 2 \cdot 101.7}\right) = \ln(0.061808) = -2.784$
- Volume of the cylindrical vessel: $V_c = \frac{\pi \cdot (0.0930)^2 \cdot 0.2390}{4} = 1.6235 \cdot 10^{-3} \text{ m}^3$
- Viscosity calculation: $\eta = \frac{\pi \cdot (3.35 \cdot 10^{-4})^4 \cdot 1.017 \cdot 10^5}{8 \cdot 1.6235 \cdot 10^{-3} \cdot 0.237 \cdot 0.07177} = 18.215 \cdot 10^{-6} \text{ Pa}\cdot\text{s}$
- Random uncertainty of C: $\Delta C_{\text{rand}} = t_{0.95, 14} S_0 \sqrt{\frac{n}{D}} = 2.145 \cdot 0.0124 \sqrt{\frac{16}{D}} = 0.00108 \text{ s}^{-1}$
- Total uncertainty of C for series 1: $\Delta C_1 = \sqrt{0.00108^2 + 0.00046^2} = 0.00117 \text{ s}^{-1}$
- Relative uncertainty of vessel volume: $\frac{\Delta V_c}{V_c} = \sqrt{\left(\frac{2 \cdot 0.5}{93.0}\right)^2 + \left(\frac{0.5}{239.0}\right)^2} = 0.0110 \ (1.10\%)$
- Relative uncertainty of viscosity: $\frac{\Delta\eta}{\eta} = \sqrt{(4 \cdot 11.94\% \text{ contribution}) + 1.10\% + 0.83\% + 0.42\% + 0.05\%} = 0.1203 \ (12.0\%)$
- Absolute uncertainty of viscosity: $\Delta\eta = 18.22 \cdot 0.1203 = 2.19 \text{ uPa}\cdot\text{s}$

## Measurements Table
| No. | ΔP₁, kPa | t₁, s | X₁ | ΔP₂, kPa | t₂, s | X₂ | ΔP₃, kPa | t₃, s | X₃ |
|---|---|---|---|---|---|---|---|---|---|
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
- Vessel volume: $V_c = (1.624 \pm 0.018) \cdot 10^{-3} \text{ m}^3$
- Slope coefficients by series: $C_1 = (0.0724 \pm 0.0012) \text{ s}^{-1}, C_2 = (0.0715 \pm 0.0009) \text{ s}^{-1}, C_3 = (0.0716 \pm 0.0011) \text{ s}^{-1}$
- Weighted mean of coefficient C: $\langle C \rangle = (0.0718 \pm 0.0006) \text{ s}^{-1}$
- Experimental value of air viscosity: $\eta = (18.2 \pm 2.2) \text{ uPa}\cdot\text{s}$
- Tabulated value of viscosity at 22^\circ\text{C}: $\eta_{\text{tab}} = 18.22 \text{ uPa}\cdot\text{s}$

## Summary Table
| Parameter | Hc, mm | Dc, mm | R, mm | L, mm | tₗₐb, ^°C | Pₐ, kPa |
|---|---|---|---|---|---|---|
| Value | 239.0 | 93.0 | 0.335 | 237 | 22.0 | 101.7 |
| Uncertainty | 0.5 | 0.5 | 0.01 | 1 | 0.5 | 0.05 |

## Fit & Series Parameters
| Series | X₀ | C, s⁻¹ | R² | S₀ | ΔCᵣₐₙd, s⁻¹ | ΔCᵢₙₛₜᵣ, s⁻¹ | ΔC, s⁻¹ |
|---|---|---|---|---|---|---|---|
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
- $The experimental dependencies X(t) are linear with a high coefficient of determination R^2 > 0.9993, confirming the applicability of the compressible gas laminar flow law.$
- The obtained value of the dynamic viscosity of air is in excellent agreement with the tabulated value at room temperature.
- The main contribution to the result uncertainty (11.94% out of 12.03%) is made by the uncertainty in measuring the capillary radius R due to its fourth power in the calculation formula.

## Methodological Notes
- The gas is considered ideal, and its flow is stationary and laminar
- The air temperature during the experiment is considered constant
- Applicability of Poiseuille's law for a compressible gas with a linear pressure drop along the capillary
