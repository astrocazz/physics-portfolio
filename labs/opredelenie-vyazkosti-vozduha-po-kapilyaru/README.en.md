# opredelenie-vyazkosti-vozduha-po-kapilyaru

> 🌐 Русская версия: [README.md](./README.md)

- **Domain:** `physics`
- **Category:** `standard_lab`
- **Section:** `labs/opredelenie-vyazkosti-vozduha-po-kapilyaru/`
- **Status:** title page and metadata stripped; calculations and sources preserved.

## Problem Statement
To verify the applicability of the law of laminar flow of an ideal gas through a capillary for air and to experimentally determine the dynamic viscosity coefficient of air at room temperature.

## Methods & Working Formulas
- Newton's law of viscous friction: $F_x = -\eta \frac{dV_x}{dy}\Delta S$
- Poiseuille's formula: $\frac{dV}{dt} = \frac{\pi R^4}{8\eta l}(P_1 - P_2)$
- Mendeleev-Clapeyron equation and density: $PV = \frac{m}{M} R_{\text{u}} T, \quad \rho = \frac{PM}{R_{\text{u}} T}$
- Differential equation of pressure change in the vessel: $\frac{dP_c}{dt} = -\alpha (P_c^2 - P_a^2), \quad \alpha = \frac{\pi R^4}{16\eta V_c L}$
- Linearized variable: $X = \ln\left(\frac{P_c - P_a}{P_c + P_a}\right) = \ln\left(\frac{\Delta P}{\Delta P + 2P_a}\right)$
- Working formulas: $\eta = \frac{\pi R^4 P_a}{8 V_c L C}, \quad V_c = \frac{1}{4}\pi D_c^2 H_c$

## Derivations & Theory
- Integration of the differential equation: $\frac{1}{2P_a}\left[\ln\left(\frac{P_c - P_a}{P_c + P_a}\right) - \ln\left(\frac{P_{c0} - P_a}{P_{c0} + P_a}\right)\right] = -\alpha t$
- Linear dependence: $X = X_0 - C t, where C = 2P_a \alpha$
- Weighted mean value: $\langle C \rangle = \frac{\sum w_i C_i}{\sum w_i}, \quad \Delta\langle C \rangle = \frac{1}{\sqrt{\sum w_i}}, \quad w_i = \frac{1}{(\Delta C_i)^2}$

## Calculations & Uncertainties
- Vessel volume: $V_c = (1.624 \pm 0.018) \cdot 10^{-3} \text{ m}^3$
- Coefficients C: $C_1 = (0.0724 \pm 0.0012) \text{ s}^{-1}, C_2 = (0.0715 \pm 0.0009) \text{ s}^{-1}, C_3 = (0.0716 \pm 0.0011) \text{ s}^{-1}$
- Weighted mean value of C: $\langle C \rangle = (0.0718 \pm 0.0006) \text{ s}^{-1}$
- Dynamic viscosity of air: $\eta = (18.2 \pm 2.2) \text{ uPa}\cdot\text{s}$
- Relative uncertainty: $\frac{\Delta\eta}{\eta} = 12.0\%$

## Measurements Table
| Parameter | Hc, mm | Dc, mm | R, mm | L, mm | tₗₐb, °C | Pₐ, kPa |
| --- | --- | --- | --- | --- | --- | --- |
| Value | 239.0 | 93.0 | 0.335 | 237 | 22.0 | 101.7 |
| Uncertainty | 0.5 | 0.5 | 0.01 | 1 | 0.5 | 0.05 |

## Key Results
- Vessel volume: $V_c = (1.624 \pm 0.018) \cdot 10^{-3} \text{ m}^3$
- Weighted mean coefficient C: $\langle C \rangle = (0.0718 \pm 0.0006) \text{ s}^{-1}$
- Experimental value of dynamic viscosity of air at t = 22^\circ\text{C}: $\eta = (18.2 \pm 2.2) \text{ uPa}\cdot\text{s}$
- Tabulated value of dynamic viscosity of air: $\eta_{\text{tab}} = 18.22 \text{ uPa}\cdot\text{s}$

## Fit & Series Parameters
| Series | X₀ | C, s⁻¹ | R² | S₀ | ΔCᵣₐₙd, s⁻¹ | ΔCᵢₙₛₜᵣ, s⁻¹ | ΔC, s⁻¹ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | $-2.775$ | 0.07238 | 0.99932 | 0.0124 | 0.00108 | 0.00046 | 0.00117 |
| 2 | $-2.789$ | 0.07151 | 0.99966 | 0.0082 | 0.00075 | 0.00049 | 0.00090 |
| 3 | $-2.779$ | 0.07162 | 0.99942 | 0.0107 | 0.00099 | 0.00049 | 0.00110 |

## Figures & Visualization
![Figure 1](./figures/2_08_setup.png.png)
![Figure 2](./figures/image2.png)
![Figure 3](./figures/photo_2026-11-23_10-14-58.jpg)

## Sanitized Sources
- [2.08.tex](./sources/Tex files/2.08.tex)

## Conclusions
- The experimental dependencies X(t) are well described by a linear function ($R^2$ > 0.9993), which confirms the applicability of the laminar isothermal flow model of an ideal gas through a capillary.
- The obtained value of the dynamic viscosity of air is in excellent agreement with the tabulated value at a temperature of 22 °C.
- The main contribution to the result uncertainty (11.94\% out of 12.03\%) is made by the measurement uncertainty of the capillary radius R due to its appearance in the formula to the fourth power.

## Methodological Notes
- Air is considered as an ideal gas
- Gas flow through the capillary is stationary and laminar
- Temperature is kept constant during the measurement process
