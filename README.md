# Personal eVTOL design studies

![S-ZERO, a folding eight-rotor single-seat aircraft](s-zero/render.png)

Four single-seat electric aircraft and two cockpit frames: CAD, 2D drawings, mass, performance and stress analysis.

**Nothing built or flown. Every figure is calculated.**

| | S-ZERO | OC-1 rev B | J1-R | Hang-on |
|---|---|---|---|---|
| Rotors | 8, coaxial pairs | 8, separate | 8, coaxial pairs | 6 |
| Empty mass with battery | 195.2 kg | 193.2 kg | 123.2 kg | 101.7 kg |
| Takeoff mass, 95 kg pilot | 290.2 kg | 288.2 kg | 218.2 kg | 196.7 kg |
| Hover, aged battery, reserve for a motor failure | over motor rating | 4.6 min | 3.6 to 3.8 min | flies 5 mi loaded + 5 mi empty |
| Aircraft parts | not priced | $26,753 | $105,016 | $10,017 |
| Drawing sheets | 81 | 204 | 5 | 68 |

## S-ZERO

Bolted aluminium frame, no welding. Arms fold. The render above is the concept model. The frame below is newer: larger tubes and shear panels.

| Frame and landing gear | |
|---|---|
| Parts | 66 part numbers, 152 placed, 0 clashes |
| Load cases | 167: flight, motor-out, landing, skid, rollover |
| Peak stress | 154 MPa, 4 g landing on one foot (yield 241 MPa) |
| Lowest margin after a 1.5 safety factor | members +0.13, joints +0.02, panels +0.08, fittings +0.10 |
| Mass | 45.9 kg against a 20.9 kg budget |

<img src="s-zero/frame.png" width="49%" alt="S-ZERO bolted frame"> <img src="s-zero/stress.png" width="49%" alt="S-ZERO frame stress in a one-foot landing">

**Open:** the heavier frame puts the busiest motor pair at 80.6 kgf against a 75 kgf rating. Arms and drives are not detailed yet.

[Concept aircraft STEP](s-zero/S-ZERO.step) · [Frame STEP](s-zero/S-ZERO_frame.step) · [Frame drawings](s-zero/frame-drawings.pdf) · [Battery drawings](s-zero/battery-drawings.pdf) · [Tube cut list](s-zero/tube-cutlist.csv) · [Fasteners](s-zero/fasteners.csv) · Margins: [members](s-zero/margins-members.csv), [joints](s-zero/margins-joints.csv), [panels](s-zero/margins-panels.csv), [fittings](s-zero/margins-fittings.csv)

## OC-1 rev B

Eight separate rotors on a welded aluminium frame, with a rotor guard and parachute.

| | |
|---|---|
| Hover thrust per motor | 40.4 kgf of 50 kgf continuous |
| After one motor fails | 62.9 kgf on the busiest motor, above its continuous rating |
| Load cases | 230 on 112 tubes |
| Lowest safety factor | 1.57 at the rotor guard, 1.65 in the tubes, heat-treated. As welded, the frame falls to 0.75 |

<img src="oc-1/render.png" width="49%" alt="OC-1 aircraft"> <img src="oc-1/stress.png" width="49%" alt="OC-1 frame stress at parachute opening">

![OC-1 frame natural frequencies against hover rotor speed](oc-1/modes.png)

**Open:** frame resonances overlap hover speed, and weld fatigue misses its 60-hour target.

[STEP](oc-1/OC-1.step) · [Drawings](oc-1/drawings.pdf) · [Cut list](oc-1/cutlist.csv) · [Parts and prices](oc-1/bom.csv) · [Mass](oc-1/mass.csv) · [Tubes](oc-1/margins-members.csv) · [Brackets](oc-1/margins-brackets.csv) · [Modes](oc-1/modes.csv) · [Fatigue](oc-1/fatigue.csv)

## J1-R

Aimed at the 115.2 kg US ultralight limit: 114.7 kg as modelled, 115.8 kg with tube offcuts.

| | |
|---|---|
| Hover power | 41.4 and 42.6 kW from two independent models |
| Hover, new battery to its electrical limit | 14.5 min |
| Hover, aged battery, 20% reserve | 10.5 to 10.9 min |
| Hover, reserve for a motor failure | 5.9 to 6.1 min new, 3.6 to 3.8 min aged |
| Lowest safety factor | 1.64, parachute tie, heat-treated |
| Folded | 2,445 × 942 × 1,118 mm |

<img src="j1-r/render.png" width="49%" alt="J1-R aircraft"> <img src="j1-r/folded.png" width="49%" alt="J1-R folded">

**Open:** hover load is 113 to 130% of the motor's 4,500 W, 180 s figure. Structure is hand and beam checks, not a full-frame model.

[STEP](j1-r/J1-R.step) · [Drawings](j1-r/drawings.pdf) · [Cut list](j1-r/cutlist.csv)

## Hang-on

Six-rotor carrier. The rider sits on a post below the rotors.

![Hang-on carrier with key figures](hang-on/render.png)

| | |
|---|---|
| Round trip | 3,930 Wh, 19 min at 40 mph |
| After one motor fails | needs 88% of available thrust, 90% in the stressed case (limit 95%) |

<img src="hang-on/mission.png" width="49%" alt="Hang-on mission power"> <img src="hang-on/motor-out.png" width="49%" alt="Hang-on motor-out thrust margin">

**Open:** falls 0.3 mi short in a 10 mph wind. No rider restraint. Joints not detailed.

[STEP](hang-on/hang-on.step) · [Drawings](hang-on/drawings.pdf) · [Parts and prices](hang-on/bom.csv)

## Angular cockpits

Straight tubes only, no bends.

| | Closed cage | Open frame |
|---|---|---|
| Tubes | 44 | 34 |
| Mass | 14.27 kg, 18% under the bent-tube cage it replaces | 13.76 kg |
| 4 g landing on one corner, frame alone | 65 MPa at 260 kg, factor 1.57 | |
| Same landing at 236 kg, arms attached | 113 MPa, factor 0.91, ring of arms | 70 MPa, factor 1.47, straight arm rails |
| Rollover protection | yes | no |

Factors use as-welded strength, 103 MPa.

<img src="cockpits/angular.png" width="49%" alt="Angular closed cage"> <img src="cockpits/angular-stress.png" width="49%" alt="Angular cage stress in a one-corner landing">
<img src="cockpits/angular-drawing.png" width="49%" alt="Angular cage drawing and tube schedule"> <img src="cockpits/open-frame.png" width="49%" alt="Open frame on an eight-rotor aircraft">

**Open:** the closed cage fails the one-corner landing with the ring arms attached.

[Closed cage STEP](cockpits/angular_cockpit.step) · [Drawing](cockpits/angular-drawing.pdf) · [Load cases](cockpits/angular-loads.csv) · [Open-frame aircraft STEP](cockpits/open_frame_aircraft.step)

## Earlier study: is a wing worth it?

Only on long flights: past about 30 to 38 miles against a multirotor at its best speed, 22 to 25 miles against one at 37 mph. W1 is 237.5 kg empty and flies 15.5 to 15.9 miles on a new battery. No drawings.

<img src="earlier/w1.png" width="49%" alt="W1 winged aircraft"> <img src="earlier/range.png" width="49%" alt="Empty mass against range, winged and multirotor">

[W1 STEP](earlier/W1.step)

---

STEP AP214, mm, named parts. [CC BY 4.0](LICENSE).
