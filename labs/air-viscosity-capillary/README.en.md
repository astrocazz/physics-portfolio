# air-viscosity-capillary

> 🌐 Русская версия: [README.md](./README.md)

- **Category:** `standard_lab`
- **Section:** `labs/air-viscosity-capillary/`
- **Status:** anonymized portfolio card; full report available upon request.

## Problem Statement
Determination of the dynamic viscosity coefficient of air via gas effusion from a vessel through a thin capillary. Verification of the applicability of the laminar flow law for compressible gas by analyzing the time dependence of the excess pressure.

## Model & Methods
- Newton's law of viscous friction: $F_x = -\eta \frac{dV_x}{dy}\Delta S$
- Poiseuille's formula for a compressible gas and the Mendeleev--Clapeyron equation
- Differential equation of pressure variation: $\frac{dP_c}{dt} = -\alpha (P_c^2 - P_a^2)$, where $\alpha = \frac{\pi R^4}{16\eta V_c L}$
- Linearization of the dependence: $X = \ln\left(\frac{P_c - P_a}{P_c + P_a}\right) = X_0 - C t$, where $C = 2P_a \alpha$
- Calculation of the dynamic viscosity coefficient: $\eta = \frac{\pi R^4 P_a}{8 V_c L C}$
- Processing of results using the least squares method and calculation of the weighted average value of parameter $C$

## Key Results
- The time dependence of the excess air pressure in the vessel was obtained across three series of measurements.
- High coefficients of determination for the approximation lines ($R^2 > 0.999$) confirm the validity of the laminar compressible gas flow law.
- The experimental value of the dynamic viscosity coefficient of air was found to be $\eta = (18.2 \pm 2.2)~\mu\text{Pa}\cdot\text{s}$.
- The obtained value is in good agreement with the reference value for air at room temperature ($\eta_{\text{ref}} = 18.22~\mu\text{Pa}\cdot\text{s}$).
- It was established that the primary contribution to the total uncertainty stems from the measurement error of the capillary radius, which enters the formula to the fourth power (approximately $11.9\%$).

## Summary Table
| Quantity | Value | Uncertainty |
|---|---|---|
| Air viscosity coefficient $\eta$ | $18.2~\mu\text{Pa}\cdot\text{s}$ | $2.2~\mu\text{Pa}\cdot\text{s}$ |
| Vessel volume $V_c$ | $1.624~\text{L}$ | $0.018~\text{L}$ |
| Slope parameter $\langle C \rangle$ | $0.07177~\text{s}^{-1}$ | $0.00060~\text{s}^{-1}$ |

## Series / Fit Parameters
| Series | $X_0$ | C, s⁻¹ | R² | S_0 | ΔC_rand, s⁻¹ | ΔC_instr, s⁻¹ | ΔC, s⁻¹ |
|---|---|---|---|---|---|---|---|
| 1 | -2.775 | 0.07238 | 0.99932 | 0.0124 | 0.00108 | 0.00046 | 0.00117 |
| 2 | -2.789 | 0.07151 | 0.99966 | 0.0082 | 0.00075 | 0.00049 | 0.00090 |
| 3 | -2.779 | 0.07162 | 0.99942 | 0.0107 | 0.00099 | 0.00049 | 0.00110 |

## Figures & Visualization
![Внешний вид экспериментальной установки: 1 --- сосуд, 2 --- капилляр, 3 --- лице](./figures/2_08_setup.png.png)
![Экспериментальная зависимость $X(t)$ и её линейная аппроксимация МНК для первой ](./figures/image2.png)
![Фото результатов прямых измерений](./figures/photo_2026-11-23_10-14-58.jpg)

## Conclusions
- The applicability of the laminar flow law for air effluxing through a thin capillary was experimentally verified.
- The dynamic viscosity coefficient of air was determined, with the result matching tabular data within experimental uncertainty.
- The linear regression method demonstrated excellent reproducibility of results across different measurement series (discrepancy less than $1.2\%$).
- Error analysis revealed the critical importance of precise measurement of the geometrical dimensions of the capillary.

## Methodological Notes
- the report text cuts off at the calculation formula for the viscosity coefficient
- explicit plots of $X(t)$ are absent (although tables and least squares coefficients are provided)
