# Personal eVTOL design studies

![OC-1 rev B, Hang-on and S-ZERO frame](img/hero.png)

Two electric aircraft concepts and one detailed airframe study. All results calculated. No hardware or flight testing.

| | OC-1 rev B | Hang-on |
|---|---|---|
| Layout | 8 rotors, 1.6 m props | 6 rotors, 1.6 m props, autonomous operation proposed |
| Empty, with battery | 193.2 kg | 101.7 kg |
| Takeoff mass | 288.2 kg | 196.7 kg |
| Battery | 7.06 kWh, 28S14P | 7.06 kWh, 28S14P |
| Hover power | 36.0 kW | 22.1 kW |
| Hover time | 10.0 min | — |
| Mission range | — | 10 mi at 40 mph (5 mi loaded, 5 mi empty) |
| Mission duration | — | 19 min |
| Hover thrust per motor | 40.4 of 50 kgf rated (81%) | — |
| Aircraft parts | $26,753 | $10,017 |
| Drawing sheets | 203 | 67 |

Basis: 95 kg occupant, nominal mass, new battery, still air, all motors working.

### Requirements

| Requirement | Result | |
|---|---|---|
| OC-1 minimum static safety factor after heat treatment ≥ 1.50 | 1.57 | Meets |
| OC-1 hover thrust per motor ≤ 50 kgf | 40.45 kgf | Meets |
| Hang-on mission ≥ 10 mi | 10 mi + 1.11 mi headroom | Meets |
| Hang-on one motor failed ≤ 95% of available thrust | 88.0% | Meets |
| S-ZERO frame margins ≥ 0 | +0.09 | Meets |

## OC-1 rev B

![OC-1 rev B](oc-1/render.png)

| | |
|---|---|
| Load cases | 230 |
| Frame tubes checked | 112 |
| Minimum static safety factor, heat-treated 6061-T6 | 1.65 tube, 1.57 rotor guard |
| Swept size | 6.03 × 6.03 m |
| One motor failed | Busiest survivor 62.9 kgf, rated 50 kgf, bench reference 83.5 kgf at 80% throttle |

Open verification: post-weld strength, fatigue, resonance and motor overload endurance.

![OC-1 frame stress, parachute opening](oc-1/stress.png)

<img src="oc-1/safety-factors.png" width="49%" alt="OC-1 safety factor per tube"> <img src="oc-1/mass.png" width="49%" alt="OC-1 mass by subsystem">

![OC-1 cockpit and systems](oc-1/cockpit.png)

[STEP](oc-1/OC-1_rev_B.step) · [USDZ](oc-1/OC-1_rev_B.usdz) · [Drawings](oc-1/drawings.pdf) · [Parts and prices](oc-1/bom.csv) · [Cut list](oc-1/cutlist.csv) · [Mass](oc-1/mass.csv) · [Tube margins](oc-1/margins-members.csv) · [Bracket margins](oc-1/margins-brackets.csv) · [Modes](oc-1/modes.csv) · [Fatigue](oc-1/fatigue.csv)

## Hang-on

![Hang-on](hang-on/render.png)

| | |
|---|---|
| Mission energy | 3,930 Wh |
| Flight time | 19 min |
| Cruise power | 16.5 kW loaded, 6.2 kW empty |
| Span | 5.12 m |
| One motor failed | 88.0% of available thrust (90.4% stressed case), limit 95% |
| 10 mph headwind on loaded leg | 0.14 mi short nominal, 0.29 mi short stressed |
| Delivered price with ground kit | $12,655 |

Open verification: rider restraint, structural proof loads and motor performance under sustained load.

![Hang-on plan, front and side](hang-on/three-view.png)

<img src="hang-on/energy.png" width="49%" alt="Hang-on energy per mile against speed"> <img src="hang-on/mass.png" width="49%" alt="Hang-on mass by subsystem">

[STEP](hang-on/Hang-on.step) · [USDZ](hang-on/Hang-on.usdz) · [Drawings](hang-on/drawings.pdf) · [Parts and prices](hang-on/bom.csv)

## S-ZERO frame and landing gear

Bolted 6061-T6. No welding.

![S-ZERO frame](s-zero-frame/render.png)

| | |
|---|---|
| Part families | 66, comprising 68 distinct part IDs |
| Parts placed | 152, 0 clashes |
| Load cases | 167 |
| Peak stress, 4 g one-foot landing | 153 MPa, yield 241 MPa |
| Lowest margin of safety, requirement ≥ 0 | members +0.14, joints +0.09, panels +0.14, fittings +0.10 |
| Drawing sheets | 74 |

Open verification: physical load tests and local floor and head-guard loads.

![S-ZERO margins](s-zero-frame/margins.png)

[STEP](s-zero-frame/S-ZERO_frame.step) · [USDZ](s-zero-frame/S-ZERO_frame.usdz) · [Drawings](s-zero-frame/frame-drawings.pdf) · [Tube cut list](s-zero-frame/tube-cutlist.csv) · [Fasteners](s-zero-frame/fasteners.csv) · Margins: [members](s-zero-frame/margins-members.csv), [joints](s-zero-frame/margins-joints.csv), [panels](s-zero-frame/margins-panels.csv), [fittings](s-zero-frame/margins-fittings.csv)

---

CAD and analysis: Claude and GPT, major results cross-checked. Brief, constraints and decisions: Sam Petersen.
STEP AP214, mm, named parts. USDZ opens in Quick Look on Mac and iPhone. [CC BY 4.0](LICENSE).
