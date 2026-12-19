# Operating Manual: Rectifier Bridge Installation Upgrade

| Document Field | Details |
| :--- | :--- |
| **Document Title** | Rectifier Bridge Installation Upgrade — Standard Operating Procedure (SOP) |
| **Source Document** | `1.整流桥安装升级.docx` (10 pages, image-annotated instructions) |
| **Applicable Unit (Reference)** | S/N: `0315033` / Mfg. Date: `2015.09` (internal chassis label: `0315033 (A-2)`) |
| **Scope** | Removal of old rectifier bridges, installation and wiring of 3 upgraded rectifier bridges, and initial power-on verification |

> [!CAUTION]
> **High-Voltage & Electrical Safety Warning**
> Always disconnect and lock out all AC mains power and verify that all filter capacitors are fully discharged before touching any internal wiring, terminals, or PCBs. Perform voltage verification measurements with a calibrated multimeter and insulated probes. Only qualified electrical technicians should perform this upgrade.

---

## 1. Overview & Purpose

This manual standardizes the replacement and upgrade of the rectifier bridge assemblies inside the three-phase cabinet/unit. Because the internal space is limited, the old rectifier bridge assemblies must be completely removed before installing **three (3) new upgraded rectifier bridge assemblies**, supported by temporary/structural wooden mounting boards.

---

## 2. Required Materials, Components & Tools

### Materials & Components
- **3 ×** Upgraded rectifier bridge assemblies (complete with heatsinks, cooling fans, filter capacitor PCB, and input/output terminal blocks) — *Source: Page 1*
- **2 ×** Wooden support boards (cut to span the cabinet mounting area so the new assemblies sit securely) — *Source: Page 3*
- Jumper wire(s) for:
  - Connecting the `GND` terminals of all three new rectifier bridges in parallel — *Source: Page 9*
  - Temporary single-phase test jumper (Phase `A` to Phases `B` and `C`) — *Source: Page 10*
- **1 ×** Incandescent test light bulb with insulated test leads (for current-limited power-on verification) — *Source: Page 10*
- Solder and flux (for terminating mainboard `GND` wires onto the PCB) — *Source: Page 5*
- Heat-shrink tubing / electrical tape / cable ties

### Recommended Tools
- Digital multimeter (AC/DC voltage measurement)
- Screwdrivers (matching terminal block screws)
- Soldering iron
- Wire strippers / crimpers (for ring terminals)

---

## 3. Reference Wiring & Color Code Guide

### 3.1 Transformer AC Output Taps (*Source: Page 3*)
Outputs from the toroidal transformers at the bottom of the cabinet are grouped in bundles of three (red, yellow, black):

| Wire Color | Signal / Function |
| :--- | :--- |
| **Red** | AC `50V` |
| **Yellow** | AC `30V` |
| **Black** | AC `0V` |

*Each grouped bundle follows this same pattern across all three transformers.*

### 3.2 Rectifier Bridge AC Input & DC Output Summary (*Source: Pages 4–5*)

| Circuit Side | Color / Terminal Indicator | Voltage / Function |
| :--- | :--- | :--- |
| **AC Input (from transformer)** | Yellow wires | AC `30V` (rectified to DC `30V`) |
| **AC Input (from transformer)** | Red wires | AC `50V` (rectified to DC `50V`) |
| **DC Output (to power amplifier slot)** | Terminals highlighted in **red** (Page 5, top) | DC `+30V` and `-30V` |
| **DC Output (to power amplifier slot)** | Terminal highlighted in **blue** (Page 5, top) | `0V` |
| **DC Output (to power amplifier slot)** | Remaining terminals on opposite end | DC `+50V` and `-50V` |

> [!NOTE]
> Verify exact polarity markings directly on the PCB silkscreen and confirm with a multimeter before tightening terminals or energizing the unit.

### 3.3 Mainboard-to-Rectifier Signal Connector Pinouts (*Source: Pages 6–7*)

| Location | Visible PCB Silkscreen | Referenced Lines in Source Notes |
| :--- | :--- | :--- |
| **Mainboard Connector** (Page 6) | `AC26V`, `+30V`, `ZGND`, `ZGND`, `ZGND` | `AG`, `AC`, `+30V` |
| **Rectifier Bridge PCB Connector** (Page 7) | `-50`, `AG`, `+50`, `+30`, `AC` | `AG`, `+30V`, `AC` |

> [!WARNING]
> Because the source notes use `AG`/`AC` while the mainboard silkscreen reads `AC26V`/`ZGND`, **always verify the voltage on each wire against the target terminal's silkscreen pinout** before soldering or plugging in the connector.

---

## 4. Step-by-Step Upgrade Procedure

### Phase 1: Preparation & Removal of Old Assemblies

1. **Power Down & Inspect:** Confirm main power (including the Siemens `5SM3 346-0` 40A/30mA RCCB shown on Page 10) is switched off and capacitors are discharged.
2. **Inspect New Rectifier Bridges:** Verify that you have **three (3)** complete new rectifier bridge assemblies ready for installation. Check that the input terminal strip (`A`, `B`, `C`, `N`, `GND`, `⏚`), yellow (`30V`) and red (`50V`) bridge wiring, heatsinks, cooling fans, and capacitor PCBs are intact. (*Source: Page 1*)
3. **Remove Old Rectifier Bridges:** Unbolt and remove all existing rectifier bridge assemblies from the cabinet. Because the interior of the three-phase unit is compact, the old assemblies must be fully removed before the new ones can fit. (*Source: Page 2*)

### Phase 2: Mechanical Mounting

4. **Install Wooden Support Boards:** Place **two (2)** wooden boards across the mounting rails inside the cabinet to extend the support span. Without these boards, the new rectifier bridge assemblies cannot sit properly due to insufficient mounting length and space. (*Source: Page 3, top*)
5. **Position the New Rectifier Bridges:** Carefully place the **three (3)** upgraded rectifier bridge assemblies onto the wooden support boards. (*Source: Page 4*)

### Phase 3: Power Wiring (AC Input & DC Output)

6. **Identify Transformer Output Groups:** Locate the three-wire output groups from the toroidal transformers at the bottom of the cabinet: **Red = AC `50V`**, **Yellow = AC `30V`**, **Black = `0V`**. (*Source: Page 3, bottom*)
7. **Connect AC Inputs to Rectifier Bridges:** Connect the transformer AC outputs to the corresponding rectifier bridge input terminals (*Source: Page 4*):
   - Connect **Yellow** wires (AC `30V`) to the `30V` rectifier bridge input terminals.
   - Connect **Red** wires (AC `50V`) to the `50V` rectifier bridge input terminals.
   - *After rectification, these produce DC `30V` and DC `50V` respectively.*
8. **Connect Power Amplifier Slot DC Output Wires:** Route and bolt the DC wires coming down from the power amplifier slot onto the rectifier bridge PCB output terminal block (*Source: Page 5, top*):
   - Connect DC **`+30V`** and **`-30V`** to the red-circled terminal positions.
   - Connect **`0V`** to the blue-circled terminal position.
   - Connect DC **`+50V`** and **`-50V`** to the opposite end of the output terminal block.

### Phase 4: Mainboard Signal & Ground Wiring

9. **Parallel & Solder Mainboard `GND` Wires:** Locate the three wire bundles coming down from the three mainboards (chassis label `0315033 (A-2)`). Tie the **`GND`** wires from all three mainboards together in parallel and solder them securely onto the designated pad/position on the rectifier bridge board. (*Source: Page 5, bottom*)
10. **Connect Mainboard Side of Signal Harness:** Plug the signal harness (`AG`, `AC`, `+30V`) into the **mainboard** connector first (adjacent to silkscreen `AC26V +30V ZGND ZGND ZGND`). **Do not plug in the rectifier bridge end yet.** (*Source: Page 6*)
11. **Measure Before Connecting Rectifier Bridge Side:**
    - Measure the voltages/continuity on the free end of the three wires (`AG`, `+30V`, `AC`) coming from the mainboard.
    - Verify that every measured voltage strictly matches its corresponding silkscreen pinout label (`-50`, `AG`, `+50`, `+30`, `AC`) on the rectifier bridge PCB.
    - Only after confirming accuracy, solder the wires or plug in the connector on the rectifier bridge PCB. (*Source: Pages 6–7*)
12. **Connect Input-Side Black `GND` Wire:** Locate the black wire inside the green-taped wire harness (input side) and connect it to the **`GND`** screw terminal on the rectifier bridge input terminal strip (`A`, `B`, `C`, `N`, `GND`). (*Source: Pages 8 & 9, top*)
13. **Parallel All Three Rectifier Bridge `GND`s:** Run a dedicated jumper wire connecting the PCB **`GND`** terminal (adjacent to silkscreen `GND GND GND`) of all **three (3)** new rectifier bridges together in parallel. (*Source: Page 9, bottom*)

---

## 5. Power-On Verification & Test Procedure (Dim-Bulb Test)

To protect the newly installed rectifier bridges from short circuits or wiring errors during the first power-on, perform a series light bulb test. (*Source: Page 10, top*)

### Step 1: Set Up Test Wiring
1. On the input terminal strip, disconnect/remove the existing wire between **`N`** and **`NT`**.
2. Connect an incandescent test light bulb in series:
   - One lead of the bulb → **`NT`** terminal
   - Other lead of the bulb → **`N`** wire
3. Temporarily configure the three-phase supply as **single-phase** for testing:
   - Disconnect phases **`B`** and **`C`**.
   - Install a temporary jumper wire from phase **`A`** to phases **`B`** and **`C`**.

### Step 2: Power On & Observe Bulb Behavior
Power on the unit and carefully watch the test bulb:

| Bulb Behavior | Diagnosis | Required Action |
| :--- | :--- | :--- |
| **Turns on bright and stays bright continuously** | **Wiring error / short circuit detected** | **Power off immediately.** Recheck all AC, DC, signal, and GND connections before retesting. |
| **Lights up briefly, then gradually dims and turns off** | **Normal** (capacitors charged normally; no short detected) | Proceed to Step 3. |

> [!IMPORTANT]
> While the test bulb is connected in series, **do not raise the voltage or current too high**, as the bulb limits current and cannot drive a full load.

### Step 3: Complete the Upgrade
1. Confirm normal test-bulb behavior (no abnormalities).
2. **Power off** the unit and disconnect the test bulb.
3. **Restore normal wiring** before full operation:
   - Reconnect the wire between **`N`** and **`NT`**.
   - Remove the temporary jumper from phase `A` to `B`/`C` and reconnect phases **`B`** and **`C`** to restore three-phase power. *(Added best-practice reminder based on Step 1.)*
4. Power on normally and gradually ramp up voltage and current to verify normal operation. The upgrade is complete.

---

## 6. Upgrade Record

Record the cabinet/unit identification upon completing the upgrade (*Source: Page 10, bottom*):

| Field | Reference Value (from Source Photos) | New Unit Entry |
| :--- | :--- | :--- |
| **Unit Serial Number (`S/N`)** | `0315033` | |
| **Manufacture Date (`Date`)** | `2015.09` | |
| **Upgrade Date** | — | |
| **Technician Signature** | — | |
| **Dim-Bulb Test Result** | — | ☐ Pass &nbsp; ☐ Fail |

---

## 7. Review Notes: Gaps in the Source Document

The following items were not explicitly specified in `1.整流桥安装升级.docx` and are recommended to be confirmed and added to future revisions of this manual:

1. **Test Bulb Specifications:** Wattage and voltage rating of the incandescent bulb used in Section 5.
2. **Fastener Torque & Wire Gauge:** Required wire sizes (mm²/AWG) for the parallel `GND` jumper and DC output cables, and torque specs for screw terminals.
3. **Exact DC Output Polarity Mapping:** A labeled schematic or close-up photo showing which exact screw terminal on the green PCB corresponds to `+30V`, `-30V`, `0V`, `+50V`, and `-50V`.
4. **Connector Silkscreen Alignment:** Clarification of the exact pin-to-pin mapping between the mainboard connector (`AC26V`, `+30V`, `ZGND`) and the rectifier bridge connector (`-50`, `AG`, `+50`, `+30`, `AC`).
5. **Wooden Support Boards:** Dimensions and thickness of the two wooden boards, and whether they should be permanently replaced with fire-retardant insulating brackets (e.g., FR-4/bakelite/metal standoffs).
