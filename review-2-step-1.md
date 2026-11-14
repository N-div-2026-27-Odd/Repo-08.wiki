# Step 1: Components and Dimensions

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

![Complete circuit diagram](images/6.2.4_complete_circuit.jpeg)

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