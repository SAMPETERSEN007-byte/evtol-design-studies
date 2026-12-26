# Personal eVTOL design studies

![OC-1 rev B, Hang-on and S-ZERO frame](img/hero.png)

Single-seat electric VTOL. CAD, drawings, mass, performance, structures.
**Design study. Not built or flown. All figures calculated.**

| | OC-1 rev B | Hang-on |
|---|---|---|
| Layout | 8 rotors, 1.6 m props | 6 rotors, 1.6 m props, self-flying |
| Empty, with battery | 193.2 kg | 101.7 kg |
| Takeoff, 95 kg pilot | 288.2 kg | 196.7 kg |
| Battery | 7.06 kWh, 28S14P | 7.06 kWh, 28S14P |
| Hover power | 36.0 kW | 22.1 kW |
| Hover time, new battery | 10.0 min | — |
| Mission, new battery | — | 10 mi at 40 mph, still air: 5 mi loaded, 5 mi empty |
| Hover thrust per motor | 40.4 of 50 kgf rated (81%) | — |
| Parts | $26,753 | $10,017 aircraft, $12,655 delivered with ground kit |
| Drawing sheets | 203 | 67 |
| One motor failed | busiest motor 62.9 kgf (50 continuous, 83.5 max) | 88% of available thrust, limit 95% |

## OC-1 rev B

![OC-1 rev B](oc-1/render.png)

| | |
|---|---|
| Load cases | 230 |
| Frame tubes checked | 112 |
| Lowest safety factor | 1.65 tube, 1.57 rotor guard (heat-treated 6061-T6) |
| Swept size | 6.03 × 6.03 m |

<img src="oc-1/cockpit.png" width="49%" alt="OC-1 cockpit and systems"> <img src="oc-1/stress.png" width="49%" alt="OC-1 frame stress, parachute opening">
<img src="oc-1/safety-factors.png" width="49%" alt="OC-1 safety factor per tube"> <img src="oc-1/mass.png" width="49%" alt="OC-1 mass by subsystem">

[STEP](oc-1/OC-1_rev_B.step) · [Drawings](oc-1/drawings.pdf) · [Parts and prices](oc-1/bom.csv) · [Cut list](oc-1/cutlist.csv) · [Mass](oc-1/mass.csv) · [Tube margins](oc-1/margins-members.csv) · [Bracket margins](oc-1/margins-brackets.csv) · [Modes](oc-1/modes.csv) · [Fatigue](oc-1/fatigue.csv)

## Hang-on

![Hang-on](hang-on/render.png)

| | |
|---|---|
| Mission energy | 3,930 Wh |
| Flight time | 19 to 20 min |
| Cruise power | 16.5 kW loaded, 6.2 kW empty |
| Span | 5.12 m |

![Hang-on plan, front and side](hang-on/three-view.png)

<img src="hang-on/energy.png" width="49%" alt="Hang-on energy per mile against speed"> <img src="hang-on/mass.png" width="49%" alt="Hang-on mass by subsystem">

[STEP](hang-on/Hang-on.step) · [Drawings](hang-on/drawings.pdf) · [Parts and prices](hang-on/bom.csv)

## S-ZERO frame and landing gear

Bolted 6061-T6. No welding.

![S-ZERO frame](s-zero-frame/render.png)

| | |
|---|---|
| Part numbers | 66 |
| Parts placed | 152, 0 clashes |
| Load cases | 167 |
| Peak stress, 4 g one-foot landing | 153 MPa, yield 241 MPa |
| Lowest margin after 1.5 factor | members +0.14, joints +0.09, panels +0.14, fittings +0.10 |
| Drawing sheets | 74 |

![S-ZERO margins](s-zero-frame/margins.png)

[STEP](s-zero-frame/S-ZERO_frame.step) · [Drawings](s-zero-frame/frame-drawings.pdf) · [Tube cut list](s-zero-frame/tube-cutlist.csv) · [Fasteners](s-zero-frame/fasteners.csv) · Margins: [members](s-zero-frame/margins-members.csv), [joints](s-zero-frame/margins-joints.csv), [panels](s-zero-frame/margins-panels.csv), [fittings](s-zero-frame/margins-fittings.csv)

---

CAD and analysis: Claude and GPT, major results cross-checked. Brief, constraints and decisions: Sam Petersen.
STEP AP214, mm, named parts. Opens in Fusion, SolidWorks, Onshape, FreeCAD. [CC BY 4.0](LICENSE).
