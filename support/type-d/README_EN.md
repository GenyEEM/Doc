# GENY Energy Meter Test Bench — Comprehensive Repair & Commissioning Guide

> **Language / 语言**：English | [中文版 (README.md)](./README.md) | [← Back to Support Index](../README.md)

> This document consolidates all 21 PDF troubleshooting guides and supporting notes under `support/type-d/` in the [`GenyEEM/Doc`](https://github.com/GenyEEM/Doc.git) repository. It covers installation, safety protection, fault diagnosis, board-level testing, component replacement, and parameter calibration for **YC-1893D** and compatible GENY Type-D energy meter test benches.

---

## Table of Contents

1. [Overview & Required Tools](#1-overview--required-tools)
2. [Safety Precautions & Power Supply Requirements](#2-safety-precautions--power-supply-requirements)
3. [System Architecture, Core PCBs & Indicator Locations](#3-system-architecture-core-pcbs--indicator-locations)
4. [Quick Fault Diagnosis & Troubleshooting Table](#4-quick-fault-diagnosis--troubleshooting-table)
5. [Component-Level Inspection & Repair Procedures](#5-component-level-inspection--repair-procedures)
6. [Parameter Adjustment & Calibration](#6-parameter-adjustment--calibration)
7. [VFD Keypad & Error Display Operations](#7-vfd-keypad--error-display-operations)
8. [Original Document Errata & Missing File Numbers](#8-original-document-errata--missing-file-numbers)
9. [Appendix: Source File Index](#9-appendix-source-file-index)

---

## 1. Overview & Required Tools

- **Typical Model**: `YC-1893D` meter test bench (including single-phase 48-position and three-phase 12-position configurations)
- **Reference Standard Meter**: `SZ-03A-K6` Multi-Function Standard Meter
- **VFD Display Model**: `MTB1001`
- **Recommended Tools & Consumables**:
  - True-RMS digital multimeter (e.g., `FLUKE 15B` / `FLUKE 117C`, AC/DC voltage & diode/`audion` mode, with alligator clip leads)
  - Oscilloscope (e.g., `MATRIX OSCILLOSCOPE MOS-620CH`, `20MHz`)
  - **`100–200W` incandescent light bulb** with socket (for AC mains current-limiting protection and voltage-switching checks)
  - Dedicated 3-button debugging keypad (`Keypad v2.8`, 6-pin connector)
  - Potentiometer adjustment tool, screwdrivers, wire labels/tape, and camera for wiring documentation

---

## 2. Safety Precautions & Power Supply Requirements

> [!CAUTION]
> **Electric Shock Hazard**: After powering off the test bench, residual stored energy remains on the radiator's `±30V` and `±50V` terminals. **Always discharge the terminals before disconnecting wires or removing a radiator.**

> [!IMPORTANT]
> **Critical Protection Rules**:
> 1. Before removing/swapping any board or troubleshooting an unknown fault, **connect a `200W` incandescent lamp in series with the AC power supply** (`file17` / `file24`).
> 2. When configuring a `YC01-003-158` PCB via the keypad, **strictly do NOT raise voltage or current before entering Step 4** (`file23`).
> 3. Ensure three-phase synchronization signals (`IN/OUT`) on the `158` PCBs are set correctly (A/C=`IN`, B=`OUT`). Incorrect sync settings can damage the `158` PCB (`file23`).
> 4. When adjusting the quiescent point, the DC voltage between the transistor base and `JD11`/`JD12` **must NOT exceed `±0.50V`** (`file20`).

### 2.1 Power Supply Cable Requirements

Source: [Power supply requirement of test bench.md](./Power%20supply%20requirement%20of%20test%20bench.md)

| Test Bench Configuration | Recommended Cable Specification |
| --- | --- |
| Single-phase 48 positions | **`5 × 1.5 mm²`** |
| Three-phase 12 positions | **`5 × 4 mm²`** |

- **Wire Color Definition**: A (Grey), B (Coffee/Brown), C (Dark/Black), Neutral (Blue), Earth/PE (Green & Yellow).

### 2.2 Series `200W` Lamp Protection Setup

Source: [file17：In serial a lamp for protection.pdf](./file17%EF%BC%9AIn%20serial%20a%20lamp%20for%20protection.pdf)

On the **power supply side**, phases `A`, `B`, and `C` are shorted together to `L` (red wire), and `N` connects to `N`. On the **test bench side**, two terminal layouts exist:

| Wiring Type | Terminal Order (Bottom → Top) | Test Bench Wire Colors | Where to Wire the `200W` Lamp |
| --- | --- | --- | --- |
| **Type 1** | `A`, `B`, `C`, `N`, `Nt/z`, `GND` | A Yellow, B Green, C Red, N/Nt/z/GND Black | **In series between `N` and `Nt/z`** |
| **Type 2** | `A`, `B`, `C`, `N`, `GND`, `NT2`, `NT1` | A Yellow, B Green, C Red, N/GND/NT2/NT1 Black | **In series between `NT1` and `NT2`** |

**Test Run Criteria**:
1. **Power-on check**: Normally, the bulb flashes bright for **`1–2` seconds**, then dims. If the bulb **stays continuously bright**, a **short circuit** exists inside the bench — do not remove the lamp.
2. **Gradual ramp-up**: After clearing any short circuit, keep the lamp in series and limit output to a maximum of **`220V` / `1A`**, stepping up **`10%` → `50%` → `100%`**. Brightness should increase proportionally with output.

---

## 3. System Architecture, Core PCBs & Indicator Locations

### 3.1 Signal Flow Overview

```mermaid
flowchart LR
    PC["PC / VFD (MTB1001)"] <--> COMM["Comm PCB YC01-003-143"]
    COMM <--> MB["Mainboard YC01-003-158-4"]
    KP["Keypad (v2.8)"] --> MB
    MB -- "Sine wave / Overload" --> B187["Driver/Protection YC01-003-187"]
    B187 --> B190["Power/Amp YC01-003-190 / 193"]
    B190 --> PAU["Radiator Power Stage (TTC5200 / TTA1943)"]
    MB -- "16pin Auto Control" --> B131["Auto Control YC01-003-131-2"]
    B131 --> B130["Relay Board YC01-003-130-2"]
    PAU --> OUT["Meter Positions / Matching Relay"]
    B130 --> OUT
    OUT -- "4pin Sampling Feedback" --> MB
```

### 3.2 Core PCBs Summary

| PCB Code | Name / Role | Key Notes |
| --- | --- | --- |
| `YC01-003-158(-4)` | Mainboard / Generation feedback board | Three-phase IDs: A=`220`, B=`221`, C=`222`; Sync: A/C=`IN`, B=`OUT`; hosts `L300`/`L100`/`L901` & buzzer `SP901` |
| `YC01-003-187` | Driver & overload protection board | Mounted above radiator; potentiometers `W1 (500Ω)` (voltage), `W2 (500Ω)` (current); silkscreens `U327/U328/UOUT`, `A327/A328/AOUT` |
| `YC01-003-190` | Power supply / amplifier PCB | Check connectors and rectifier bridge diodes when bench fails to power on |
| `YC01-003-193A/B` | Power amplifier resistor/transistor PCB | Houses `50W0.4ΩJ` aluminum resistors, `5W0.1ΩJ` / `5W0.11ΩJ` cement resistors, and `TTC5200`/`TTA1943` transistors |
| `YC01-003-131(-2)` | Automatic control / gain board | Must align left edge & center screw hole with `130-2`; hosts `L1` & buzzer `SP` |
| `YC01-003-130(-2)` | Relay board (range switching) | Most complex wiring — photograph and label before replacing; silkscreens `U0`, `P57.7V`, `S57.7V`, `K3/K4/K10/K15/K2A` |
| `YC01-003-143` | Communication PCB | Two LEDs blink together when receiving orders from VFD/PC |
| `YC01-081` | Relay control board | Check when the rack yellow indicator stays off |

### 3.3 `YC01-003-158-4` (2012.07.16) Connector Layout

Source: [file23](./file23%EF%BC%9AKeypad%20user%20manual%EF%BC%88Three%20phase%20158PCB%20replace%EF%BC%89v.2.8.4.pdf), p. 27

- **Top edge (right side in original photo)**:
  - `12pins voltage sine wave output`
  - `6pins DC±63V power supply`
  - `12pins current sine wave output`
  - `8pins amplifier power supply AC26V DC38V`
- **Right edge (top side in original photo)**:
  - `Overloaded protection 1&2` (×2 small connectors)
  - `10pins D/A power supply DC5V DC±12V`
- **Left edge (bottom side in original photo)**:
  - `16pins automatic control wire` (to `131` PCB)
  - `4pins voltage and current sampling wire`
- **Bottom edge (left side in original photo, near `da3-2.8` / `da7-0.01°` chip)**:
  - `Communication` (ribbon cable)
  - `keypad` (**6-pin** debugging keypad header)
  - `Communication 1&2` (×2 small connectors)

### 3.4 Indicator Lights & Buzzer Locations

Source: [file1：Indicaton light location of Test bench.pdf](./file1%EF%BC%9AIndicaton%20light%20location%20of%20Test%20bench.pdf)

| Location | Indicator / Buzzer | Description |
| --- | --- | --- |
| `YC01-003-158-4` bottom-right (left → right) | `L300`, `L100`, `L901` + `SP901` | `L300`: Current D/A or feedback fault; `L100`: Voltage D/A or feedback fault; `L901`: Overload fault (adjacent to black round buzzer `SP901`) |
| `131-2` daughterboard mounted on `YC01-003-130-2` | `L1` + `SP` | Adjacent to black round buzzer (*Note: `file1` p.2 title erroneously reads `YC01-158 PCB`*) |
| Front panel (`YC-1893D`) | Red `OVER LOAD`, Red `POWER` | Adjacent to illuminated red rocker power switch `ON (-)` / `OFF (o)` |
| Rack top signal tower (`NANZHOU LTA-205 W`) | Red (top), Yellow (mid), Green (bottom) | Red: Overload alarm; Yellow: Comm/control or no output; Green: Power OK |

---

## 4. Quick Fault Diagnosis & Troubleshooting Table

### 4.1 Triage Flowchart

```mermaid
flowchart TD
    START["Test Bench Fault"] --> POWER{"Powers on / Green light ON?"}
    POWER -- "No" --> P1["Check E-stop, main switch, fuse, 190 PCB wiring, rectifier bridge, 5V SMPS (file25 Item 6/7/11)"]
    POWER -- "Yes" --> ALARM{"Buzzer + Red / L901 / OVER LOAD?"}
    ALARM -- "Yes" --> A1["Wire 200W lamp in series FIRST (file17)! Isolate faulty phase → check ±30/±50V & switching (file6/7/21) → transistors (file13) → waveforms & 187 PCB (file4/5)"]
    ALARM -- "No" --> LED{"L100 or L300 always ON?"}
    LED -- "Yes" --> L1["L100: voltage path/feedback/131-2/PSU; L300: current open circuit/matching relay/feedback/158 PSU (file3/4/5/6/7/8/9/11/16/18)"]
    LED -- "No" --> YEL{"Yellow light OFF or ON with no output?"}
    YEL -- "OFF" --> Y1["Check 14P/4P cables, 131-2 pin U1, +24V, 081 PCB, 143 comm PCB (file15)"]
    YEL -- "ON, no output" --> Y2["Check 158 PSU (file8) → D/A signal (file16) → transistors (file13) → amplifier fuse"]
```

### 4.2 `YC-1893D` Troubleshooting Matrix

Source: [file25：YC1893D model test bench solution guide book.pdf](./file25%EF%BC%9AYC1893D%20model%20test%20bench%20solution%20guide%20book.pdf)

| Item | Component | Indicator | State | Buzzer | Error Description | Possible Reasons | Solutions (Original Cross-Refs) |
| :---: | --- | --- | --- | --- | --- | --- | --- |
| 1 | `YC01-003-158` | `L100` | Always on | — | Voltage feedback too high; protection triggered | 1. Voltage amp output open<br>2. No voltage feedback<br>3. Voltage range relay faulty<br>4. `131-2` faulty<br>5. Voltage amp PSU faulty<br>6. `158` PSU faulty | 1. Check voltage amp to boost circuit (`file.2` *missing*)<br>2. Check `131` voltage range relay & feedback wire ([`file3`](#57-voltage--current-sampling-feedback-check))<br>3. Check voltage waveform with oscilloscope ([`file4`](#58-mainboard-output-waveform-check))<br>4. Check `158`/`187`/`193` wiring ([`file5`](#52-inter-board-wiring-check-yc01-158--187--190))<br>5. Replace `131-2`<br>6. Check `±50V`/`±30V` & switching ([`file6,7`](#54-radiator-power-supply--30v50v-switching-check))<br>7. Check `158` PSU ([`file8`](#53-mainboard-yc01-003-158-4-power-supply-check)) |
| 2 | `YC01-003-158` | `L300` | Always on | — | Current feedback too high; protection triggered | 1. Current loop open<br>2. Range/matching relay faulty<br>3. Current amp load open<br>4. No current feedback<br>5. `131-2` faulty<br>6. Current amp or `158` PSU faulty | 1. Check meter plugs & rack current terminals ([`file9`](#51-open--short-circuit-check))<br>2. Check current range relay (`file.10` *missing*) or matching relay ([`file11`](#56-matching-relay-check)/[`file18`](#56-matching-relay-check))<br>3. Check amp output open (`file.2` *missing*) & feedback wire (`file.12` *missing*; see [`file3`](#57-voltage--current-sampling-feedback-check))<br>4. Check current waveform with oscilloscope ([`file4`](#58-mainboard-output-waveform-check))<br>5. Check `158`/`187`/`193` wiring ([`file5`](#52-inter-board-wiring-check-yc01-158--187--190))<br>6. Replace `131-2`; check `±50V`/`±30V` & switching ([`file6,7`](#54-radiator-power-supply--30v50v-switching-check))<br>7. Check `158` PSU ([`file8`](#53-mainboard-yc01-003-158-4-power-supply-check)) |
| 3 | `YC01-158` | `L901` | Always on | `SP901` buzzing | Voltage feedback too high; overload protection | 1. Amp PSU faulty<br>2. Amp transistors faulty<br>3. Amp load shorted<br>4. `187` / `131-2` / `158` faulty | 1. Series `100–200W` incandescent lamp first ([`file17`](#22-series-200w-lamp-protection-setup))<br>2. Disconnect voltage/current amp PSU per phase to isolate faulty phase (alarm stops)<br>3. Check `±50V`/`±30V` & switching ([`file6,7`](#54-radiator-power-supply--30v50v-switching-check))<br>4. Check power transistors ([`file13`](#55-power-amplifier-transistor-check))<br>5. Check waveforms with oscilloscope ([`file4`](#58-mainboard-output-waveform-check))<br>6. Check `187` plugs or replace `187`/`131-2`/`158` ([`file5`](#52-inter-board-wiring-check-yc01-158--187--190)) |
| 4 | `YC01-131-2` | `L1` | Always on | `SP` buzzing | Voltage feedback too high | Same as Items 1 & 2 | Same as Items 1 & 2 |
| 5 | `Plate` | `Over-load` | Always on | `SP901` buzzing | Overload protection active | Same as Item 3 | Same as Item 3 |
| 6 | `Plate` | `Power` | Always off | — | Source fuse blown, main switch or E-stop faulty | 1. Indicator bulb dead<br>2. `5V` SMPS faulty<br>3. `190` PCB faulty | Check indicator, `Switching Mode Power Supply`, `190` PCB, fuse, main/E-stop switches, and power transformer |
| 7 | Rack tower | `Green` | Always off | — | Same as Item 6 | Same as Item 6 *(typo in source: Item 5)* | Same as Item 6 |
| 8 | Rack tower | `Yellow` | Always off | — | `131-2` fault or no signal output | 1. `14p`/`4P` wire open<br>2. `131-2` (source typo `YC01-132-2`) pin `U1` no output<br>3. `YC01-081` faulty<br>4. Comm fault | Check `14p`/`4p` plugs (`file.14` *missing*), check `131-2` `U1` output, `+24V`, `081` relay board, and comm PCB ([`file15`](#510-communication-check)) |
| 9 | Rack tower | `Red` | Always on | `SP901` buzzing | Voltage feedback too high | Same as Item 3 | Same as Item 3 |
| 10 | Rack tower | `Yellow` | On | — | No current or voltage output | 1. `158` no D/A output<br>2. Amp fuse blown | 1. Check `158` PSU ([`file8`](#53-mainboard-yc01-003-158-4-power-supply-check))<br>2. Check D/A signals ([`file16`](#59-da-output-signal-check))<br>3. Check amp transistors ([`file13`](#55-power-amplifier-transistor-check))<br>4. Replace amp fuse **only after** above checks pass |
| 11 | `Rack` | No display | — | — | Bench cannot power on | 1. `YC01-003-190` loose wiring<br>2. Rectifier bridge diode faulty<br>3. E-stop pressed off | Re-seat `190PCB` connectors; check rectifier diodes individually *(source mis-refs `file.18`)* |

### 4.3 Initial Phase-Swap Troubleshooting

Source: [file24：Initial trouble shuting.pdf](./file24%EF%BC%9AInitial%20trouble%20shuting.pdf)

With a protective lamp wired in series with the AC supply, swap one of the 4 major parts between a **good phase** and the **problem phase** to isolate the fault:

| Component | Replacement Difficulty | Key Notes |
| --- | --- | --- |
| **Radiator** | Low | **Discharge `±30V/±50V` terminals before disconnecting wires** to prevent electric shock. |
| **Mainboard (`YC01-003-158`)** | Low | Each phase has a unique ID (A=`220`, B=`221`, C=`222`). Swapping A and C causes Phase A commands to appear on Phase C of the standard meter. **Return the good board to its original phase** after testing. |
| **Auto Control Board (`YC01-003-131`)** | Medium/Hard | One side of the rear connector is deliberately cut, so it will not sit flush naturally on `130`. Align **both the left edge of `131` & `130` and the center screw hole of `131`**; misalignment causes relay mis-control and open circuits. |
| **Relay Board (`YC01-003-130`)** | Hardest / Time-consuming | Complex wiring — **photograph and label all wires** before removal and compare against a good phase. |

---

## 5. Component-Level Inspection & Repair Procedures

### 5.1 Open & Short Circuit Check

Source: [file9：Test bench open and short circuit check.pdf](./file9%EF%BC%9ATest%20bench%20open%20and%20short%20circuit%20check.pdf)

1. **Tighten tested meter terminals** with a screwdriver (e.g., `5(60)A 220V 50Hz`).
2. **Tighten current output terminals**: check **`IL`** (green) and **`IH`** (red) lugs. (Adjacent small-signal block: `FL`, `GND`, `FH`, `Iov`, `BA`, `PA`, `DA`.)
3. **Check voltage terminals for shorts**: standard voltage sockets are **`UA` (yellow), `UB` (green), `UC` (red), `UN` (black)**. Common mistakes shown in `file9`:
   - Yellow wire mistakenly connected to green terminal;
   - Yellow wire mistakenly connected to black terminal.
   - Ensure upper and lower crimp connectors match one-to-one without crossing.

### 5.2 Inter-Board Wiring Check (`YC01-158 / 187 / 190`)

Source: [file5：Wiring connection check beteween YC01-158,187,190.pdf](./file5%EF%BC%9AWiring%20connection%20check%20beteween%20YC01-158,187,190.pdf)

Verify that all three sets of white ribbon connectors are firmly seated:
1. **`YC01-158` ↔ `YC01-187`**: 2 white connectors on the `158` edge to 2 white connectors on top of `187`.
2. **`YC01-187` ↔ `YC01-190` (top)**: 2 white connectors facing into the radiator assembly (with a red/green 2-pin plug between them).
3. **`YC01-187` ↔ `YC01-190` (side)**: white ribbon connector along the side of the power amplifier (next to the white cement resistors).

### 5.3 Mainboard `YC01-003-158-4` Power Supply Check

Source: [file8：YC01-003-158-4 Power supply check.pdf](./file8%EF%BC%9AYC01-003-158-4%20Power%20supply%20check.pdf)

- **Ground reference**: clip the black multimeter probe to the ground terminal near the lower-center filter capacitors on `YC01-158`.

| Rail Group | Test Point Location | Nominal Value | Measured Reference (`FLUKE 15B`) |
| --- | --- | --- | --- |
| D/A & Feedback PSU | Bottom-left near capacitors & ribbon cable | `DC +12V` | `11.92 V DC` |
| D/A & Feedback PSU | Bottom-left near capacitors & ribbon cable | `DC -12V` | `-12.02 V DC` |
| D/A & Feedback PSU | Bottom-left near capacitors & ribbon cable | `DC +5V` | `04.95 V DC` |
| Waveform Generator PSU | Top-right near white flat ribbon socket | `AC 15V` | `14.42 V AC` |
| Waveform Generator PSU | Top-right near white flat ribbon socket | `AC 25V` | `24.82 V AC` |
| Waveform Generator PSU | Top-right near white flat ribbon socket | `DC +32V` | `31.89 V DC` |
| Mainboard Main PSU | Bottom-right near cable entry | `DC +63V` | `059.2 V DC` |
| Mainboard Main PSU | Bottom-right near cable entry | `DC -63V` | `-059.4 V DC` |

### 5.4 Radiator Power Supply & `±30V/±50V` Switching Check

Sources: [file21](./file21%EF%BC%9ARaidator%20power%20supply%20check.pdf), [file6，7](./file6%EF%BC%8C7%EF%BC%9APower%20amplifier%20%C2%B130V%20and%20%C2%B150V%20power%20interchange%20check.pdf)

#### (1) Radiator DC Supply (`file21`)
Measure across the radiator terminal block (*always verify silkscreen labels, as layouts vary across batches*):

| Terminal | Documented Approx. | Photo Reading (`FLUKE 15B`) |
| --- | --- | --- |
| `DC +30V` | `~ +31V` | `31.37 V DC` |
| `DC -30V` | `~ -31V` | `-31.33 V DC` |
| `DC +50V` | `~ +59V` | `059.0 V DC` |
| `DC -50V` | `~ -57V` | `-057.5 V DC` |

#### (2) `±30V` / `±50V` Power Interchange Check (`file6, 7`)
Inside the amplifier (`YC01-003-193B`), **voltage-amplify** and **current-amplify** sides are symmetric with opposite polarity. End-plate terminals (left → right): `Vout`, `Iout`, `0V`, `+50V`, `+30V`, `-50V`, `-30V`, `N`, `L/GND`.

- **Normal measurement**: black probe to `0V`, red probe to PCB test point (near `5W0.1ΩJ`). Normal load reads `~DC 30V`, rising toward `50V` under heavy load.
- **Voltage-side test**: wire a `200W` light bulb in series with the voltage output and set output to `220V`. If the standard meter stays around **`40V`** instead of `220V`, voltage-side switching is faulty.
- **Current-side test**: leave the current loop **open circuit** and set output to **`1mA`**. If the test point voltage rises steadily toward **`50V`**, current-side switching is working normally.

### 5.5 Power Amplifier Transistor Check

Source: [file13：Power amplifier transistor check.pdf](./file13%EF%BC%9APower%20amplifier%20transistor%20check.pdf)

Set multimeter to **`audion mode` (diode/transistor test)** and check both sections of the radiator (top: **`power source`**, bottom: **`amplifier`**):

| Transistor (per Toshiba spec & `file13` p.2) | Probe Placement (Original Text) | `Power source` | `Amplify` |
| --- | --- | --- | --- |
| **`C5200` (NPN)** | Black probe on middle (`base`) pin | Left **`0.4V`**, Right **`0V`** | Left **`0.4V`**, Right **`0.4V`** |
| **`A1943` (PNP)** | Red probe on middle (`base`) pin | Left **`0.4V`**, Right **`0V`** | Left **`0.4V`**, Right **`0.4V`** |

> [!WARNING]
> **Erratum & Polarity Note**: `file13` p.1 photo labels are swapped (`PNP 5200` / `NPN 1943`). Per standard transistor specs and p.2 of the same PDF, `2SC5200`/`TTC5200` is **NPN** and `2SA1943`/`TTA1943` is **PNP**. Also, the text's probe colors are reversed relative to typical digital multimeters (positive red lead); swap leads if you read `OL`.

### 5.6 Matching Relay Check

Sources: [file11](./file11%EF%BC%9AMatching%20relay%20check.pdf), [file18](./file18%EF%BC%9AMatching-relay%20check.pdf)

- **Relay Model**: `CLION HHC71B` / `JQX-38F`, `40A-AC1`, `DC24V`, `40AMPS 3POLES DT` (located **on top of the power source box**, driven by **`YC01-003-158`**).
- **Principle**: Engages (`on`) only under **heavy load** to switch the radiator/amplifier to a higher supply voltage for extra boost.
- **Switching Threshold** (field test on a 12-position bench with meters installed):
  - Current rises to **`79A`** → switches **`on`**;
  - Current drops to **`76A`** → releases **`off`** (`76A–79A` critical point).
- **Fault Symptoms**:
  - **Engages too early (light load)**: generator heats up excessively even under light load.
  - **Fails to engage (heavy load)**: generator cannot drive all meter positions; voltage/current falls short of setpoint.

### 5.7 Voltage & Current Sampling Feedback Check

Source: [file3：Voltage and current sampling feedback check （update at ：20160223）.pdf](./file3%EF%BC%9AVoltage%20and%20current%20sampling%20feedback%20check%20%EF%BC%88update%20at%20%EF%BC%9A20160223%EF%BC%89.pdf)

- **Tool**: Digital multimeter in **AC voltage mode**.
- **Probes**: black probe to ground pin at bottom-left of `YC01-003-158-4`; red probe near the 4-pin sampling cable header at the top of the board.

| Test Item | Condition | Normal Value | Sample Reading | Notes |
| --- | --- | --- | --- | --- |
| Voltage sampling feedback | Full load | **`AC 1V`** (proportional to output voltage) | `0.976 V AC` | Ensure red voltage sampling terminal block (`220V`, `5V`) inside power box is tightened |
| Current sampling feedback | `5A`, `10A` | **`AC 1.2V`** | — | — |

### 5.8 Mainboard Output Waveform Check

Source: [file4：YC01-003-158-4 PCB current & voltage output wave form check.pdf](./file4%EF%BC%9AYC01-003-158-4%20PCB%20current%20%26%20voltage%20output%20wave%20form%20check.pdf)

- **Tools**: Oscilloscope (`MOS-620CH`) + digital multimeter (AC voltage).
- **Condition**: Normal load **`220V`, `10A`**.

| Test Point | Location | Expected Waveform | Expected Voltage |
| --- | --- | --- | --- |
| Voltage output | Near `12-pin` voltage output header (bottom of `158`) | Clean sine wave | **`~AC 26V`** (measured `26.22 V AC`) |
| Current output | Near right edge of `158` | Clean sine wave | **`~AC 26V`** (similar to voltage point) |

### 5.9 D/A Output Signal Check

Source: [file16：Current & Voltage DA check.pdf](./file16%EF%BC%9ACurrent%20%26%20Voltage%20DA%20check.pdf)

- **Symptom**: Cannot raise voltage/current **with no buzzer sound** (only overload triggers buzzer); `L100` or `L300` may be lit. Also verify radiator `±30V/±50V`.
- **Condition**: Raise power source to **`220V, 1A`**.
- **Shared Ground**: black probe to **`JD11` or `JD12`** (near `X04` / `LAD1` / `LB01`).

| Test Item | Test Point Area | Normal AC | Normal DC | Sample Reading |
| --- | --- | --- | --- | --- |
| Voltage D/A | Near `RA01` / `CA01` / `ICAD1` | **`~1.2 V AC`** | **`~0 V DC`** | `1.026 V AC` / `-0.007 V DC` |
| Current D/A | Near `CB03` / `RB03` / `IC301` | **`~1.2 V AC`** | **`~0 V DC`** | `1.183 V AC` / `-0.006 V DC` |

**Feedback Form Template**:

| `In 220V, 1A condition` | `VAC` | `VDC` |
| --- | --- | --- |
| `Voltage test point` | | |
| `Current test point` | | |

### 5.10 Communication Check

Source: [file15：Communication check between the YC01-003-158PCB and the communication PCB.pdf](./file15%EF%BC%9ACommunication%20check%20between%20the%20YC01-003-158PCB%20and%20the%20communication%20PCB.pdf)

1. Send a command via the VFD keypad or PC software.
2. Observe the **two indicator LEDs on `YC01-003-143PCB`**:
   - **Normal**: both LEDs blink together.
   - **Fault**: neither LED blinks, or only one blinks.
3. Check the VFD display for the faulty phase (e.g., `ERROR ub` indicates a Phase B voltage error).

---

## 6. Parameter Adjustment & Calibration

### 6.1 Overload Protection Level Adjustment

Source: [file19：Overload protection level of power source.pdf](./file19%EF%BC%9AOverload%20protection%20level%20of%20power%20source.pdf)

- **Tool**: Multimeter in **`VDC`** mode.
- **Test points on `YC01-003-158`**:
  - Voltage protection: **`XSUG1` pin 12 (`No.12 pin`)** vs `ground`;
  - Current protection: **`XSAG1` pin 12 (`No.12 pin`)** vs `ground`.
- **Potentiometers on `YC01-003-187`**:
  - Voltage protection: **`W1 (500Ω)`** (right of `XS10`);
  - Current protection: **`W2 (500Ω)`** (between `XS3` and `XS10`).

| Configuration | Protection | Zeroing (No Output) | Output Setpoint | Target Reading | Verification |
| --- | --- | --- | --- | --- | --- |
| **Sole radiator** | Voltage | `W1` → `0 VDC` | `Un` (220V/240V) | `W1` → **`2.0 VDC`** | No trip at `120%Un` |
| **Sole radiator** | Current | `W2` → `0 VDC` | `120A` | `W2` → **`1.0 VDC`** | No trip at `120A` |
| **Double radiators** | Voltage | Both `W1` → `0 VDC` | `Un` | `#1` → **`1.0V`**, then `#2` → **`2.0V`** | No trip at `120%Un` |
| **Double radiators** | Current | Both `W2` → `0 VDC` | `120A` | `#1` → **`0.5V`**, then `#2` → **`1.0V`** | No trip at `120A` |

*Connect maximum load before adjusting. If protection trips during verification, lower the protection level slightly until it holds without false tripping.*

### 6.2 Quiescent Point Adjustment

Source: [file20：Quiescent Point Adjustment.pdf](./file20%EF%BC%9AQuiescent%20Point%20Adjustment.pdf)

> **When required**: **Mandatory after replacing the `YC01-003-158` mainboard.**

1. Raise output under **no-load condition** to **`22V`, `1A`** (`50Hz`).
2. Connect the **black probe (`Cathode`)** to **`JD11` or `JD12`** on `158 PCB`.
3. **Voltage part** (adjust **upper** blue potentiometer on `158 PCB`, labeled `V`):
   - Red probe to **upper-side** voltage transistor base → adjust toward **`-0.47V`** (**do NOT surpass `-0.50V`**);
   - Red probe to **lower-side** voltage transistor (`TTC5200`) base → should be near **`+0.47V`** (**do NOT surpass `+0.50V`**); recheck upper side.
4. **Current part** (adjust **lower** blue potentiometer on `158 PCB`, labeled `A`):
   - Red probe to **upper-side** current transistor (`TTC5200`) base → adjust toward **`+0.47V`** (**do NOT surpass `+0.50V`**);
   - Red probe to **lower-side** current transistor (`TTA1943`) base → should be near **`-0.47V`** (**do NOT surpass `-0.50V`**); recheck upper side.

*(Note: some wiring revisions mount two pairs of current transistors on the voltage side; verify `U327/UOUT` vs `A327/AOUT` on `187 PCB`.)*

### 6.3 Keypad Manual for Three-Phase `158` PCB Replacement (v2.8.4)

Source: [file23：Keypad user manual（Three phase 158PCB replace）v.2.8.4.pdf](./file23%EF%BC%9AKeypad%20user%20manual%EF%BC%88Three%20phase%20158PCB%20replace%EF%BC%89v.2.8.4.pdf)

#### (1) Key Functions (`A`, `B`, `C`)
- **Select Section**: from `Section 0`, hold **`A + B` for 3s** to enter `Section 1`; press **`A + B` for 0.5s** to advance (`Section 0–7`).
- **Browse Steps**: click **`A`**.
- **Modify Value**: click **`B` or `C`** (displayed value is immediately selected).
- **Save & Exit**: hold **`A + B` for 3s** → screen shows **`SAVE`** for 0.5s and returns to home screen.

#### (2) Five-Step Configuration & Calibration

| Step | Setting | Menu Path | Procedure & Target |
| :---: | --- | --- | --- |
| **Step 1** | ID address | `Section 4, Step 11` (`Id`) | Phase A=`220`, B=`221`, C=`222` → Save |
| **Step 2** | Sync signal | `Section 4, Step 9` (`P2`) | A & C=`IN`, B=`OUT` (**on older units where A=`OUT`, change A back to `IN` first**) → Save |
| **Step 3** | Voltage gear<br>*(no current gear needed for 100A units)* | `Section 6, Step 14` (`0U`)<br>`Section 6, Step 13` (`1U`)<br>`Section 6, Step 2` (`bU`)* | `0U` = **`57.73`**<br>`1U` = `Voltage-sampling-PT` label value (e.g., `220.0`)<br>`bU` = 1.2× PT value (`220→264`, `230→280`, `250→300`, `270→324`) → Save |
| **Step 4** | Match U/I output<br>*(no load + short bar, `220V 5A`)* | `Section 1, Step 18` (`tU`)<br>`Section 1, Step 17` (`tI`) | Measure `Uout–0V` and `Iout–0V` with multimeter; adjust `tU` / `tI` so keypad matches meter → Save |
| **Step 5** | Fine tuning<br>*(`SZ-03A-K6` ref., `220V 5A`)* | Current: `Sec 2, Step 9` (`cb`)<br>Voltage: `Sec 3, Step 10` (`Lb/Cb`)<br>Phase pos.: `Sec 4, Step 6` (`Lq/cq`)<br>Phase angle: `Sec 4, Step 7` (`bL/bc`)<br>Frequency: `Sec 4, Step 8` (`cF`) | Ideal: phase pos. `0°/359°`, phase angle `0°/120°/240°`, freq. `50Hz`.<br>Wait **~8s** after each press to stabilize.<br>• **Phase angle: adjust B & C only** (A is reference)<br>• **Frequency: adjust A only** |

*Restart the test bench after completion and verify all parameters were saved.*

#### (3) Quick Menu Parameter Reference (`Section 0–7`)

- **`Section 0` (Monitoring)**: `Step 1` version `v 2.8`; `Step 16` baud rate `b=19200`; `Step 18` phase accuracy `∮ 0.01/0.02`.
- **`Section 1` (Matching)**: `Step 11` matching relay test `PIP 60/30`; **`Step 17` `tI`** (matching current); **`Step 18` `tU`** (matching voltage).
- **`Section 2` (Current)**: **`Step 9` `cb`** (current fine tune; `0.00` = default).
- **`Section 3` (Voltage)**: **`Step 10` `(L/C) b`** (voltage fine tune).
- **`Section 4` (ID / Phase / Freq / Sync)**: **`Step 6` `lq/cq`** (phase position); **`Step 7` `bc/bl`** (phase angle); **`Step 8` `cf`** (frequency); **`Step 9` `P2`** (sync `IN/OUT`); `Step 10` `OLA 0.07–0.1`; **`Step 11` `Id`** (`A220/B221/C222`); `Step 12` mode `P3-4/Q3-4/P3-2/Q3-2/P1-1`.
- **`Section 5` (Current gears)**: `bA 120A`, `9A 100.8`, `8A 25.00` … `0A 0.001`, `b2 120A`, `b1 12A`, `b0 1.2A`.
- **`Section 6` (Voltage gears)**: **`Step 2` `bu`** (max voltage `264–1000`); **`Step 13` `1U`** (PT voltage); `Step 14` `0U 57.73`.
- **`Section 7` (Voltage gear fine)**: `9E–0E` (`0.070`), `60A/30A`, `LE` (`7.334–7.432`).

---

## 7. VFD Keypad & Error Display Operations

### 7.1 `Err WC` Error Display Check

Source: [VFD Err WC check(20190111).pdf](./VFD%20Err%20WC%20check%2820190111%29.pdf)

1. On the VFD (`MTB1001`) keypad, press **`N`** and enter **`N=1`**.
2. Press **`function key`** on the position error display (right of position `17`, near `485 / Impulse Input`) → LED should read **`n=1`**.
3. Enter **`N=2`** on the VFD and press **`function key`** again → LED should read **`n=2`**.

### 7.2 Switching VFD Keypad Language (Chinese ↔ English)

Source: [file22：VFD keyboard language setting.pdf](./file22%EF%BC%9AVFD%20keyboard%20language%20setting.pdf)

1. Press **`X1` + `SET`** together to enter the settings menu.
2. Press **`SET`** repeatedly to step through:
   `误差位(0-4)=3位` → `微调 key=10.00` → `电压变比=1` → `电流变比=1` → `通信方式=0` → `最大电压=264V` → `最大电流=120A` → `存储厂整定=←` → **`语言=CH(1)`**.
3. At **`语言=CH(1)`**, press **`2`** then **`ENTER`** to change it to **`语言=EN(1)`**.
4. Press **`X1` + `SET`** together to save and exit (display switches to English, e.g., `(MM)+ P1 | Rati 220.0V | Rati 5.000A`).

---

## 8. Original Document Errata & Missing File Numbers

| File | Location | Original Text | Verified Correction |
| --- | --- | --- | --- |
| `file1` | p.2 title | `YC01-158 PCB / L1` | Photo actually shows the **`131-2` daughterboard mounted on `YC01-003-130-2`** |
| `file13` | p.1 photo labels | `PNP Type 5200` / `NPN Type 1943` | Swapped; per datasheet & p.2 diagram: **`NPN 5200` / `PNP 1943`** |
| `file19` | p.6 ending | `maximum voltage` | Context is current overload verification → **`120A` current output** |
| `file20` | Step 4.3 | `voltage part transistor` | Context & photo show **current-part transistor** |
| `file23` | Step 3.3 | `section 6 steps 1` | Appendix shows `Step 1` is header `SET 60`; `bU` is **`Step 2`** |
| `file23` | Step 4 | Press `A` or `B` to adjust | Per `Function 3`, parameter adjustment keys are **`B` or `C`** |
| `file23` | Step 5 ending | Heading repeats `Phase position fine tune` | `Section 4, Step 8` (`cF`) is **frequency fine tune** |
| `file25` | Items 7 / 8 / 11 | Item 7 refs `item 5`; Item 8 says `YC01-132-2`; Item 11 refs `file.18` | Should be **Item 6**, **`YC01-131-2`**; `file18` is matching relay check (not rectifier diodes) |

**Missing cross-referenced files** (not present in `support/`): `file2` (amp output to boost open circuit), `file10` (current range relay check), `file12` (current feedback wire check), and `file14` (`14p`/`4p` cable check).

---

## 9. Appendix: Source File Index

| Filename | Topic | Pages |
| --- | --- | :---: |
| [Power supply requirement of test bench.md](./Power%20supply%20requirement%20of%20test%20bench.md) | Cable specs & wire color codes | — |
| [VFD Err WC check(20190111).pdf](./VFD%20Err%20WC%20check%2820190111%29.pdf) | VFD `Err WC` error display check | 2 |
| [file1：Indicaton light location of Test bench.pdf](./file1%EF%BC%9AIndicaton%20light%20location%20of%20Test%20bench.pdf) | Indicator light & buzzer locations | 4 |
| [file3：Voltage and current sampling feedback check （update at ：20160223）.pdf](./file3%EF%BC%9AVoltage%20and%20current%20sampling%20feedback%20check%20%EF%BC%88update%20at%20%EF%BC%9A20160223%EF%BC%89.pdf) | Voltage & current sampling feedback check | 2 |
| [file4：YC01-003-158-4 PCB current & voltage output wave form check.pdf](./file4%EF%BC%9AYC01-003-158-4%20PCB%20current%20%26%20voltage%20output%20wave%20form%20check.pdf) | `158-4` output waveform check | 3 |
| [file5：Wiring connection check beteween YC01-158,187,190.pdf](./file5%EF%BC%9AWiring%20connection%20check%20beteween%20YC01-158,187,190.pdf) | Inter-board wiring check (`158/187/190`) | 2 |
| [file6，7：Power amplifier ±30V and ±50V power interchange check.pdf](./file6%EF%BC%8C7%EF%BC%9APower%20amplifier%20%C2%B130V%20and%20%C2%B150V%20power%20interchange%20check.pdf) | Amplifier `±30V/±50V` switching check | 2 |
| [file8：YC01-003-158-4 Power supply check.pdf](./file8%EF%BC%9AYC01-003-158-4%20Power%20supply%20check.pdf) | `158-4` power supply rails check | 5 |
| [file9：Test bench open and short circuit check.pdf](./file9%EF%BC%9ATest%20bench%20open%20and%20short%20circuit%20check.pdf) | Open/short circuit & terminal tightening | 3 |
| [file11：Matching relay check.pdf](./file11%EF%BC%9AMatching%20relay%20check.pdf) | Matching relay theory & symptoms | 1 |
| [file13：Power amplifier transistor check.pdf](./file13%EF%BC%9APower%20amplifier%20transistor%20check.pdf) | Power transistor `C5200/A1943` check | 2 |
| [file15：Communication check between the YC01-003-158PCB and the communication PCB.pdf](./file15%EF%BC%9ACommunication%20check%20between%20the%20YC01-003-158PCB%20and%20the%20communication%20PCB.pdf) | `158` ↔ `143` communication check | 1 |
| [file16：Current & Voltage DA check.pdf](./file16%EF%BC%9ACurrent%20%26%20Voltage%20DA%20check.pdf) | Current & voltage D/A check | 6 |
| [file17：In serial a lamp for protection.pdf](./file17%EF%BC%9AIn%20serial%20a%20lamp%20for%20protection.pdf) | Series `200W` lamp protection | 4 |
| [file18：Matching-relay check.pdf](./file18%EF%BC%9AMatching-relay%20check.pdf) | Matching relay location & `76A/79A` threshold | 2 |
| [file19：Overload protection level of power source.pdf](./file19%EF%BC%9AOverload%20protection%20level%20of%20power%20source.pdf) | Sole/double radiator overload adjustment | 6 |
| [file20：Quiescent Point Adjustment.pdf](./file20%EF%BC%9AQuiescent%20Point%20Adjustment.pdf) | Quiescent point adjustment | 11 |
| [file21：Raidator power supply check.pdf](./file21%EF%BC%9ARaidator%20power%20supply%20check.pdf) | Radiator `±30V/±50V` supply check | 2 |
| [file22：VFD keyboard language setting.pdf](./file22%EF%BC%9AVFD%20keyboard%20language%20setting.pdf) | VFD language setting (CH→EN) | 7 |
| [file23：Keypad user manual（Three phase 158PCB replace）v.2.8.4.pdf](./file23%EF%BC%9AKeypad%20user%20manual%EF%BC%88Three%20phase%20158PCB%20replace%EF%BC%89v.2.8.4.pdf) | Keypad manual (`158` PCB replacement) | 27 |
| [file24：Initial trouble shuting.pdf](./file24%EF%BC%9AInitial%20trouble%20shuting.pdf) | Initial phase-swap troubleshooting | 1 |
| [file25：YC1893D model test bench solution guide book.pdf](./file25%EF%BC%9AYC1893D%20model%20test%20bench%20solution%20guide%20book.pdf) | `YC-1893D` troubleshooting matrix (11 items) | 4 |
| [readme](./readme) | Original one-line directory note | — |
