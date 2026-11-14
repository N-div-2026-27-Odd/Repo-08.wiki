# 6. VIRTUAL IMPLEMENTATION

This section presents the virtual implementation of the automatic paper cup crusher. It covers the 3D model, circuit diagram, flowchart and Bill of Materials of each subsystem and of the entire assembled system, followed by the mechanisms, resource specifications and the final 3D model.

| Section | Title | Contents |
|:---:|---|---|
| 6.1 | 3D MODELING | Image of the 3D modeling of each subsystem and assembly of the entire system |
| 6.2 | CIRCUIT DIAGRAM | Circuit diagram of each subsystem and assembly of the entire system |
| 6.3 | FLOW CHART | Flow chart of each subsystem and assembly of the entire system |
| 6.4 | BILLS OF MATERIALS (BOM) | BOM of each subsystem and assembly of the entire system |
| 6.5 | MECHANISMS AND RESOURCE SPECIFICATIONS | Working mechanisms and resources used |
| 6.6 | 3D MODEL | Final 3D model and Onshape link |





# 6.1 modeling

**Design 1: Automatic Roller-Based Cup Crusher**, with 2D shape of each component. All dimensions are in centimetres (cm).

| # | 2D Shape | Part | Qty | Proposed dimensions (cm) | Material |
|:-:|:-:|---|:-:|---|---|
| 1 | <img width="195" height="117" alt="Screenshot 2026-11-14 103752" src="https://github.com/user-attachments/assets/1f9fb47a-1146-48cd-bbc1-5ed6ab2faeb4" />| Hopper (tapered box) | 1 | Top opening 20 × 16, bottom opening 9 × 9, height 12, 0.2 cm sheet | Mild steel / acrylic |
| 2 | <img width="222" height="117" alt="Screenshot 2026-11-14 103803" src="https://github.com/user-attachments/assets/8d3e3fae-9685-48ca-8262-910209c35f8b" />| Inlet chute (cylinder on hopper) | 1 | Ø8.5 × 6 long | Mild steel / PVC |
| 3 | <img width="237" height="116" alt="Screenshot 2026-11-14 103826" src="https://github.com/user-attachments/assets/d7f6cf50-3dc1-401e-a748-739484941f92" />| Crushing roller | 2 | Ø6 × 15 long, with shaft Ø1.2 × 22 | Mild steel / aluminium |
| 4 | <img width="212" height="117" alt="Screenshot 2026-11-14 103834" src="https://github.com/user-attachments/assets/be2a7ad2-f9d8-4778-ad05-833a3723aadf" />| Roller teeth / ridges | 8 per roller | 0.3 cm high × 0.3 cm wide, along the length | Welded or machined |
| 5 | <img width="181" height="112" alt="Screenshot 2026-11-14 103845" src="https://github.com/user-attachments/assets/aa63aba5-4e8e-400a-a846-d202bd3da424" />| Roller gears (meshing pair) | 2 | Module 0.15, 24 teeth, Ø3.6 pitch circle, 1 thick, Ø1.2 bore | Nylon / steel |
| 6 | <img width="137" height="120" alt="Screenshot 2026-11-14 103911" src="https://github.com/user-attachments/assets/a2ab8d15-0505-4fa6-86cb-1e5c0b3c8fb7" />| Frame, vertical legs | 4 | 2.5 × 2.5 square tube × 35 | MS square tube |
| 7 | <img width="232" height="121" alt="Screenshot 2026-11-14 103923" src="https://github.com/user-attachments/assets/fa29f517-7b44-4ea6-b523-a665740333f9" />| Frame, horizontal rails | 8 | 2.5 × 2.5 × 30 (front/back, 4 pcs) and 2.5 × 2.5 × 20 (sides, 4 pcs) | MS square tube |
| 8 | <img width="182" height="116" alt="Screenshot 2026-11-14 103937" src="https://github.com/user-attachments/assets/821dc4be-ff34-4c22-93c0-70b6d5a9f967" />| Roller mounting plates | 2 | 20 × 12 × 0.5, two Ø2.8 bearing seats at 6.1 centres, 4 holes Ø0.6 | MS plate |
| 9 | <img width="206" height="117" alt="Screenshot 2026-11-14 103944" src="https://github.com/user-attachments/assets/9937d1f7-78a7-4949-9ac0-9e3271603ffc" />| Bearings | 4 | 6001 type: 1.2 ID × 2.8 OD × 0.8 wide | Standard (bought) |
| 10 | <img width="206" height="120" alt="Screenshot 2026-11-14 103951" src="https://github.com/user-attachments/assets/2b1e9e57-9dfe-4ff8-b883-19165f277fe0" />| Motor mount bracket | 1 | 8 × 6 × 0.4 L-bracket, 2 holes Ø0.5 | MS |
| 11 | <img width="242" height="117" alt="Screenshot 2026-11-14 104002" src="https://github.com/user-attachments/assets/a9c6680b-eb1c-410c-acfb-01ef7a1b560c" />| DC geared motor | 1 | Ø3.7 × 7 body, 0.6 cm shaft, 12 V, 60 rpm | Bought |
| 12 | <img width="158" height="115" alt="Screenshot 2026-11-14 104049" src="https://github.com/user-attachments/assets/2c635f11-b566-49c0-ae7f-28e4f14616b4" />| Collection box (drawer) | 1 | 25 × 17 × 9 | Sheet / pl|
| 13 | <img width="167" height="115" alt="Screenshot 2026-11-14 104153" src="https://github.com/user-attachments/assets/ffabee8a-9208-4141-8b42-6ab88874ad12" />| IR sensor bracket | 1 | 3 × 2 × 0.2 | MS |
| 14 | <img width="160" height="115" alt="Screenshot 2026-11-14 104202" src="https://github.com/user-attachments/assets/b2716921-cfe9-4dd4-ba6d-48a1257dc042" />| Control panel box | 1 | 8 × 6 × 4, 2 button holes Ø1.6, 2 LED holes Ø0.5 | ABS enclosure |
| 15 | <img width="145" height="112" alt="Screenshot 2026-11-14 104210" src="https://github.com/user-attachments/assets/2f691943-1456-4f22-9a92-e16ebe6fe5fa" />| Side cover | 2 | 30 × 25 × 0.3 | Acrylic / sheet |

## 6.2 CIRCUIT DIAGRAM

![Complete circuit diagram]

<img width="832" height="552" alt="Screenshot 2026-11-14 113956" src="https://github.com/user-attachments/assets/bfd24a6d-674d-48a0-89d4-d036969c4d05" />


*Fig 6.2: Circuit diagram of the entire system.*

| Block | Components |
|---|---|
| Control | ESP32 |
| Inputs | IR sensor 1 (cup detect), IR sensor 2 (bin full), START button, STOP button |
| Power and drive | 5 V supply, L298N motor driver, DC geared motor |
| Outputs | Green LED (running), Red LED (bin full / fault), Buzzer |

## 6.3 FLOW CHART

### 6.3.1 Cup Crushing System

```mermaid
flowchart TD
    A([Start]) --> B{START pressed and cup detected?}
    B -- No --> B
    B -- Yes --> C[Green LED ON]
    C --> D[Run motor through L298N]
    D --> E[Rollers grip and crush cup]
    E --> F{STOP pressed or jam detected?}
    F -- Yes --> G[Stop motor, Red LED ON]
    F -- No --> H[Run for crush time]
    H --> I[Stop motor]
    G --> J([End])
    I --> J
```

### 6.3.2 Assembly of the Entire System

```mermaid
flowchart TD
    A([Power ON]) --> B[Initialise ESP32, sensors, motor driver]
    B --> C{Bin full?}
    C -- Yes --> D[Buzzer and Red LED ON, motor locked]
    D --> C
    C -- No --> E{START pressed?}
    E -- No --> E
    E -- Yes --> F{Cup detected?}
    F -- No --> F
    F -- Yes --> G[Green LED ON, motor ON]
    G --> H[Cup crushed by gear rollers]
    H --> I[Crushed cup drops into drawer]
    I --> J[Motor OFF, Green LED OFF]
    J --> K{STOP pressed?}
    K -- No --> C
    K -- Yes --> L([System halted])
```

## 6.4 BILLS OF MATERIALS (BOM)

### 6.4.1 Cup Feeding System

| Item | Component | Qty | Type | Specification | Cost (₹) |
|:---:|---|:---:|---|---|---:|
| 1 | Hopper | 1 | Custom | Tapered funnel, sheet metal / acrylic | 150 |
| 2 | IR sensor | 1 | Standard | IR obstacle sensor, 3.3–5 V | 60 |
| | **Subtotal** | | | | **210** |

### 6.4.2 Cup Crushing System

| Item | Component | Qty | Type | Specification | Cost (₹) |
|:---:|---|:---:|---|---|---:|
| 1 | Gear roller | 2 | Custom | Toothed roller, 3D printed | 300 |
| 2 | Roller shaft | 2 | Standard | Steel rod | 150 |
| 3 | Bearing | 4 | Standard | Matched to shaft diameter | 200 |
| 4 | DC geared motor | 1 | Standard | Geared motor, rated for the supply voltage | 350 |
| 5 | Motor mount bracket | 1 | Custom | Side bracket on frame | 100 |
| 6 | L298N motor driver | 1 | Standard | Dual H-bridge | 180 |
| | **Subtotal** | | | | **1,280** |

### 6.4.3 Waste Collection System

| Item | Component | Qty | Type | Specification | Cost (₹) |
|:---:|---|:---:|---|---|---:|
| 1 | Perforated guide plate | 1 | Custom | Drilled plate, as per CAD | 200 |
| 2 | Collection drawer | 1 | Custom | Sheet metal / acrylic box | 250 |
| 3 | Drawer handle | 1 | Standard | Metal pull handle | 40 |
| 4 | IR sensor (bin full) | 1 | Standard | IR obstacle sensor | 60 |
| 5 | Buzzer | 1 | Standard | Active buzzer | 20 |
| 6 | Red LED + resistor | 1 | Standard | 5 mm LED, 220 Ω | 15 |
| | **Subtotal** | | | | **585** |

### 6.4.4 Control Panel and Frame (Common)

| Item | Component | Qty | Type | Specification | Cost (₹) |
|:---:|---|:---:|---|---|---:|
| 1 | Main frame | 1 | Custom | Square tube frame, 3-tier | 700 |
| 2 | Leveling feet | 4 | Standard | Rubber feet | 60 |
| 3 | Control panel box | 1 | Custom | Side-mounted enclosure | 100 |
| 4 | ESP32 DevKit | 1 | Standard | 30-pin ESP32 | 400 |
| 5 | Push button (START / STOP) | 2 | Standard | Tactile switch | 20 |
| 6 | Green LED + resistor | 1 | Standard | 5 mm LED, 220 Ω | 15 |
| 7 | Pull-down resistor | 2 | Standard | 10 kΩ | 10 |
| 8 | Power supply | 1 | Standard | DC adapter, as per motor rating | 250 |
| 9 | Jumper wires | 1 set | Standard | — | 80 |
| 10 | Fasteners | 1 set | Standard | M4 / M5 nuts and bolts | 100 |
| | **Subtotal** | | | | **1,735** |

### 6.4.5 Assembly of the Entire System (Summary)

| Subsystem | Cost (₹) |
|---|---:|
| Cup feeding | 210 |
| Cup crushing | 1,280 |
| Waste collection | 585 |
| Control panel and frame | 1,735 |
| **Total** | **3,810** |

*Costs are approximate and the total is within the ₹4,000 budget.*

## 6.5 MECHANISMS AND RESOURCE SPECIFICATIONS

### 6.5.1 Mechanisms

- **Feeding:** cups slide down the tapered hopper by gravity, and an IR sensor detects each cup.
- **Crushing:** a DC geared motor turns two toothed rollers in opposite directions, which grip and crush the cup.
- **Collection:** crushed cups drop through the perforated plate into a pull-out drawer. An IR sensor and buzzer indicate when it is full.

### 6.5.2 Resource Specifications

| Resource | Specification |
|---|---|
| Controller | ESP32 |
| Actuator | DC geared motor with L298N driver |
| Sensors | 2 × IR obstacle sensors |
| Power supply | DC adapter, as per motor rating |
| Software | Onshape (3D CAD), Tinkercad (circuit), Arduino IDE |