# GaN FET PMSM Motor Control Test Bench — PCB Hardware

A two-board, 3-phase **GaN-based inverter** for driving a **PMSM / BLDC motor** with Field-Oriented Control (FOC).
The design takes inspiration from Infineon's CoolGaN™ motor-drive evaluation boards (EVAL-MTR-48V150A-GaN), whose user manuals are kept in this folder for reference.

| Board | KiCad project | Revision | Purpose |
|---|---|---|---|
| **Power board** | [`KicadPower/MotorDrive_Power`](KicadPower/MotorDrive_Power.kicad_pro) | **V1.1** | 3-phase GaN half-bridges, gate drivers, current / voltage / temperature sensing, DC-link capacitors |
| **Control board** | [`KicadControlAURIX/MotorDrive_Control_AURIX`](KicadControlAURIX/MotorDrive_Control_AURIX.kicad_pro) | V1.0 | Carrier for the Infineon **AURIX™ TC4D7 Lite kit (A3G)**, logic supply, user I/O, 40-pin link to the power board |

---

## 1. System overview

```mermaid
flowchart LR
    DC[("DC supply<br/>≤ 48 V nominal")] -->|+Vin| PWR

    subgraph CTRL["🧠 Control board — AURIX carrier"]
        direction TB
        JACK["Power jack"] --> BUCK["MIC28515<br/>buck"] --> LDO1["LDK220C<br/>LDO"]
        MCU["AURIX TC4D7<br/>Lite kit"]
        UI["LEDs · Button · POT<br/>UART · 5-pin connectors"]
        UI --- MCU
        LDO1 --> MCU
    end

    subgraph PWR["⚡ Power board — 6-layer"]
        direction TB
        GD["Gate drivers<br/>6× 1EDN7116G"]
        PS["GaN power stage<br/>24× IGB110S101"]
        SNS["Sensing<br/>3× TLE4972 + Vph"]
        TMP["Temp sensors<br/>3× TMP1075"]
        CAP["Bulk caps<br/>DC link"]
        GD --> PS --> SNS
        CAP --- PS
    end

    MCU <==>|"40-pin header<br/>(P_HS/P_LS, IP, VP, OCD, TEMP)"| PWR
    SNS ==>|"Phase R / S / T"| M(("PMSM<br/>motor"))
```

---

## 2. Power board

### 2.1 Schematic hierarchy

The root sheet `MotorDrive_Power.kicad_sch` reuses one sheet per function and instantiates it **three times — once per phase**.
Since V1.1 every instance is named after its phase (`_R`, `_S`, `_T`), and reference designators are unique across the three instances and match the PCB 1:1.

```mermaid
flowchart TD
    ROOT["MotorDrive_Power.kicad_sch<br/>(root: input terminals, TVS SMBJ48A, LED)"]
    ROOT --> CON["Connector<br/>Header 20×2 · LDK220C-R → +3V3_SNS"]
    ROOT --> BULK["Bulk_Caps<br/>6× 100 µF 50 V · 2× 47 µF 50 V · ceramics"]

    ROOT --> GD1["GateDrive_R"] & GD2["GateDrive_S"] & GD3["GateDrive_T"]
    ROOT --> PS1["PowerStage_R"] & PS2["PowerStage_S"] & PS3["PowerStage_T"]
    ROOT --> SN1["Sensing_R"] & SN2["Sensing_S"] & SN3["Sensing_T"]
    ROOT --> TS1["TempSensor_R"] & TS2["TempSensor_S"] & TS3["TempSensor_T"]

    classDef ph fill:#e8f1ff,stroke:#3b6fd8,color:#000
    classDef shared fill:#fff4e0,stroke:#d08a1a,color:#000
    class GD1,GD2,GD3,PS1,PS2,PS3,SN1,SN2,SN3,TS1,TS2,TS3 ph
    class CON,BULK shared
```

### 2.2 One phase leg

Each phase is a half-bridge with **4 paralleled GaN HEMTs on the high side and 4 on the low side** (8 × IGB110S101 per phase, 24 in total). Each switch group has its own single-channel gate driver.

```mermaid
flowchart LR
    MCU_HS["HS_MCU<br/>(PWM)"] --> DRV_HS["1EDN7116G<br/>high-side driver"]
    MCU_LS["LS_MCU<br/>(PWM)"] --> DRV_LS["1EDN7116G<br/>low-side driver"]

    LDO["+10 V → 220 Ω FB → 10 Ω<br/>→ LDK220C-R LDO"] -.supply.-> DRV_LS
    BOOT["SS34 bootstrap (D2–D4) → LDK220C LDO<br/>+ 10 Ω + SS34 (D14–D16) from LS VDD<br/>+ 5.6 V Zener clamp"] -.supply.-> DRV_HS
    LDO -.-> BOOT

    DRV_HS -->|HS gate| HS["High side<br/>4× IGB110S101 ∥"]
    DRV_LS -->|LS gate| LS["Low side<br/>4× IGB110S101 ∥"]

    VIN(["+Vin"]) --- HS
    HS --- SW(("SW node"))
    SW --- LS
    LS --- GND(["GND"])

    SW --> CS["TLE4972-AE35S5<br/>coreless current sensor<br/>(supply via 220 Ω FB + 10 Ω,<br/>3-pin J header with 4.7 kΩ pull-up)"]
    CS -->|Iph_P / Iph_N| OUT1["to MCU (diff.)"]
    CS -->|OCD| OUT2["Over-current flag"]
    SW --> VDIV["Divider"] -->|Vph| OUT3["to MCU ADC"]
    CS --> PHASE(("Phase<br/>R/S/T"))
```

> The PowerStage sheet also carries a note for the alternative part **IGB070S10S1**.

### 2.3 Power tree

```mermaid
flowchart TD
    VIN["+Vin (DC bus, ≤48 V)"] --> TVS["SMBJ48A TVS"]
    VIN --> DCL["DC-link: 6×100 µF + 2×47 µF bulk<br/>+ ceramic decoupling per phase"]
    VIN --> HB["3× GaN half-bridges"]
    P10["+10 V (from control board)"] --> FB["220 Ω ferrite bead + 10 Ω<br/>per phase"] --> LDOL["LDK220C-R<br/>low-side driver"]
    FB -.SS34 bootstrap.-> LDOH["LDK220C<br/>high-side driver (floating)"]
    LDOL -.10 Ω + SS34.-> LDOH
    P10 --> LDOC["LDK220C-R (Connector sheet)"] --> P33S["+3V3_SNS"] --> FBS["220 Ω FB + 10 Ω<br/>per sensor"] --> CSS["TLE4972 current sensors"]
    P33["+3V3 (from control board)"] --> TMPS["TMP1075 / logic"]
```

### 2.4 Signals on the 40-pin board-to-board header

| Signal | Count | Direction (power board) | Description |
|---|---|---|---|
| `P_HS[1..3]` | 3 | in | High-side PWM per phase |
| `P_LS[1..3]` | 3 | in | Low-side PWM per phase |
| `IP_P[1..3]`, `IP_N[1..3]` | 6 | out | Differential phase-current outputs (TLE4972) |
| `VP[1..3]` | 3 | out | Phase-voltage sense |
| `OCD` | 1 | bidir | Wired over-current detect from current sensors |
| `{Temp}` (SCL, SDA) | bus | passive | I²C bus to the three TMP1075 sensors (A0–A2 address straps); the ALERT pins are not used |
| `+Vin`, `+10V`, `+3V3`, `GND` | — | power | Supply rails |

Dedicated KiCad net classes exist for `P_HS`, `P_LS`, `IP_P`, `IP_N`, `VP` (with a 100 Ω tuning profile for the current-sense pairs).

### 2.5 Key components

| Function | Part | Qty |
|---|---|---|
| GaN HEMT, 100 V | Infineon **IGB110S101** (PG-VSON-4) | 24 |
| Gate driver | Infineon **1EDN7116GXTMA1** | 6 |
| Current sensor | Infineon **TLE4972-AE35S5** (coreless, with OCD) | 3 |
| Temperature sensor | TI **TMP1075DGKR** (I²C) | 3 |
| LDO | ST **LDK220C** (high-side drivers) / **LDK220C-R** (low-side drivers, +3V3_SNS) | 3 / 4 |
| Driver-supply diode | SS34: D2–D4 bootstrap from the +10 V node, D14–D16 from the low-side driver supply via 10 Ω | 6 |
| Driver-supply clamp | 5.6 V Zener | 6 |
| Ferrite bead | 220 Ω, 0805 (FB1–FB3 sensor supply, FB4–FB6 +10 V driver supply) | 6 |
| Gate resistor | 0R5, 0603 (one per GaN FET) | 24 |
| Input TVS | SMBJ48A | 1 |
| Bulk capacitors | 100 µF 50 V / 47 µF 50 V | 6 / 2 |
| DC-link ceramics | 100 nF / 2.2 µF / 4.7 µF | 84 / 27 / 27 |
| Current-sensor header | `Conn_01x03` (J1–J3) with 4.7 kΩ pull-up to +3V3_SNS | 3 |

```mermaid
pie showData title Power board — main active devices
    "GaN FETs (IGB110S101)" : 24
    "Gate drivers (1EDN7116G)" : 6
    "LDOs (LDK220C)" : 7
    "Current sensors (TLE4972)" : 3
    "Temp sensors (TMP1075)" : 3
```

### 2.6 PCB

| Parameter | Value |
|---|---|
| Size | **91 × 71 mm** |
| Copper layers | **6** (F.Cu, In1–In4, B.Cu) |
| Board thickness | ≈ 1.56 mm |
| Footprints | 337 |
| Vias / track segments / zones | 1468 / 860 / 35 |
| Default rules | 0.2 mm track, 0.1 mm clearance, 0.6/0.3 mm via |

```text
   ┌──────────────── 6-layer stack ────────────────┐
   │ F.Cu   ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │  GaN FETs, drivers, power copper
   │ In1.Cu ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
   │ In2.Cu ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │  inner planes / power-loop return
   │ In3.Cu ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
   │ In4.Cu ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
   │ B.Cu   ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │
   └────────────────────── ≈1.56 mm ───────────────┘
```

The GaN FETs are bottom-side cooled: their heat leaves through filled and capped thermal vias in two bands on the bottom side, under the low-side row (y ≈ 95–100 mm) and the high-side row (y ≈ 108–113 mm). A heatsink needs an **electrically insulating** thermal pad, because the bottom copper carries +Vin, the phase nodes and PGND. The board has **no mounting holes**.

### 2.7 Verification status (V1.1)

| Check | Result |
|---|---|
| ERC | **0 errors**. The 639 remaining warnings are Altium-import leftovers: `RezaLIB` is not in the library tables (symbols are embedded) and endpoints are off-grid. |
| Schematic ↔ PCB parity | **0 issues**; all 337 footprints and their values/footprints match |
| DRC: unconnected items | **0** |
| DRC: shorts / copper clearance | **0** |
| DRC: remaining warnings | Silkscreen / text size, missing `RezaLIB` footprint library, 6 narrow copper necks (smallest 0.043 mm on +Vin near C130), 2 dangling tracks |

> In V1.1 the DRC severities for **clearance** and **courtyard overlap** are set to *ignore* in the project file. Set them back to *error* before running a final check for fabrication.

---

## 3. Control board (AURIX carrier)

```mermaid
flowchart TD
    ROOT["MotorDrive_Control_AURIX.kicad_sch"] --> PSU["PSU sheet"]
    ROOT --> CTL["Control sheet"]

    PSU --> J["Power jack"] --> T["SMBJ10A TVS"] --> B["MIC28515T-E/PHA<br/>sync. buck + inductor<br/>220 µF / 47 µF"] --> L["LDK220C-R LDO"]

    CTL --> HDR["Header 20×2<br/>→ power board"]
    CTL --> KIT["AURIX TC4D7 Lite kit pins<br/>P00 · P03 · P15 · P16 · P20–P23 · P32 · P33<br/>AN0–AN21 · /PORST · /ESR0-1"]
    CTL --> IO["4× LED · Button · POT<br/>UART TX/RX · 2× 5-pin conn · 4-pin conn<br/>3-pin SMD jumper"]
```

| Parameter | Value |
|---|---|
| Size | **145.9 × 100 mm** |
| Copper layers | 2 |
| Board thickness | ≈ 1.69 mm |
| Footprints | 114 |
| Vias / track segments / zones | 431 / 720 / 7 |

---

## 4. Repository layout

```text
MotorControl_TB_PCB/
├── README.md
├── KicadPower/                    # Power board (KiCad)
│   ├── MotorDrive_Power.kicad_pro/.kicad_sch/.kicad_pcb/.kicad_dru
│   ├── PowerStage.kicad_sch       # 8× GaN per phase
│   ├── GateDrive.kicad_sch        # 2× 1EDN7116G per phase
│   ├── Sensing.kicad_sch          # TLE4972 + phase voltage
│   ├── TempSensor.kicad_sch       # TMP1075
│   ├── Bulk_Caps.kicad_sch
│   ├── Connector.kicad_sch        # 40-pin link to control board
│   ├── MotorDrive_Power.csv       # early BOM export (V1.0, outdated)
│   └── Lib/                       # 1EDN7116GXTMA1 symbol + footprint
├── KicadControlAURIX/             # Control board (KiCad)
│   ├── MotorDrive_Control_AURIX.*
│   ├── PSU.kicad_sch / Control.kicad_sch
│   └── AURIX A3G TC4D7 Lite kit user guide (PDF)
├── Tags/                          # Released packages: Power_V1.0.zip, control_V1.0.zip
└── Infineon CoolGaN eval-board user manuals (PDF)
```

---

## 5. Project timeline & current status

```mermaid
timeline
    title Development history
    2026-04-02 : Initial commit
               : Migration to KiCad and fixes
    2026-04-03 : New G-series gate driver (1EDN7116G) integrated
    2026-04-05 : Control board routed
               : V1.0 sent for manufacturing
    2026-06-22 : Reference PDFs added
    2026-10-24 : Power board rework after V1.0 started
    2026-12-08 : Power board V1.1 finished and checked
```

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Schematic
    Schematic --> Layout
    Layout --> V1_0_Fab: Apr 2026
    V1_0_Fab --> Rework: Oct 2026
    Rework --> V1_1_Checked: Dec 2026
    V1_1_Checked --> V1_1_Fab: next
    V1_1_Fab --> Bring_up
    Bring_up --> FOC_tests
    note right of V1_1_Checked
        Current state: power board V1.1
        ERC / DRC / parity clean
    end note
```

### Status checklist

- [x] Power-board schematic (3-phase, hierarchical)
- [x] Control-board schematic (AURIX carrier + PSU)
- [x] Both PCBs laid out
- [x] **V1.0** released to manufacturing — packages in [`Tags/`](Tags)
- [x] **Power board V1.1** finished and checked
- [ ] Tag V1.1 and add a release package to [`Tags/`](Tags)
- [ ] Order V1.1
- [ ] Board bring-up: supplies, gate drive, sensor calibration
- [ ] FOC firmware on the AURIX and motor tests

### 5.1 Power board — changes in V1.1

**V1.0 issues fixed in V1.1**

| Key | Issue found in V1.0 | Area |
|---|---|---|
| MDP-1 | No 3.3 V input | Both |
| MDP-2 | A diode was needed between the low-side and high-side BST (instead of a resistor) | Both |
| MDP-3 | The SMD jumper on the OCD pin was wrong and has been removed | Both |
| MDP-4 | A pull-up jumper was needed on the OCD pin for sensor programming | Both |
| MDP-6 | The header now carries OCD2, AOUT and VDD for programming, instead of Vin | Both |
| MDP-8 | Wrong LinkedIn QR code | PCB |

**Still open from V1.0** (not addressed in V1.1)

| Key | Issue | Area |
|---|---|---|
| MDP-5 | The power layer needs to be the first layer underneath the coreless current sensors | PCB |
| MDP-7 | A test point on the SW node of each phase, for current calibration | PCB |

**Schematic**
- Sensing: the 3-pin SMD jumper and 2-pin header were replaced by a `Conn_01x03` (J1–J3) with 4.7 kΩ / 10 Ω.
- GateDrive: the SS34 diodes now use a library symbol. Each phase has a ferrite bead + 10 Ω filter from +10 V and an LDK220C-R for the low-side driver. The high-side driver gets an SS34 bootstrap into an LDK220C, plus 10 Ω + SS34 from the low-side driver supply, with a 5.6 V Zener clamp.
- Sensing: each TLE4972 supply gets a 220 Ω ferrite bead + 10 Ω filter from +3V3_SNS.
- 6 footprints fewer than V1.0 (343 → 337).
- Hierarchical sheets were renamed per phase (`GateDrive_R/S/T`, `PowerStage_R/S/T`, `Sensing_R/S/T`, `TempSensor_R/S/T`, `Connector`, `Bulk_Caps`). Before, the `U_*` names didn't follow the phases.
- Duplicate reference designators across the three phase instances were fixed. References now match the PCB 1:1.
- Part values replaced the Altium placeholders ("Res SMD", "Cap SMD", …) on 221 parts, for example 0R5, 1nF, 100nF, 2.2µF, 4.7µF, 6.8nF, 10pF, 180K, 10K, 100K, 0R and 220R.
- Footprint links now carry the library prefix (`RezaLIB:…`, `1EDN7116GXTMA1:…`).
- Gate nets are named `HS` / `LS`, matching the hierarchical labels. Before, `G_HS_x` / `G_LS_x` labels sat on the same net.
- The temperature I²C bus uses one consistent `{Temp}` bus name, and the unused TMP1075 ALERT wiring was removed.
- ERC cleanup:
  - Pin types corrected: TLE4972 OCD is open-collector and VREF is an output; the LDK220 OUT pin is a power output.
  - No-connect flags added on the unused driver CF± and BST pins.
  - PWR_FLAGs added on the off-board supplies.

**PCB**
- Re-routed after V1.0, with net classes for `P_HS`, `P_LS`, `IP_P`, `IP_N`, `VP`.
- J1–J3 (current-sensor headers) moved to the board edge. The J1 sense routing was fixed: /IP_P1 crossed R62, and R62 wasn't connected to J1 pin 1.
- DC-link bulk caps C187–C192 moved together with their vias. Their PGND copper on inner layer 4 was moved to stay connected.
- IC6 (phase S high-side driver): the copper on the bootstrap pin had the wrong net, which shorted the bootstrap supply to `/Phase_S`.
- IC5 / IC6: the HS copper now covers driver pin 7, as on IC7.
- A +Vin via that shorted `+3V3_SNS` was removed.
- Bootstrap caps C194 / C196 / C200 / C202 were moved 0.15 mm to meet copper clearance, matching phase S.

### 5.2 Open items before ordering V1.1

- [ ] MDP-5: put the power layer directly under the coreless current sensors (TLE4972).
- [ ] MDP-7: add a test point on the SW node of each phase for current calibration.

- [ ] **Heatsink:** 12 bottom-side parts still sit at the edge of or inside the FET heat bands: D14–D16, R59–R61 and R41–R43, and the ferrite beads FB4–FB6, which are fully under the high-side row. Move them into the strip between the FET rows (y ≈ 100–108 mm) if a flat bottom heatsink is planned. Consider adding mounting holes.
- [ ] **LDK220 order codes:** the ADJ pins are floating, so U4 must be a fixed 3.3 V part and U5–U10 fixed ~5 V parts. Check the ST order codes; U5–U7 show `LDK220C` while their MPN field says `LDK220C-R`.
- [ ] **Net-class patterns** (`P_LS1`, `IP_P1`, …) have no leading `/` while the nets are named `/P_LS1`, …, so the rules may not apply. `P_HS` / `P_LS` are also assigned to two classes.
- [ ] The high-side driver supply has two paths populated: the SS34 bootstrap into the LDK220C (D2–D4), and 10 Ω + SS34 straight from the low-side driver supply (R59–R61, D14–D16). Confirm both are intended.
- [ ] Turn the DRC severities for clearance and courtyard overlap back to *error* and re-check.
- [ ] DC-link ceramic values carry no voltage rating; terminal blocks P4/P5/P7–P9 still have the generic value "Connector"; title blocks are empty.

---

## 6. Tools & references

- **KiCad** (projects migrated from Altium; most parts come from the `RezaLIB` library)
- Infineon *EVAL-MTR-48V150A-GaN* user manual
- Infineon *FOC motor-drive evaluation board based on CoolGaN™ transistors* user manual
- Infineon *KIT_A3G_TC4D7_LITE* user guide (in `KicadControlAURIX/`)
