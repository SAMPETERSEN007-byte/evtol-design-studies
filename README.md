# Personal eVTOL design studies

![J9-20, W1-40 and SZ-1 frame](img/hero.png)

Two single-seat electric VTOL aircraft and one detailed airframe. All results calculated. No hardware or flight testing.

| | J9-20 multicopter | W1-40 lift + cruise |
|---|---|---|
| Layout | 20 rotors, 1.24 m props, one per station | 12 lift rotors 1.60 m, 1 pusher, 11.5 m wing |
| Empty, with battery | 215.5 kg | 316.7 kg |
| Takeoff mass | 310.5 kg | 411.7 kg |
| Battery | 17.0 kWh, EVE 50PL 23S41P | 20.3 kWh, EVE 50PL 24S47P |
| Hover power | 34.9 kW | 49.7 kW |
| Hover time | 24.4 min | — |
| Range | 20.2 mi at 37 mph, 22.4 mi at 48 mph | 40.6 mi at 62 mph |
| One motor failed | Survivors inside continuous rating | Survivors inside continuous rating |
| Aircraft parts | $19,681 | $30,655 |
| Swept size | 6.54 × 5.90 m | 11.50 × 6.33 m |

Basis: 95 kg pilot, new battery, still air, all motors working, flown to a landing voltage floor. Each figure is the more conservative of two independent models (Claude, GPT).

### Requirements

One motor-out rule for both aircraft: any single motor lost, at 9 centre-of-gravity positions, every surviving motor stays within its published continuous thrust while holding 1.05 g.

| Requirement | Result | Status |
|---|---|---|
| J9-20 busiest motor in hover, worst CG ≤ 21.4 kgf | 17.5 kgf | Meets |
| J9-20 one motor failed, busiest survivor ≤ 21.4 kgf | 19.6 kgf | Meets |
| J9-20 controlled descent after a failure from ≥ 120 m | 140 m | Meets |
| J9-20 range at 37 mph ≥ 20 mi | 20.2 mi | Meets |
| J9-20 rotor-to-rotor clearance ≥ 80 mm | 80.1 mm | Meets |
| W1-40 one motor failed, busiest survivor ≤ 50 kgf | 49.0 kgf | Meets (fails at the 45 kgf low end of the rating band) |
| W1-40 transition to 1.25 × stall speed within the energy allowance | 24.1 s, over allowance | Does not meet |
| W1-40 pusher clearance at 10° nose-up ≥ 0 | −12 mm | Does not meet |
| SZ-1 frame margins of safety ≥ 0 | +0.09 | Meets |

## J9-20

![J9-20](j9-20/render.png)

![J9-20 plan, front and side](j9-20/three-view.png)

| | |
|---|---|
| Drives | 20 × T-Motor A12XL-24S, MF4918P 49 in props |
| Battery mass | 78.4 kg, 943 cells |
| Busiest survivor after a motor failure | 19.6 of 21.4 kgf continuous |
| Range, worn battery (80% capacity) | 15.8 mi at 37 mph |
| Rotor guard | Carbon frame and aramid net each side of the cockpit |

Open verification: rotor-to-rotor interaction, low-voltage motor thrust, rail stiffness (42 mm tip deflection at full thrust), and a reach study for the guard.

<img src="j9-20/mass.png" width="60%" alt="J9-20 mass by group">

[STEP](j9-20/J9-20.step) · [USDZ](j9-20/J9-20.usdz) · [General arrangement](j9-20/ga.pdf) · [Mass by part](j9-20/mass.csv)

## W1-40

![W1-40](w1-40/render.png)

![W1-40 plan, front and side](w1-40/three-view.png)

| | |
|---|---|
| Cruise | 62 mph at 23.3 kW |
| Range, worn battery (80% capacity) | 31.3 mi |
| Wing | 11.5 × 0.87 m |

Open verification: drag polar and wing mass are assumed, A16L thrust at 50 kgf, pusher map, and transition exposure.

[STEP](w1-40/W1-40.step) · [USDZ](w1-40/W1-40.usdz) · [General arrangement](w1-40/ga.pdf)

## SZ-1 frame and landing gear

Bolted 6061-T6 cockpit frame. No welding. Layout benchmarked on the YIVTOL S-ZERO.

![SZ-1 frame](sz-1-frame/render.png)

| | |
|---|---|
| Part families | 66, comprising 68 distinct part IDs |
| Parts placed | 152, 0 clashes |
| Load cases | 167 |
| Peak stress, 4 g one-foot landing | 153 MPa, yield 241 MPa |
| Lowest margin of safety, requirement ≥ 0 | members +0.14, joints +0.09, panels +0.14, fittings +0.10 |
| Drawing sheets | 74 |

Open verification: physical load tests, and local floor and head-guard loads.

![SZ-1 margins](sz-1-frame/margins.png)

[STEP](sz-1-frame/SZ-1_frame.step) · [USDZ](sz-1-frame/SZ-1_frame.usdz) · [Drawings](sz-1-frame/frame-drawings.pdf) · [Tube cut list](sz-1-frame/tube-cutlist.csv) · [Fasteners](sz-1-frame/fasteners.csv) · Margins: [members](sz-1-frame/margins-members.csv), [joints](sz-1-frame/margins-joints.csv), [panels](sz-1-frame/margins-panels.csv), [fittings](sz-1-frame/margins-fittings.csv)

---

CAD and analysis: Claude and GPT, every headline number computed independently by both. Brief, constraints and decisions: Sam Petersen.
STEP AP214, mm, named parts. USDZ opens in Quick Look on Mac and iPhone. [CC BY 4.0](LICENSE).
