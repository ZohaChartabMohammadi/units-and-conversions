# Units and Conversions

## What I did
I made a reference sheet for six units, solved five conversion
problems and checked flow and pressure conversions in DWSIM.

## How to see it
Open Units_and_Conversions.xlsx. DWSIM screenshots are shown below.

## Unit reference
| Quantity | Unit | Dimension |
|---|---|---|
| Molar flow rate | kmol/h | Amount / Time |
| Mass flow rate | kg/h | Mass / Time |
| Pressure | bar | Force / Area |
| Temperature | °C | Temperature |
| Specific energy | kJ/kg | Energy / Mass |
| Power | kW | Energy / Time |

## Calculations
**1. 180 kg/h water to kmol/h**

M = 18 kg/kmol

n = 180 kg/h ÷ 18 kg/kmol = 10 kmol/h

**2. 5 kmol/h water to kg/h**

m = 5 kmol/h × 18 kg/kmol = 90 kg/h

**3. 2.5 bar to kPa**

1 bar = 100 kPa

P = 2.5 × 100 = 250 kPa

**4. 25 °C to K**

T = 25 + 273.15 = 298.15 K

**5. Gauge to absolute pressure**

P_abs = P_gauge + P_atm

P_abs = 3.5 + 1.013 = 4.513 bar

## DWSIM check
### Mass to molar flow
2.77542 mol/s × 3600 ÷ 1000 = 9.99 kmol/h
![Mass to molar](DWSIM_Mass_to_Molar.png)

### Molar to mass flow
0.0250212 kg/s × 3600 = 90.08 kg/h
![Molar to mass](DWSIM_Molar_to_Mass.png)

### Gauge to absolute pressure
Input: 3.5 barg
![Gauge input](DWSIM_Gauge_Input.png)

Result: 4.51325 bar (absolute)
![Absolute pressure](DWSIM_Gauge_Pressure.png)

Small differences come from rounding (M = 18 instead of 18.015,
P_atm = 1.013 instead of 1.01325 bar).

## What I learned
Gauge pressure is measured relative to atmospheric pressure and
absolute pressure relative to vacuum. Molar mass links mass and
molar flow.

## AI use
I used AI to plan the steps, check my results and draft this README.
