# Personal eVTOL design studies

![J9-20, W1-40 and SZ-1 frame](img/hero.png)

Two single-seat electric VTOL aircraft and one detailed airframe. All results calculated. No hardware or flight testing.

| | J9-20 multicopter | W1-40 lift + cruise |
|---|---|---|
| Layout | 20 rotors, 1.24 m props, one per station | 12 lift rotors 1.60 m, 1 pusher, 11.5 m wing |
| Empty, with battery | 223.3 kg | 316.7 kg |
| Takeoff mass | 318.3 kg | 411.7 kg |
| Battery | 16.97 kWh, EVE 50PL 23S41P | 20.3 kWh, EVE 50PL 24S47P |
| Hover power | 36.3 kW | 49.7 kW |
| Hover time | 25.9 min to depletion, 23.2 min to landing trigger | 100 s hover budget per flight |
| Range | 21.0 mi at 47 mph, 19.0 mi at 37 mph | 40.0 mi at 62 mph |
| One motor failed | Survivors inside continuous rating | Inside 50 kgf top of rating band; outside 45 kgf low end |
| Aircraft parts | $19,681 | $30,655 |
| Swept size | 6.54 × 5.91 m | 11.54 × 6.33 m |

Basis: 95 kg pilot, new battery, still air, all motors working. Range: 60 s hover, then cruise to a landing trigger that keeps emergency-descent energy. Figures are the more conservative of two independent models (Claude, GPT).

### Requirements

Motor-out rule: any single motor lost, at 9 centre-of-gravity positions, every surviving motor stays within its continuous rating while holding 1.05 g (A12XL 21.4 kgf, from T-Motor's 2,500 W continuous-power limit; A16L 50 kgf, top of T-Motor's 45–50 kgf band). J9-20 must then descend from 120 m; W1-40 is sized for a loss below its 30 m transition height.

| Requirement | Result | Status |
|---|---|---|
| J9-20 busiest motor in hover, worst CG ≤ 21.4 kgf | 18.0 kgf | Meets |
| J9-20 one motor failed, busiest survivor ≤ 21.4 kgf (180 cases) | 20.1 kgf | Meets |
| J9-20 energy and motor rating to descend after a failure from ≥ 120 m | 138 m | Meets |
| J9-20 range at 37 mph ≥ 20 mi | 19.0 mi (CAD 10 kg over budget) | Does not meet |
| W1-40 one motor failed, busiest survivor ≤ 50 kgf | 49.4 kgf | Meets at 50 kgf; fails at the 45 kgf low end of the band |
| W1-40 acceleration to 1.25 × stall speed within 20 s | 24.1 s | Does not meet |
| W1-40 pusher clearance at 10° nose-up ≥ 0 | −12 mm | Does not meet |
| SZ-1 frame margins of safety ≥ 0 | +0.09 | Meets |

## J9-20

![J9-20](j9-20/render.png)

![J9-20 plan, front and side](j9-20/three-view.png)

![J9-20 cockpit, guard, battery and gear](j9-20/cockpit.png)

| | |
|---|---|
| Drives | 20 × T-Motor A12XL-24S, MF4918P 49 in props |
| Battery mass | 78.4 kg, 943 cells (CAD) |
| Spin directions | 10 CW, 10 CCW, adjacent discs counter-rotate, zero net yaw |
| Range, worn battery (80% capacity) | 15.1 mi at 37 mph (one model) |
| Rotor guard | Carbon frame and aramid net each side of the cockpit; static clearance 46 mm to the nearest post, 49 mm to the net |
| Battery restraint | Lipped tray, end stops and two straps; strength not yet verified |
| Cockpit | Roofless A01 frame, 34 tubes, 13.76 kg; no rollover protection |

Open verification: complete-frame strength, including local bending where the four cross beams clamp the cockpit uprights 352 mm above the floor nodes (one isolated rail estimate only: 97 MPa root stress, 42 mm tip deflection); blade motion, deflection and occupant reach at the guard; rotor-to-rotor interaction; low-voltage motor thrust; dynamic motor-failure recovery. Range: a 23S44P pack (+5.3 kg) restores 20 mi in one model; not yet checked by the second.

CAD: 362 valid solids in one connected assembly; all 141 specified interfaces in contact. Joint strength and tolerances open.

<img src="j9-20/mass.png" width="60%" alt="J9-20 mass by group">

[STEP](j9-20/J9-20.step) · [USDZ](j9-20/J9-20.usdz) · [General arrangement](j9-20/ga.pdf) · [Mass by part](j9-20/mass.csv) (CAD parts sum to 222.6 kg; the headline uses the larger of CAD and budget per group) · [Motor map](j9-20/motor_map.csv)

## W1-40

![W1-40](w1-40/render.png)

![W1-40 plan, front and side](w1-40/three-view.png)

| | |
|---|---|
| Cruise | 62 mph at 23.3 kW |
| Range, worn battery (80% capacity) | 31.3 mi |
| Wing | 11.5 × 0.87 m |

Open verification: primary structure, including the cockpit frame that carries the wing and booms, not yet sized; drag polar and wing mass assumed; A16L thrust at 50 kgf; pusher map; transition exposure.

[STEP](w1-40/W1-40.step) · [USDZ](w1-40/W1-40.usdz) · [General arrangement](w1-40/ga.pdf)

## SZ-1 frame and landing gear

Bolted 6061-T6 cockpit frame and landing gear for a separate single-seat study (not the J9-20 or W1-40 cockpit). No welding. Layout benchmarked on the YIVTOL S-ZERO.

![SZ-1 frame](sz-1-frame/render.png)

| | |
|---|---|
| Part families | 66, comprising 68 distinct part IDs |
| Parts placed | 152, 0 clashes |
| Load cases | 167 (155 governing margin checks shown) |
| Peak stress, 4 g one-foot landing | 153 MPa, yield 241 MPa |
| Lowest margin of safety, requirement ≥ 0 | members +0.14, joints +0.09, panels +0.14, fittings +0.10 |
| Drawing sheets | 74 |

Open verification: physical load tests, and local floor and head-guard loads.

![SZ-1 margins](sz-1-frame/margins.png)

[STEP](sz-1-frame/SZ-1_frame.step) · [USDZ](sz-1-frame/SZ-1_frame.usdz) · [Drawings](sz-1-frame/frame-drawings.pdf) · [Tube cut list](sz-1-frame/tube-cutlist.csv) · [Fasteners](sz-1-frame/fasteners.csv) · Margins: [members](sz-1-frame/margins-members.csv), [joints](sz-1-frame/margins-joints.csv), [panels](sz-1-frame/margins-panels.csv), [fittings](sz-1-frame/margins-fittings.csv)

---

Requirements and design decisions: Sam Petersen. CAD and analysis: Claude and GPT, headline numbers computed independently by both.
STEP AP214, mm. USDZ opens in Quick Look on Mac and iPhone. [CC BY 4.0](LICENSE).
