# Personal eVTOL design studies

![W1-40 and SZ-1 frame](img/hero.png)

Single-seat electric VTOL design studies. All results calculated. No hardware or flight testing.

| | W1-40 lift + cruise | J9-20 multicopter |
|---|---|---|
| Layout | 12 lift rotors 1.60 m, 1 pusher, 11.5 m wing | 20 rotors, 1.24 m props, one per station |
| Empty, with battery | 316.7 kg | 223.3 kg |
| Takeoff mass | 411.7 kg | 318.3 kg |
| Battery | 20.3 kWh, EVE 50PL 24S47P | 16.97 kWh, EVE 50PL 23S41P |
| Hover power | 49.7 kW | 36.3 kW |
| Hover time | 100 s hover budget per flight | 25.9 min to depletion, 23.2 min to landing trigger |
| Range | 40.0 mi at 62 mph | 21.0 mi at 47 mph, 19.0 mi at 37 mph |
| One motor failed | Inside 50 kgf top of rating band; outside 45 kgf low end | Survivors inside continuous rating |
| Aircraft parts | $30,655 | $19,681 |
| Swept size | 11.54 × 6.33 m | 6.54 × 5.91 m |

Basis: 95 kg pilot, new battery, still air, all motors working. Range: 60 s hover, then cruise to a landing trigger that keeps emergency-descent energy. Figures are the more conservative of two independent models.

### Requirements

Motor-out rule: any single motor lost, at 9 centre-of-gravity positions, every surviving motor stays within its continuous rating while holding 1.05 g (A12XL 21.4 kgf, from T-Motor's 2,500 W continuous-power limit; A16L 50 kgf, top of T-Motor's 45–50 kgf band). J9-20 must then descend from 120 m; W1-40 is sized for a loss below its 30 m transition height.

| Requirement | Result | Status |
|---|---|---|
| J9-20 busiest motor in hover, worst CG ≤ 21.4 kgf | Meets | 18.0 kgf |
| J9-20 one motor failed, busiest survivor ≤ 21.4 kgf (180 cases) | Meets | 20.1 kgf |
| J9-20 energy and motor rating to descend after a failure from ≥ 120 m | Meets | 138 m |
| J9-20 range at 37 mph ≥ 20 mi | Does not meet | 19.0 mi (CAD 10 kg over budget) |
| W1-40 one motor failed, busiest survivor ≤ 50 kgf | Meets at 50 kgf; fails at the 45 kgf low end of the band | 49.4 kgf |
| W1-40 acceleration to 1.25 × stall speed within 20 s | Does not meet | 24.1 s |
| W1-40 pusher clearance at 10° nose-up ≥ 0 | Does not meet | −12 mm |
| SZ-1 frame margins of safety ≥ 0 | Meets | +0.09 |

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

---

Headline numbers computed with two independent models.
STEP AP214, mm. USDZ opens in Quick Look on Mac and iPhone. [CC BY 4.0](LICENSE).
