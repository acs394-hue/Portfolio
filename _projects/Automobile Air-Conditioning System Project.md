---
layout: project
title: Automobile Air-Conditioning System Project
description: Thermodynamics Final Project
technologies:

featured: false   # change to true to always show this project on your home page
image: /assets/images/thermo-coverphoto.png
imagealt: Image of the automobile air conditioning cycle schematic that this problem is based on 
---
<u><strong>Contents:</strong></u>
Project Overview, R-1234yf Operating Pressures, R-1234yf Thermodynamic States, R-1234yf System Performance, Refrigerant Performance Comparison

<u><strong>Project Overview</strong></u>

**Course:** MAE 2210 – Thermodynamics, Cornell University

This project investigates the thermodynamic and engineering impacts of converting an automotive air-conditioning system from R-134a to R-1234yf while maintaining the same cooling capacity and operating temperatures.

Using a conventional vapor-compression refrigeration cycle consisting of a compressor, condenser, expansion valve, and evaporator, I evaluated the thermodynamic properties, operating conditions, and system performance of both refrigerants to determine the component modifications required for the conversion.

**Fixed Design Requirements:** 

![Fixed Design Requirements](/Portfolio/assets/images/design-requirements.png)

**Assumptions:** 
- Steady-state operation.
- Negligible pressure losses in the evaporator, condenser, and connecting lines.
- Saturated vapor enters the compressor (zero suction superheat)
- Saturated liquid leaves the condenser (zero liquid subcooling)
- The expansion valve is isenthalpic: h4 = h3
- Compressor isentropic efficiency is 75% for both refrigerants
- Changes in kinetic and potential energy are negligible
- All pressures are expressed as absolute pressures

<u><strong>R-1234yf Operating Pressures</strong></u>

**Evaporator Pressure at 5°C (from R-1234yf property tables):** 

P<sub>1</sub> = P<sub>4</sub> = P<sub>sat</sub> = 3.73 bar abs

**Condenser Pressure at 50°C (from R-1234yf property tables):**

P<sub>2</sub> = P<sub>3</sub> = P<sub>sat</sub> = 13.02 bar abs

**Compressor Pressure Ratio:**
r<sub>p</sub> =
<sup>P<sub>2</sub></sup>&frasl;<sub>P<sub>1</sub></sub>
= <sup>13.02 bar abs</sup>&frasl;<sub>3.73 bar abs</sub>
= 3.49

**Percent Difference from R-134a:** 
<p>
  %Δr<sub>p</sub> =
  <span style="display:inline-block; vertical-align:middle; text-align:center;">
    <span style="display:block; border-bottom:1px solid;">
      r<sub>p,yf</sub> − r<sub>p,134a</sub>
    </span>
    <span style="display:block;">
      r<sub>p,134a</sub>
    </span>
  </span>
  × 100
</p>

<p>
  =
  <span style="display:inline-block; vertical-align:middle; text-align:center;">
    <span style="display:block; border-bottom:1px solid;">
      3.49 − 3.64
    </span>
    <span style="display:block;">
      3.64
    </span>
  </span>
  × 100 = −4.12%
</p>

The 4.12% reduction in compressor pressure ratio for R-1234yf reflects an increase in evaporator pressure and a decrease in condenser pressure, despite maintaining the same operating temperatures.

<u><strong>R-1234yf Thermodynamic States</strong></u>

**State 1: Compressor Inlet**

The refrigerant enters the compressor as a saturated vapor at 5°C.

h<sub>1</sub> = h<sub>g</sub> = 366.52 kJ/kg (Saturation Table at 5°C)

s<sub>1</sub> = s<sub>g</sub> = 1.5987 kJ/(kg·K) (Saturation Table at 5°C)

v<sub>1</sub> = v<sub>g</sub> = 0.0482 m<sup>3</sup>/kg (Saturation Table at 5°C)

**State 3: Condenser Outlet**

The refrigerant exits the condenser as a saturated liquid at 50°C.

h<sub>3</sub> = h<sub>f</sub> = 269.85 kJ/kg (Saturation Table at 50°C)

**State 4: Expansion Valve Outlet**

The expansion valve is modeled as an isenthalpic throttling process, meaning that specific enthalpy remains constant across the valve.

h<sub>4</sub> = h<sub>3</sub> = 269.85 kJ/kg

T<sub>4</sub> = 5°C

h<sub>f</sub> = 206.51 kJ/kg (Saturation Table at 5°C)

h<sub>g</sub> = 366.52 kJ/kg (Saturation Table at 5°C)

Vapor Quality:

h<sub>4</sub> = h<sub>f</sub> + x<sub>4</sub>(h<sub>g</sub> − h<sub>f</sub>)

x<sub>4</sub> = (h<sub>4</sub> − h<sub>f</sub>)/(h<sub>g</sub> − h<sub>f</sub>) = (269.85 − 206.51)/(366.52 − 206.51) = 0.3959

Therefore, 39.59% of the refrigerant mass entering the evaporator is vapor, while the remaining 60.41% is liquid.

**State 2s: Isentropic Compressor Outlet**

State 2s represents the theoretical compressor outlet under ideal isentropic compression, where specific entropy remains constant.

s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/(kg·K)

P<sub>2s</sub> = P<sub>2</sub> = 13.02 bar abs

s<sub>f</sub> = 1.2312 kJ/(kg·K) (Saturation Table at 50°C)

s<sub>g</sub> = 1.6092 kJ/(kg·K) (Saturation Table at 50°C)

h<sub>f</sub> = 269.85 kJ/kg (Saturation Table at 50°C)

h<sub>g</sub> = 391.98 kJ/kg (Saturation Table at 50°C)

s<sub>f</sub> < s<sub>2s</sub> < s<sub>g</sub>

1.2312 < 1.5987 < 1.6092 kJ/(kg·K)

Therefore, state 2s falls within the saturation dome and is a saturated liquid-vapor mixture at 50°C.

T<sub>2s</sub> = 50°C

Vapor Quality:

s<sub>2s</sub> = s<sub>f</sub> + x<sub>2s</sub>(s<sub>g</sub> − s<sub>f</sub>)

x<sub>2s</sub> = (s<sub>2s</sub> − s<sub>f</sub>)/(s<sub>g</sub> − s<sub>f</sub>) = (1.5987 − 1.2312)/(1.6092 − 1.2312) = 0.9722

Isentropic Outlet Enthalpy:

h<sub>2s</sub> = h<sub>f</sub> + x<sub>2s</sub>(h<sub>g</sub> − h<sub>f</sub>)

h<sub>2s</sub> = 269.85 + 0.9722(391.98 − 269.85) = 388.59 kJ/kg

**State 2: Actual Compressor Outlet**

The actual compressor outlet enthalpy is determined using the specified isentropic compressor efficiency of 75%.

η<sub>c</sub> = 0.75 (Given Design Requirement)

η<sub>c</sub> = (h<sub>2s</sub> − h<sub>1</sub>)/(h<sub>2</sub> − h<sub>1</sub>)

h<sub>2</sub> = (h<sub>2s</sub> − h<sub>1</sub>)/η<sub>c</sub> + h<sub>1</sub>

h<sub>2</sub> = (388.59 − 366.52)/0.75 + 366.52 = 395.95 kJ/kg

The actual compressor outlet enthalpy exceeds the ideal isentropic outlet enthalpy due to compressor irreversibilities, resulting in increased compressor work input.

**R-1234yf State Properties**

![Thermodynamic States Table](/Portfolio/assets/images/thermo-states-table.png)

**Note:** Property-table interpolation was not required because the specified evaporator and condenser saturation temperatures were directly available in the R-1234yf property tables, and the isentropic compressor outlet state fell within the saturation dome.

<u><strong>R-1234yf System Performance</strong></u>

**1. Refrigeration Effect**

The refrigeration effect represents the heat absorbed per unit mass of refrigerant in the evaporator.

q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub>

q<sub>e</sub> = (366.52 − 269.85) kJ/kg = 96.67 kJ/kg

**2. Required Refrigerant Mass Flow Rate**

To maintain the specified evaporator cooling capacity of 6.50 kW:

Q̇<sub>e</sub> = ṁq<sub>e</sub>

ṁ = Q̇<sub>e</sub>/q<sub>e</sub>

ṁ = (6.50 kW)/(96.67 kJ/kg) = 0.06724 kg/s

**3. Compressor Power**

Ẇ<sub>c</sub> = ṁ(h<sub>2</sub> − h<sub>1</sub>)

Ẇ<sub>c</sub> = (0.06724 kg/s)(395.95 − 366.52) kJ/kg

Ẇ<sub>c</sub> = 1.98 kW

**4. Cooling Coefficient of Performance (COP)**

The cooling COP represents the ratio of the cooling capacity to the compressor power input.

COP<sub>R</sub> = Q̇<sub>e</sub>/Ẇ<sub>c</sub>

COP<sub>R</sub> = (6.50 kW)/(1.98 kW) = 3.28

**5. Condenser Heat-Rejection Rate**

The condenser rejects both the heat absorbed by the evaporator and the energy supplied by the compressor.

Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub>

Q̇<sub>c</sub> = (6.50 + 1.98) kW = 8.48 kW

**6. Compressor Inlet Volumetric Flow Rate**

V̇<sub>1</sub> = ṁv<sub>1</sub>

V̇<sub>1</sub> = (0.06724 kg/s)(0.0482 m<sup>3</sup>/kg)

V̇<sub>1</sub> = 0.003241 m<sup>3</sup>/s

V̇<sub>1</sub> = (0.003241 m<sup>3</sup>/s)(3600 s/h)

V̇<sub>1</sub> = 11.67 m<sup>3</sup>/h

<u><strong>Refrigerant Performance Comparison</strong></u>

<p>
  Percent Change =
  <span style="display:inline-block; vertical-align:middle; text-align:center;">
    <span style="display:block; border-bottom:1px solid;">
      X<sub>yf</sub> − X<sub>134a</sub>
    </span>
    <span style="display:block;">
      X<sub>134a</sub>
    </span>
  </span>
  × 100%
</p>

![Comparison Table](/Portfolio/assets/images/thermo-comparison-tables.png)

**Required Compressor Displacement**

The compressor inlet volumetric flow rate is related to compressor displacement by:

V̇<sub>1</sub> = η<sub>v</sub>V<sub>d</sub>N

Assuming constant compressor rotational speed and volumetric efficiency:

<p>
  <span style="display:inline-block; vertical-align:middle; text-align:center;">
    <span style="display:block; border-bottom:1px solid;">
      V<sub>d,yf</sub>
    </span>
    <span style="display:block;">
      V<sub>d,134a</sub>
    </span>
  </span>
  =
  <span style="display:inline-block; vertical-align:middle; text-align:center;">
    <span style="display:block; border-bottom:1px solid;">
      V̇<sub>1,yf</sub>
    </span>
    <span style="display:block;">
      V̇<sub>1,134a</sub>
    </span>
  </span>
  =
  <span style="display:inline-block; vertical-align:middle; text-align:center;">
    <span style="display:block; border-bottom:1px solid;">
      11.67 m<sup>3</sup>/h
    </span>
    <span style="display:block;">
      10.19 m<sup>3</sup>/h
    </span>
  </span>
  = 1.1452
</p>

Therefore, a 14.52% increase in compressor displacement is required to maintain the same cooling capacity.

Despite maintaining the same cooling capacity and operating temperatures, the conversion from R-134a to R-1234yf introduces several changes to system performance and component requirements.

**Compressor:** The 25.18% reduction in refrigeration effect requires a 33.65% increase in refrigerant mass flow rate to maintain the same cooling capacity. As a result, the compressor inlet volumetric flow rate increases by 14.52%, requiring a corresponding increase in compressor displacement, assuming constant rotational speed and volumetric efficiency.

**Expansion Valve:** The expansion valve may require resizing or recalibration to accommodate the 33.65% increase in refrigerant mass flow rate, the 0.104 bar increase in evaporator pressure, and the 0.169 bar decrease in condenser pressure. These changes affect the pressure differential across the expansion valve and its ability to regulate refrigerant flow while maintaining the specified cooling capacity and evaporator temperature.

**Condenser:** The 2.29% increase in condenser heat rejection may require improvements to condenser heat-transfer capacity or airflow to maintain the specified operating temperature of 50°C.

**System Efficiency:** Despite a 4.12% reduction in compressor pressure ratio, compressor power increases by 10.61%, resulting in a 9.64% decrease in cooling COP. Therefore, the R-1234yf system requires more energy to provide the same cooling capacity.

Overall, the results demonstrate that converting to R-1234yf requires consideration of component sizing, operating pressures, and energy consumption rather than a direct refrigerant substitution.

**Note from assignment** This is a simplified thermodynamic comparison. Actual automobile air-conditioning
systems include additional effects such as pressure losses, superheat, subcooling, compressor
maps, variable compressor speed, heat-exchanger approach temperatures, and refrigerant-specific component design. The purpose of this assignment is to isolate the thermodynamic consequences of changing refrigerant under controlled operating conditions.


