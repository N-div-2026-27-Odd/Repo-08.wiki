# Bill of Materials (BOM) with Cost

**Design 1: Automatic Roller-Based Cup Crusher.** Dimensions are in centimetres (cm). Costs are in Indian rupees (₹) and are **estimated low-budget prices** (scrap or workshop-cut sheet and tube, 3D-printed gears, compatible Arduino board, no labour charged); replace them with your actual bills.

## A. Mechanical parts

| Item No. | Part | Qty | Dimensions (cm) | Material | Make / Buy | Unit cost (₹) | Total cost (₹) |
|:-:|---|:-:|---|---|:-:|--:|--:|
| 1 | Hopper (tapered box) | 1 | Top opening 20 × 16, bottom opening 9 × 9, height 12, 0.2 cm sheet | Mild steel / acrylic | Make | 350 | 350 |
| 2 | Inlet chute (cylinder on hopper) | 1 | Ø8.5 × 6 long | Mild steel / PVC | Make | 50 | 50 |
| 3 | Crushing roller | 2 | Ø6 × 15 long, with shaft Ø1.2 × 22 | Mild steel / aluminium | Make | 350 | 700 |
| 4 | Roller teeth / ridges | 16 | 0.3 high × 0.3 wide, along the length (8 per roller) | Welded or machined | Make | 5 | 80 |
| 5 | Roller gears (meshing pair) | 2 | Module 0.15, 24 teeth, Ø3.6 pitch circle, 1 thick, Ø1.2 bore | Nylon / steel | Make | 120 | 240 |
| 6 | Frame, vertical legs | 4 | 2.5 × 2.5 square tube × 35 | MS square tube | Make | 25 | 100 |
| 7 | Frame, horizontal rails | 8 | 2.5 × 2.5 × 30 (front/back, 4 pcs) and 2.5 × 2.5 × 20 (sides, 4 pcs) | MS square tube | Make | 15 | 120 |
| 8 | Roller mounting plates | 2 | 20 × 12 × 0.5, two Ø2.8 bearing seats at 6.1 centres, 4 holes Ø0.6 | MS plate | Make | 80 | 160 |
| 9 | Bearings | 4 | 6001 type: 1.2 ID × 2.8 OD × 0.8 wide | Standard (bought) | Buy | 50 | 200 |
| 10 | Motor mount bracket | 1 | 8 × 6 × 0.4 L-bracket, 2 holes Ø0.5 | MS | Make | 40 | 40 |
| 11 | DC geared motor | 1 | Ø3.7 × 7 body, 0.6 shaft, 12 V, 60 rpm | Bought | Buy | 450 | 450 |
| 12 | Collection box (drawer) | 1 | 25 × 17 × 9 | Sheet / plastic | Make | 150 | 150 |
| 13 | IR sensor bracket | 1 | 3 × 2 × 0.2 | MS | Make | 15 | 15 |
| 14 | Control panel box | 1 | 8 × 6 × 4, 2 button holes Ø1.6, 2 LED holes Ø0.5 | ABS enclosure | Buy | 80 | 80 |
| 15 | Side cover | 2 | 30 × 25 × 0.3 | Acrylic / sheet | Make | 100 | 200 |
| | **Subtotal A (mechanical)** | | | | | | **2,935** |

## B. Electronic components

| Item No. | Component | Qty | Specification | Use | Unit cost (₹) | Total cost (₹) |
|:-:|---|:-:|---|---|--:|--:|
| E1 | Arduino Uno (compatible board) | 1 | ATmega328P board | Controller | 350 | 350 |
| E2 | L298N motor driver | 1 | Dual H-bridge | Drives the DC geared motor | 120 | 120 |
| E3 | IR obstacle sensor | 2 | Digital output | Cup detection and bin-full detection | 30 | 60 |
| E4 | Push button | 2 | Momentary | START and STOP | 10 | 20 |
| E5 | LED | 2 | 1 green, 1 red | Run / stop-full indicator | 2 | 4 |
| E6 | Resistor | 2 | 220 Ω | LED current limiting | 1 | 2 |
| E7 | Buzzer | 1 | 5 V | Bin-full alarm | 15 | 15 |
| E8 | Power supply | 1 | 12 V DC adapter | Motor and driver supply | 250 | 250 |
| | **Subtotal B (electronics)** | | | | | **821** |

## C. Fasteners and consumables

| Item No. | Item | Qty | Specification | Use | Unit cost (₹) | Total cost (₹) |
|:-:|---|:-:|---|---|--:|--:|
| M1 | Nuts, bolts, screws, wires and consumables | 1 | Lump sum | Fixing and wiring | 100 | 100 |
| | **Subtotal C** | | | | | **100** |

## Cost summary

| Section | Cost (₹) |
|---|--:|
| A. Mechanical parts | 2,935 |
| B. Electronic components | 821 |
| C. Fasteners and consumables | 100 |
| **Grand total** | **3,856** |