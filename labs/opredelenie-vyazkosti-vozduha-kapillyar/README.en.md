# opredelenie-vyazkosti-vozduha-kapillyar

> 🌐 Русская версия: [README.md](./README.md)

- **Domain:** `physics`
- **Category:** `standard_lab`
- **Section:** `labs/opredelenie-vyazkosti-vozduha-kapillyar/`
- **Status:** title page and metadata stripped; calculations and sources preserved.

## Problem Statement
Verification of the applicability of the laminar flow law for a compressible gas through a capillary (Poiseuille's formula) for air, and the experimental determination of the dynamic viscosity coefficient of air at room temperature by measuring the time dependence of the excess pressure in a vessel.

## Methods & Working Formulas
- Newton's law of viscous friction: $F_x = -\eta \frac{dV_x}{dy}\Delta S$
- Poiseuille's formula for a compressible gas: $\frac{dV}{dt} = -\frac{\pi R^4}{8\eta} \frac{dP}{dx}$
- Mendeleev--Clapeyron equation: $PV = \frac{m}{M} R_{\text{u}} T, \rho = \frac{PM}{R_{\text{u}} T}$
- Differential equation for pressure change in the vessel: $\frac{dP_c}{dt} = -\alpha (P_c^2 - P_a^2), \alpha = \frac{\pi R^4}{16\eta V_c L}$
- Linearized variable: $X = \ln\left(\frac{P_c - P_a}{P_c + P_a}\right) = \ln\left(\frac{\Delta P}{\Delta P + 2P_a}\right)$
- Working formulas: $\eta = \frac{\pi R^4 P_a}{8 V_c L C}, V_c = \frac{1}{4}\pi D_c^2 H_c$

## Derivations & Theory
- Integral of the pressure equation: $\frac{1}{2P_a}\left[\ln\left(\frac{P_c - P_a}{P_c + P_a}\right) - \ln\left(\frac{P_{c0} - P_a}{P_{c0} + P_a}\right)\right] = -\alpha t$
- Linear dependence: $X = X_0 - C t, where C = 2P_a \alpha$
- OLS formulas for approximation: $C = \frac{\sum t_i \sum X_i - n \sum t_i X_i}{n \sum t_i^2 - (\sum t_i)^2}, X_0 = \frac{\sum X_i + C \sum t_i}{n}$
- Weighted mean value: $\langle C \rangle = \frac{w_1 C_1 + w_2 C_2 + w_3 C_3}{w_1 + w_2 + w_3}, \Delta\langle C \rangle = \frac{1}{\sqrt{w_1 + w_2 + w_3}}, w_i = \frac{1}{(\Delta C_i)^2}$

## Calculations & Uncertainties
- Vessel volume: $V_c = (1.624 \pm 0.018) \cdot 10^{-3} \text{ m}^3$
- Slope coefficients: $C_1 = (0.0724 \pm 0.0012) \text{ s}^{-1}, C_2 = (0.0715 \pm 0.0009) \text{ s}^{-1}, C_3 = (0.0716 \pm 0.0011) \text{ s}^{-1}$
- Weighted mean C: $\langle C \rangle = (0.0718 \pm 0.0006) \text{ s}^{-1}$
- Final air viscosity: $\eta = (18.2 \pm 2.2) \text{ uPa}\cdot\text{s}$
- Relative error: \frac{\Delta\eta}{\eta} = 12.0\% (main contribution comes from the capillary radius R — 11.94\%)

## Measurements Table
| Parameter | Hc, mm | Dc, mm | R, mm | L, mm | tₗₐb, °C | Pₐ, kPa |
| --- | --- | --- | --- | --- | --- | --- |
| Value | 239.0 | 93.0 | 0.335 | 237 | 22.0 | 101.7 |
| Error | 0.5 | 0.5 | 0.01 | 1 | 0.5 | 0.05 |

## Key Results
- Vessel volume: $V_c = (1.624 \pm 0.018) \cdot 10^{-3} \text{ m}^3$
- Weighted mean of the slope coefficient: $\langle C \rangle = (0.0718 \pm 0.0006) \text{ s}^{-1}$
- Experimental value of air viscosity at t = 22^\circ\text{C}: $\eta = (18.2 \pm 2.2) \text{ uPa}\cdot\text{s}$
- Tabulated viscosity value: $\eta_{\text{tab}} = 18.22 \text{ uPa}\cdot\text{s}$

## Summary Table
| No. | Series 1 ΔP, kPa | Series 1 t, s | Series 1 X | Series 2 ΔP, kPa | Series 2 t, s | Series 2 X | Series 3 ΔP, kPa | Series 3 t, s | Series 3 X |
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

## Fit & Series Parameters
| Series | X₀ | C, s⁻¹ | R² | S₀ | ΔCᵣₐₙd, s⁻¹ | ΔCᵢₙₛₜᵣ, s⁻¹ | ΔC, s⁻¹ |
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
- The experimental dependencies X(t) are linear ($R^2$ > 0.9993), which confirms the applicability of the laminar flow model of an ideal gas through a capillary.
- The obtained value of the dynamic viscosity of air is in excellent agreement with the tabulated value at a temperature of 22 °C.
- The main contribution to the uncertainty (11.94\% out of 12.03\%) is introduced by the uncertainty in measuring the capillary radius R, which enters the formula to the fourth power.

## Methodological Notes
- Air obeys the laws of an ideal gas
- Gas flow in the capillary is laminar and stationary
- Air temperature remains constant during the experiment (isothermal process)
