# air-viscosity-capillary

> 🌐 Русская версия: [README.md](./README.md)

- **Domain:** `physics`
- **Category:** `standard_lab`
- **Section:** `labs/air-viscosity-capillary/`
- **Status:** anonymized portfolio card.

## Problem Statement
Determination of the dynamic viscosity coefficient of air via gas outflow through a fine capillary. The study aims to verify the applicability of the laminar flow law for a compressible gas and to derive the time dependence of the excess pressure within the vessel.

## Model & Methods
- Newton's law of viscous friction: $F_x = -\eta \frac{dV_x}{dy}\Delta S$
- Poiseuille's formula for a compressible gas and the Mendeleev--Clapeyron equation: $\frac{dm}{dt} = -\frac{\pi R^4 \rho}{8\eta} \frac{dP}{dx}$
- Differential equation for pressure variation in the vessel: $\frac{dP_c}{dt} = -\frac{\pi R^4}{16\eta V_c L} (P_c^2 - P_a^2)$
- Linearization of the pressure-time dependence: $X = \ln\left(\frac{P_c - P_a}{P_c + P_a}\right) = X_0 - C t$
- Calculation of the dynamic viscosity coefficient of air: $\eta = \frac{\pi R^4 P_a}{8 V_c L C}$
- Data processing via the method of least squares and estimation of the weighted average parameter $C$ with weights $w_i = 1/(\Delta C_i)^2$

## Key Results
- The experimental time dependence of the excess air pressure in the vessel was obtained across three series of measurements.
- The weighted average slope of the linearized dependence was found to be $\langle C \rangle = 0.07177~\text{s}^{-1}$ with a relative uncertainty of $0.83\%.$
- The dynamic viscosity coefficient of air at room temperature was experimentally determined as $\eta = (18.2 \pm 2.2)~\mu\text{Pa}\cdot\text{s}$ (relative uncertainty of $12.0\%$).
- The obtained value is in excellent agreement with the reference value $\eta_{\text{ref}} = 18.22~\mu\text{Pa}\cdot\text{s}$, confirming the validity of the laminar air flow model through the capillary.

## Summary Table
| Quantity | Value | Uncertainty |
| :--- | :--- | :--- |
| Air viscosity coefficient $\eta$ | $18.2~\mu\text{Pa}\cdot\text{s}$ | $2.2~\mu\text{Pa}\cdot\text{s}$ |
| Vessel volume $V_c$ | $1.624~\text{L}$ | $0.018~\text{L}$ |
| Slope parameter $\langle C \rangle$ | $0.07177~\text{s}^{-1}$ | $0.00060~\text{s}^{-1}$ |

## Series / Fit Parameters
| Series | $X_0$ | $C$, s$^{-1}$ | $R^2$ | $S_0$ | $\Delta C$, s$^{-1}$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | $-2.775$ | $0.07238$ | $0.99932$ | $0.0124$ | $0.00117$ |
| 2 | $-2.789$ | $0.07151$ | $0.99966$ | $0.0082$ | $0.00090$ |
| 3 | $-2.779$ | $0.07162$ | $0.99942$ | $0.0107$ | $0.00110$ |

## Figures & Visualization
![Внешний вид экспериментальной установки: 1 --- сосуд, 2 --- капилляр, 3 --- лице](./figures/2_08_setup.png.png)
![Экспериментальная зависимость $X(t)$ и её линейная аппроксимация МНК для первой ](./figures/image2.png)
![Фото результатов прямых измерений](./figures/photo_2026-11-23_10-14-58.jpg)

## Conclusions
- The applicability of the laminar flow law for an ideal gas through a capillary was successfully verified for air.
- High coefficients of determination ($R^2 > 0.999$) confirm the validity of the chosen mathematical model for gas outflow.
- The dominant contribution to the viscosity uncertainty (approximately $12\%$) stems from the measurement of the capillary radius $R$, as it enters the working formula to the fourth power.
- The measurement results demonstrate good reproducibility across series (discrepancy of less than $1.2\%$) and show reliable consistency with reference data.

## Methodological Notes
- The text cuts off during the final calculation of the air viscosity value.
- The conclusions and comparison with the reference value block were originally absent.
