# LoRa Communication Module — Gen 1

**SX1262 Sub-GHz Laboratory Validation Prototype · 920–923 MHz (AS923-2)**

![Status](https://img.shields.io/badge/status-discontinued-lightgrey)
![Band](https://img.shields.io/badge/band-920--923%20MHz-blue)
![Transceiver](https://img.shields.io/badge/transceiver-SX1262-0b7285)
![PCB](https://img.shields.io/badge/PCB-2--layer%20FR--4-orange)
![EDA](https://img.shields.io/badge/EDA-KiCad%2010.0.8-green)

> **Status:** Discontinued — Laboratory Validation Prototype.
> **Successor:** LoRa Node Gen 2 (4-layer, controlled impedance) and Dual-Channel LoRaWAN Gateway 4-Layer.

The LoRa Communication Module Gen 1 is a 2-layer PCB prototype built around the **Semtech SX1262** sub-GHz transceiver. It was developed as a laboratory baseline to validate three key areas: ultra-low-noise power regulation, RF front-end behavior (balun, harmonic filter, and RF switch), and the feasibility of 50 Ω transmission lines on a 1.6 mm FR-4 stack-up.

This README is the complete Gen 1 documentation. The legacy documentation is retained in substance and reconciled against the KiCad design files, IPC netlist, BOM, and component datasheets. Discrepancies between the legacy documents and the actual design database are explicitly identified in **[Errata and Audit](#errata-and-audit)**.

> **Important:** Gen 1 is not a production device. It must not be operated as a commercial RF product without the required certification. Use it only for controlled laboratory evaluation.

---

## Table of Contents

- [Executive Summary](#executive-summary)
- [Key Specifications](#key-specifications)
- [Background and Objectives](#background-and-objectives)
- [Indonesian Spectrum Compliance](#indonesian-spectrum-compliance)
- [System Architecture](#system-architecture)
- [Circuit Design](#circuit-design)
- [Pinout and Interface](#pinout-and-interface)
- [PCB, Stack-up, and Layout](#pcb-stack-up-and-layout)
- [BOM and Manufacturing](#bom-and-manufacturing)
- [Errata and Audit](#errata-and-audit)
- [Bring-up and Operation](#bring-up-and-operation)
- [Firmware Integration](#firmware-integration)
- [Test Plan](#test-plan)
- [Limitations and Roadmap](#limitations-and-roadmap)
- [Repository Structure](#repository-structure)
- [References](#references)
- [License and Credits](#license-and-credits)
- [Glossary](#glossary)
- [Documentation Changelog](#documentation-changelog)

---

## Executive Summary

Gen 1 demonstrates that the **USB-C 5 V → TPS7A2033 → +3.3 V rail → ferrite bead → +3.3VA** power chain can supply the SX1262 and PE4259 with adequate noise isolation. The RF front-end uses the **Johanson 0900FM15K0039** as both a balun and a harmonic filter, followed by the **PE4259** SPDT switch controlled directly by the SX1262 **DIO2** pin. This arrangement provides automatic TX/RX path switching without an additional host GPIO.

The primary limitation is RF impedance. On the 1.6 mm 2-layer stack-up, a 0.32 mm CPWG trace with 0.20 mm gap yields **Z₀ ≈ 76.45 Ω** instead of 50 Ω. Achieving 50 Ω on the same stack would require approximately **1.08 mm** CPWG width or **2.69 mm** microstrip width, both incompatible with 0402/0603 RF pads and the PE4259 footprint. Gen 1 is therefore restricted to short-range laboratory testing and was superseded by a 4-layer architecture in Gen 2.

| Block | Validation objective | Result |
| :--- | :--- | :--- |
| Power supply | 5 V → 3.3 V ultra-low-noise regulation and RF rail isolation | Functionally validated by design |
| RF front-end | Balun, harmonic filter, DC blocks, SPDT switch | Functionally validated by design |
| TX/RX switching | Direct PE4259 control from SX1262 DIO2 | Functionally validated by design |
| 50 Ω impedance | 50 Ω CPWG on 1.6 mm FR-4 2-layer | **Not achieved** (ERR-01) |
| Manufacturability | C4 tantalum capacitor polarity | **Workaround required** (ERR-02) |
| RF compliance | 920–923 MHz band and harmonic emissions | Final measurements required |

---

## Key Specifications

### Project Identity

| Parameter | Value |
| :--- | :--- |
| **Project name** | LoRa Communication Module — LoRa Node Gen 1 |
| **Designer** | Maulana Farizki (`Kelepon_goreng`) |
| **EDA tool** | KiCad E.D.A. 10.0.8 (file format `20260206`) |
| **Revision / date** | Rev 1 — 26 October 2026 |
| **Status** | Discontinued — Laboratory Validation Prototype |
| **PCB** | 2-layer FR-4, 1.6 mm, 1 oz copper, JLC0216A |
| **Actual dimensions** | **65.4 × 25.45 mm** from `Edge.Cuts` |
| **Legacy document dimensions** | 70 × 20 mm (see AUD-02) |
| **Pad / via / track / net count** | 138 pads · 134 vias · 229 track segments · 39 nets |
| **Unrouted nets** | 0 |

### Electrical and RF

| Parameter | Specification |
| :--- | :--- |
| **Transceiver** | Semtech SX1262IMLTRT, QFN-24 4 × 4 mm |
| **Operating band** | 920–923 MHz, LoRaWAN AS923-2 |
| **Maximum TX power** | +22 dBm (SX1262 internal PA, depending on configuration) |
| **Chip sensitivity** | Up to −148 dBm (typical, specific LoRa conditions) |
| **Clock reference** | 32 MHz crystal, 4-pin 3.2 × 2.5 mm; DIO3 unused |
| **RF front-end** | Johanson 0900FM15K0039 (balun + harmonic filter) |
| **RF switch** | Peregrine PE4259, SPDT, DIO2-controlled |
| **DC blocks** | 3 × 47 pF (C10, C11, C8) |
| **Antenna connector** | SMA edge-mount Amphenol 132289, 50 Ω |
| **Regulator** | TPS7A2033PDBVR, 3.3 V, 300 mA, ≈ 7 µVᵣₘₛ noise |
| **Power input** | USB-C 5 V or J2 pin 1 (VBUS) |
| **Host logic level** | 3.3 V CMOS; **do not** apply 5 V to SPI pins |
| **Host interface** | 1 × 11 pin header, 2.54 mm pitch |

### Mechanical and Interface

| Parameter | Specification |
| :--- | :--- |
| **Board outline** | Rounded rectangle, 2 mm corner radius |
| **Mounting/test holes** | 4 × 2.0 mm plated holes at corners, tied to GND (TP1, TP2, TP4, TP6) |
| **USB-C** | GCT USB4105-xx-A, 16-pin, top-mount horizontal |
| **Header** | 1 × 11 pin, 2.54 mm, vertical |
| **SMA** | Edge-mount, right-hand board edge |
| **Test points** | TP3 = +3.3 V, TP5 = +5 V, TP1/2/4/6 = GND |

---

## Background and Objectives

Gen 1 was developed as a **laboratory baseline** before moving to production-oriented designs. The objective was not to produce a final form factor, but to validate the following architectural decisions:

1. Is the low-noise LDO plus ferrite-bead isolation sufficient to keep the SX1262 PLL and receiver clean?
2. Can the Johanson balun and harmonic filter replace a discrete matching network while still meeting spurious-emission limits?
3. Can the PE4259 be controlled directly from DIO2 without an additional GPIO?
4. Is an RF trace on a 1.6 mm 2-layer FR-4 stack-up viable for 50 Ω?
5. Are the ground plane, via stitching, and digital/RF partitioning adequate for a prototype?

### Validated

- USB-C input, input protection, LDO, and analog/RF rail architecture.
- SX1262 internal DC-DC configuration using a 15 µH inductor.
- TX/RX RF path through FL1, PE4259, and 47 pF DC blocks.
- Automatic TX/RX switching via DIO2.
- 2-layer layout with a continuous ground plane and via fencing.

### Not Validated / Out of Scope

- SDPPI/Komdigi certification for a final product.
- Full EMC, thermal chamber, and reliability testing.
- Long-range testing with a production antenna.
- Production calibration and test fixtures.
- Final enclosure and mechanical design.

---

## Indonesian Spectrum Compliance

RF hardware intended for operation in Indonesia must comply with the applicable national spectrum regulations. Gen 1 is targeted at the legal LoRa band, not the European 868 MHz or US 915 MHz bands.

| Parameter | Requirement |
| :--- | :--- |
| **Regulatory basis** | Permenkominfo No. 2 of 2023 and Kepmenkominfo No. 260 of 2024 |
| **Legal LPWAN band** | **920–923 MHz** |
| **Regional parameter set** | LoRaWAN **AS923-2** |
| **Gateway EIRP** | Maximum 400 mW (**26.02 dBm EIRP**) |
| **Node EIRP** | Typically 14–20 dBm conducted; must not exceed 26.02 dBm EIRP |
| **Additional rules** | Duty cycle and Listen-Before-Talk requirements apply |
| **Prohibited bands** | 868 MHz (Europe) and 915 MHz (US) due to overlap with licensed spectrum |
| **433 MHz** | 433.05–434.79 MHz limited to 16.4 mW (12.15 dBm) |

Design implications:

- FL1 has a passband of **862–928 MHz**, so 920–923 MHz is inside the passband but relatively close to the upper edge.
- The second harmonic (≈ 1846 MHz) and third harmonic (≈ 2769 MHz) must be attenuated. FL1 specifies ≥ 20 dB attenuation from 1724–1856 MHz and ≥ 40 dB from 2586–2784 MHz.
- TX power must be configured so that the final EIRP, including antenna gain, remains within the regulatory limit.
- The final product still requires certification and compliance testing.

---

## System Architecture

### Block Diagram

```mermaid
flowchart LR
    subgraph PWR["Power"]
        USB["USB-C 5 V<br/>J1"] --> VBUS["VBUS"]
        J2P1["J2 pin 1<br/>5 V = VBUS"] --> VBUS
        VBUS --> D1["D1 TVS<br/>SMBJ5.0A"]
        VBUS --> C2["C2 100 nF"]
        VBUS --> FB1["FB1 ferrite"]
        FB1 --> D2["D2 SS34"]
        D2 --> P5["+5 V"]
        P5 --> C3["C3 10 uF"]
        P5 --> C4["C4 10 uF tantalum"]
        P5 --> U1["U1 TPS7A2033<br/>ultra-low-noise LDO"]
        U1 --> P33["+3.3 V"]
        P33 --> C1["C1 10 uF"]
        P33 --> FB2["FB2 ferrite"]
        FB2 --> P33A["+3.3VA"]
        P33A --> C5["C5 10 uF"]
        P33A --> C7["C7 10 uF"]
    end

    subgraph DIG["Digital / Host"]
        J2["J2 11-pin header"] <--> U3["U3 SX1262"]
        J2 --> EN["ENABLE_LDO"]
        EN --> U1
    end

    subgraph RF["RF Front-End"]
        U3 -- "RFO" --> FL1["FL1 Johanson<br/>balun + harmonic filter"]
        FL1 -- "RFI_P / RFI_N" --> U3
        FL1 -- "RF1 / RF2" --> U2["U2 PE4259<br/>SPDT RF switch"]
        U3 -- "DIO2" --> U2
        U2 -- "ANT" --> C8["C8 47 pF"] --> J3["J3 SMA<br/>50 ohm"]
    end

    P33A --> U3
    P33A --> U2
    P33A --> R3["R3 10 kOhm<br/>NSS pull-up"]
    R3 --> U3
```

### Power Tree

| Rail | Source | Capacitors / filtering | Main loads |
| :--- | :--- | :--- | :--- |
| **VBUS** | USB-C J1 or J2 pin 1 | C2 100 nF, D1 TVS | Input protection, FB1 |
| **+5 V** | VBUS → FB1 → D2 SS34 | C3 10 µF, C4 10 µF tantalum | U1 input |
| **+3.3 V** | U1 TPS7A2033 | C1 10 µF | Digital, FB2 |
| **+3.3VA** | +3.3 V → FB2 | C5 10 µF, C7 10 µF | U3 VDD_IN/VBAT/VBAT_IO, U2 VDD, R3 pull-up |

Important notes:

- **D2 SS34** is a series Schottky diode between VBUS (after FB1) and the +5 V rail. D2 prevents the +5 V rail from backfeeding VBUS, but it does **not** prevent VBUS from J2 pin 1 from backfeeding a USB host if both are connected simultaneously.
- **J2 pin 1 is raw VBUS**, not the post-D2 +5 V rail. See AUD-05.
- **ENABLE_LDO** has an internal 500 kΩ pull-down in the TPS7A20. The LDO is disabled by default; the EN pin must be driven HIGH to enable the regulator.
- +3.3VA is the same DC rail as +3.3 V, but is separated by a ferrite bead and independently decoupled to reduce RF noise.

### RF Signal Flow

1. **TX:** SX1262 `RFO` (pin 23) → FL1 pin 1 → filter/balun → FL1 `SW_RFO` (pin 8) → C10 47 pF → `RF1_PATH` → PE4259 pin 1 → PE4259 common pin 5 → `ANT` → C8 47 pF → SMA J3.
2. **RX:** SMA J3 → C8 47 pF → `ANT` → PE4259 pin 5 → `RF2_PATH` → C11 47 pF → FL1 `SW_RFI` (pin 6) → balun → FL1 `RFI_P`/`RFI_N` (pins 4/3) → SX1262 pins 21/22.
3. **Control:** SX1262 `DIO2` (pin 12) → PE4259 pin 4 (CTRL). DIO2 HIGH selects RFC→RF1 (TX path); DIO2 LOW selects RFC→RF2 (RX path).

---

## Circuit Design

### 1. USB-C and Input Protection

- **J1** is a 16-pin USB-C receptacle configured as a sink.
- **R1 and R2** are 5.1 kΩ resistors from CC1/CC2 to GND, requesting a standard 5 V source. There is no USB Power Delivery negotiation; the board uses 5 V only.
- D+/D− and SBU are not connected; USB-C is used for power only.
- **D1 SMBJ5.0A** is a unidirectional TVS diode on VBUS.
- **C2 100 nF** decouples VBUS.
- **FB1** isolates VBUS noise before the +5 V rail.
- **D2 SS34** is a series Schottky diode that prevents the +5 V rail from backfeeding VBUS.
- **C3 10 µF** and **C4 10 µF tantalum** provide bulk capacitance on the +5 V rail.
- **TP5** provides access to +5 V; **TP3** provides access to +3.3 V.
- D2 forward drop is approximately 0.3–0.5 V, so the actual +5 V rail is around 4.5–4.7 V. This remains above the TPS7A20 dropout for the SX1262 load, but should be verified at high TX power.

> **Warning:** J2 pin 1 is connected directly to VBUS. Do not connect USB-C and an external 5 V supply to J2 at the same time.

### 2. TPS7A2033 Ultra-Low-Noise Regulator

- **U1** is a TPS7A2033PDBVR in SOT-23-5.
- Input: +5 V; output: +3.3 V; maximum output current: 300 mA.
- Typical output noise is approximately **7 µVᵣₘₛ** (10 Hz–100 kHz, 300 mA) and approximately 10 µVᵣₘₛ at 1 mA.
- **C1 10 µF** stabilizes the +3.3 V output.
- **EN** is connected to `ENABLE_LDO` on J2 pin 2. The pin has an internal 500 kΩ pull-down, so the LDO remains off if EN is left floating.
- Pin 4 (NC) is not connected.

The regulator was selected because the SX1262 receiver can reach −148 dBm; poor rail noise can disturb the PLL, VCO, and receiver sensitivity.

### 3. +3.3VA Analog/RF Rail Isolation

- **FB2** separates the digital +3.3 V rail from +3.3VA.
- **C5 and C7** are 10 µF decoupling capacitors on +3.3VA.
- +3.3VA supplies:
  - U3 pin 1 (`VDD_IN`), pin 10 (`VBAT`), and pin 11 (`VBAT_IO`);
  - U2 pin 6 (`VDD`);
  - R3 10 kΩ pull-up for NSS.
- The objective is to keep digital switching current and SPI noise out of the RF supply.

### 4. SX1262 and Internal DC-DC

- **U3** is the SX1262IMLTRT, QFN-24 4 × 4 mm with exposed pad.
- **Y1** is a 32 MHz 4-pin crystal. Crystal pins 2 and 4 are grounded; the SX1262 uses internal, calibratable load capacitors.
- **DIO3** (pin 6) is unconnected. Gen 1 does not use a TCXO.
- **L1 15 µH** connects `VREG` (pin 7) to `DCC_SW` (pin 9), enabling the internal buck converter.
- **C6 470 nF** is the DC-DC capacitor on `VREG`.
- **C9 100 nF** shunts `VR_PA` (pin 24) to GND to provide a low RF impedance.
- **L2 27 nH** is an RF choke connecting `RFO` (pin 23) to `VR_PA` (pin 24) for PA bias.

The internal DC-DC mode reduces receive current compared with the internal LDO mode, but requires tight inductor and capacitor layout.

### 5. RF Front-End: FL1 and PE4259

**FL1 — Johanson 0900FM15K0039**

- Passband: **862–928 MHz**.
- Antenna-side impedance: 50 Ω.
- Transceiver-side impedance: matched to SX1261/SX1262/LLCC68.
- TX insertion loss: **1.1 dB typical** (1.4 dB maximum).
- RX insertion loss: **1.5 dB typical** (2.0 dB maximum).
- Return loss: ≥ 10 dB.
- Harmonic attenuation:
  - 1724–1856 MHz: ≥ 20 dB;
  - 2586–2784 MHz: ≥ 40 dB;
  - 3448–3712 MHz: ≥ 40 dB.

FL1 combines the balun, impedance matching, and low-pass harmonic filter in a single 0805 IPD. This reduces component count and unit-to-unit variation compared with a discrete matching network.

**U2 — PE4259**

- SPDT reflective RF switch, 10 MHz–3 GHz.
- Typical insertion loss: 0.35 dB at 1 GHz.
- Typical isolation: 30 dB at 1 GHz.
- Typical input P1dB: +33.5 dBm at 2.3–3.3 V.
- Supply range: 1.8–3.3 V; Gen 1 uses +3.3VA.
- Single-pin control: pin 4 (`CTRL`), pin 6 (`VDD`).
- DIO2 HIGH → RFC to RF1 (TX).
- DIO2 LOW → RFC to RF2 (RX).

Because the SX1262 can be configured to drive DIO2 HIGH during TX and LOW during RX, no additional host GPIO is required.

### 6. DC Blocks and Capacitance Calculation

Three 47 pF capacitors are connected in series in the RF path:

- **C10** on `RF1_PATH` (TX);
- **C11** on `RF2_PATH` (RX);
- **C8** immediately before the SMA connector.

At 923 MHz, the capacitive reactance is:

```text
Xc = 1 / (2π × f × C)
   = 1 / (2π × 923×10^6 × 47×10^-12)
   ≈ 3.67 Ω
```

This is low compared with the 50 Ω system impedance, so the theoretical insertion loss is negligible (≈ 0.006 dB). The primary function is to block DC from the PA or RF switch and prevent it from reaching antenna ground, while maintaining DC isolation between stages.

### 7. Clock, Reset, and Control Signals

| Signal | SX1262 pin | Function |
| :--- | :--- | :--- |
| `XTA` / `XTB` | 3 / 4 | 32 MHz crystal |
| `NRESET` | 15 | Active-LOW reset |
| `BUSY` | 14 | Busy indicator; must be checked before SPI commands |
| `DIO1` | 13 | Configurable radio IRQ |
| `DIO2` | 12 | PE4259 RF switch control |
| `DIO3` | 6 | Unconnected (no TCXO) |
| `NSS` | 19 | SPI slave select, 10 kΩ pull-up to +3.3VA |

---

## Pinout and Interface

### J2 — 1 × 11 Header, 2.54 mm

> **Documentation correction:** The legacy README listed the header order as `NSS, SCK, MOSI, MISO, RST, BUSY, DIO1, 3V3, GND, EN, 5V`. The actual netlist order is the reverse. The table below is the authoritative pinout from the PCB database and `netlist.ipc`.

| Pin | Actual net | Function | Direction | Notes |
| :---: | :--- | :--- | :--- | :--- |
| **1** | `VBUS` | 5 V input/output | Power | Directly connected to USB-C VBUS; **do not backfeed** while USB is connected |
| **2** | `/ENABLE_LDO` | LDO enable | Input | Internal 500 kΩ pull-down; must be HIGH to enable U1 |
| **3** | `GND` | Ground | Power | — |
| **4** | `+3.3VA` | 3.3 V analog/RF rail | Power | LDO output filtered by FB2; supplies U3 and U2 |
| **5** | `/DIO1` | SX1262 DIO1 | Output/IRQ | Can be used as radio interrupt |
| **6** | `/BUSY_LoRa` | SX1262 BUSY | Output | Must be LOW before sending SPI commands |
| **7** | `/RESET_LoRa` | SX1262 NRESET | Input | Active LOW |
| **8** | `/SPI.SPI_MISO` | SPI MISO | Output | 3.3 V logic |
| **9** | `/SPI.SPI_MOSI` | SPI MOSI | Input | 3.3 V logic |
| **10** | `/SPI.SPI_SCK` | SPI SCK | Input | 16 MHz maximum |
| **11** | `/SPI.SPI_NSS` | SPI NSS | Input | 10 kΩ pull-up to +3.3VA via R3 |

**Recommended wiring order (pin 1 first):**

```text
1  5V/VBUS
2  EN
3  GND
4  3V3
5  DIO1
6  BUSY
7  RST
8  MISO
9  MOSI
10 SCK
11 NSS
```

### U3 — SX1262IMLTRT (QFN-24 + EP)

| Pin | Name | Gen 1 net | Function |
| :---: | :--- | :--- | :--- |
| EP | GND | `GND` | Exposed pad ground |
| 1 | `VDD_IN` | `+3.3VA` | PA regulator input supply |
| 2 | `GND` | `GND` | Ground |
| 3 | `XTA` | `Net-(U3-XTA)` | Crystal / external reference |
| 4 | `XTB` | `Net-(U3-XTB)` | Crystal |
| 5 | `GND` | `GND` | Ground |
| 6 | `DIO3` | *unconnected* | Unused; no TCXO |
| 7 | `VREG` | `Net-(U3-VREG)` | Internal regulator output; to L1/C6 |
| 8 | `GND` | `GND` | Ground |
| 9 | `DCC_SW` | `Net-(U3-DCC_SW)` | DC-DC switch output; to L1 |
| 10 | `VBAT` | `+3.3VA` | RFIC supply |
| 11 | `VBAT_IO` | `+3.3VA` | Digital I/O supply |
| 12 | `DIO2` | `/DIO2` | RF switch control |
| 13 | `DIO1` | `/DIO1` | IRQ |
| 14 | `BUSY` | `/BUSY_LoRa` | Busy indicator |
| 15 | `NRESET` | `/RESET_LoRa` | Active-LOW reset |
| 16 | `MISO` | `/SPI.SPI_MISO` | SPI MISO |
| 17 | `MOSI` | `/SPI.SPI_MOSI` | SPI MOSI |
| 18 | `SCK` | `/SPI.SPI_SCK` | SPI clock |
| 19 | `NSS` | `/SPI.SPI_NSS` | SPI slave select |
| 20 | `GND` | `GND` | Ground |
| 21 | `RFI_P` | `/RF_P` | Differential receiver input |
| 22 | `RFI_N` | `/RF_N` | Differential receiver input |
| 23 | `RFO` | `/RFO_TX` | Transmitter output |
| 24 | `VR_PA` | `Net-(U3-VR_PA)` | PA supply; C9 and L2 |

### U1 — TPS7A2033PDBVR (SOT-23-5)

| Pin | Name | Gen 1 net | Function |
| :---: | :--- | :--- | :--- |
| 1 | `IN` | `+5V` | 5 V input |
| 2 | `GND` | `GND` | Ground |
| 3 | `EN` | `/ENABLE_LDO` | Enable, active HIGH |
| 4 | `NC` | *unconnected* | Not connected |
| 5 | `OUT` | `+3.3V` | 3.3 V output |

### U2 — PE4259 (SC-70-6)

| Pin | Name | Gen 1 net | Function |
| :---: | :--- | :--- | :--- |
| 1 | `RF1` | `/RF1_PATH` | TX port (via C10) |
| 2 | `GND` | `GND` | Ground |
| 3 | `RF2` | `/RF2_PATH` | RX port (via C11) |
| 4 | `CTRL` | `/DIO2` | Switch control |
| 5 | `RFC` | `/ANT` | Common port to SMA (via C8) |
| 6 | `VDD` | `+3.3VA` | 3.3 V supply |

**PE4259 truth table:**

| DIO2 | Active path | Mode |
| :---: | :--- | :--- |
| HIGH | RFC → RF1 | TX |
| LOW | RFC → RF2 | RX |

### FL1 — Johanson 0900FM15K0039

| Pin | Name | Gen 1 net | Function |
| :---: | :--- | :--- | :--- |
| 1 | `RFO` | `/RFO_TX` | TX input from SX1262 |
| 2 | `GND` | `GND` | Ground |
| 3 | `RFI_N` | `/RF_N` | Differential RX output |
| 4 | `RFI_P` | `/RF_P` | Differential RX output |
| 5 | `GND` | `GND` | Ground |
| 6 | `SW_RFI` | `Net-(FL1-SW_RFI)` | RX switch path; to C11 |
| 7 | `GND` | `GND` | Ground |
| 8 | `SW_RFO` | `Net-(FL1-SW_RFO)` | TX switch path; to C10 |
| 9 | `GND` | `GND` | Ground |
| 10 | `GND` | `GND` | Ground |

### Test Points

| Test point | Net | Function |
| :--- | :--- | :--- |
| TP1, TP2, TP4, TP6 | `GND` | 2.0 mm plated corner holes; usable as mounting/test points |
| TP3 | `+3.3V` | LDO output verification |
| TP5 | `+5V` | Post-FB1/D2 rail verification |

### Key Nets

| Net | Description |
| :--- | :--- |
| `VBUS` | 5 V directly from USB-C or J2 pin 1 |
| `+5V` | Rail after FB1 and D2 |
| `+3.3V` | LDO output |
| `+3.3VA` | Analog/RF rail after FB2 |
| `/SPI.SPI_*` | SPI bus to SX1262 |
| `/DIO1`, `/DIO2`, `/BUSY_LoRa`, `/RESET_LoRa` | SX1262 control/status signals |
| `/RFO_TX`, `/RF_P`, `/RF_N` | RF path between SX1262 and FL1 |
| `/RF1_PATH`, `/RF2_PATH`, `/ANT` | RF path between FL1, PE4259, and SMA |

---

## PCB, Stack-up, and Layout

### Dimensions and Statistics

| Parameter | Value |
| :--- | :--- |
| **Actual outline (`Edge.Cuts`)** | 65.4 × 25.45 mm |
| **Board thickness** | 1.6 mm |
| **Copper layers** | 2 (F.Cu, B.Cu) |
| **Footprints** | 39 (including logos and custom footprints) |
| **Pads** | 138 |
| **Vias** | 134 |
| **Track segments** | 229 |
| **Nets** | 39 |
| **Unrouted** | 0 |

> **Audit note:** The legacy document states 70 × 20 mm. That does not match the actual PCB outline. Use **65.4 × 25.45 mm** for mechanical/enclosure work. See AUD-02.

### Stack-up

| Layer | Material / type | Thickness |
| :--- | :--- | :--- |
| F.SilkS | Top silkscreen | — |
| F.Paste | Top solder paste | — |
| F.Mask | Top solder mask | 0.01 mm |
| F.Cu | Copper | 0.035 mm |
| Dielectric 1 | FR-4 core, εᵣ = 4.5, tanδ = 0.02 | 1.51 mm |
| B.Cu | Copper | 0.035 mm |
| B.Mask | Bottom solder mask | 0.01 mm |
| B.SilkS | Bottom silkscreen | — |

Total thickness ≈ **1.6 mm**. This is the standard JLC0216A 2-layer stack-up, not a controlled-impedance stack-up.

### Layer Roles

| Layer | Role |
| :--- | :--- |
| **F.Cu** | Most components, power distribution, SPI, and RF CPWG routing |
| **B.Cu** | Primary ground plane and return path reference; minimal signal routing |
| **F.SilkS** | Component legend and orientation |
| **B.SilkS** | Header labels and artwork; orientation must be verified |

### Layout Strategy

- The B.Cu ground plane is continuous beneath the RF path.
- 134 stitching vias keep F.Cu and B.Cu at the same potential.
- Via fencing flanks the RF path from FL1 → PE4259 → C8 → SMA to contain the field and reduce crosstalk.
- SPI and DIO control traces are kept away from the RF path and crystal.
- The 32 MHz crystal is placed close to U3 with a ground guard.
- All copper pours are tied to GND; no floating copper.
- The RF path is kept as short as possible, without stubs or abrupt width changes.
- Four 2.0 mm plated corner holes provide GND mounting/test points.

### 50 Ω Impedance Analysis

At 920–923 MHz, the copper trace must be treated as a transmission line. When the transceiver (50 Ω), trace (Z₀), and antenna (50 Ω) are not matched, reflections occur:

```text
Γ = (Z_L − Z₀) / (Z_L + Z₀)
VSWR = (1 + |Γ|) / (1 − |Γ|)
Return loss (dB) = −20 log10(|Γ|)
Mismatch loss (dB) = −10 log10(1 − |Γ|²)
```

Analysis parameters:

- FR-4, εᵣ = 4.5;
- H = 1.6 mm;
- T = 0.035 mm;
- f = 925 MHz;
- CPWG with ground plane.

| Scenario | Trace type | W (mm) | S (mm) | H (mm) | Z₀ (Ω) | Status |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Actual Gen 1 design** | CPWG + ground | 0.32 | 0.20 | 1.60 | **76.45** | Mismatch (too high) |
| 50 Ω target on same stack | CPWG + ground | 1.08 | 0.20 | 1.60 | 50.00 | Theoretically 50 Ω, but too wide |
| JLCPCB recommendation | Single-ended microstrip | 2.69 | — | 1.43 | 50.00 | Impractical for 0402/0603 pads |

**Consequences:**

| Z₀ | Γ | VSWR | Return loss | Mismatch loss |
| :---: | :---: | :---: | :---: | :---: |
| 76.45 Ω | 0.209 | 1.53 : 1 | 13.6 dB | ≈ 0.19 dB |
| 40 Ω | −0.111 | 1.25 : 1 | 19.1 dB | ≈ 0.05 dB |
| 30 Ω | −0.250 | 1.67 : 1 | 12.0 dB | ≈ 0.28 dB |

The 30–40 Ω figure comes from the **measured** note in the PCB title block. The 76.45 Ω figure comes from the design calculation in the technical report. Both indicate a mismatch relative to 50 Ω, but the values are inconsistent. The measurement method for 30–40 Ω is undocumented and should not be treated as final. See AUD-03.

**Why Gen 2 uses a 4-layer stack-up:**

- On a 2-layer 1.6 mm board, a 50 Ω CPWG requires a very wide trace (≈ 1.08 mm).
- A wide trace is incompatible with 0402/0603 pads and the PE4259 footprint, creating capacitive discontinuities at every transition.
- With a 4-layer stack-up and ≈ 0.20 mm prepreg to an internal ground plane, 50 Ω CPWG can be achieved at ≈ 0.34 mm width.
- The 4-layer approach preserves manufacturability, impedance consistency, and a continuous internal ground plane.

<details>
<summary>View impedance calculator screenshots</summary>

| Actual Gen 1 (76.45 Ω) | 50 Ω CPWG target |
| :---: | :---: |
| ![Actual impedance](DOCUMENTATION/ACTUAL_IMPEDANCE.png) | ![Target impedance](DOCUMENTATION/TARGET_IMPEDANCE.png) |

| JLCPCB recommendation |
| :---: |
| ![JLCPCB recommended impedance](DOCUMENTATION/JLCPCB_RECOMMENDED_IMPEDANCE.png) |

</details>

### PCB Preview

| Top View (3D Render) | Bottom View (3D Render) |
| :---: | :---: |
| ![Top view](DOCUMENTATION/TOP_VIEW.png) | ![Bottom view](DOCUMENTATION/BOTTOM_VIEW.png) |

<details>
<summary>View layer-by-layer layout</summary>

| Whole Layout | F.Cu | B.Cu |
| :---: | :---: | :---: |
| ![Whole layout](DOCUMENTATION/WHOLE_LAYOUT.png) | ![First layer](DOCUMENTATION/FIRST_LAYER.png) | ![Second layer](DOCUMENTATION/SECOND_LAYER.png) |

</details>

**Schematic files:**

- [Schematic PDF](REPORTS/LoRa_Communication_Module.pdf)
- [Schematic SVG](REPORTS/LoRa_Communication_Module.svg)
- [Technical Report (DOCX)](REPORTS/LoRa_Node_Gen1_Technical_Report.docx)

---

## BOM and Manufacturing

### BOM Summary

| Designator | Value | Footprint | Function |
| :--- | :--- | :--- | :--- |
| C1, C3, C5, C7 | 10 µF | 1206 | Bulk/decoupling for +5 V, +3.3 V, +3.3VA |
| C10, C11, C8 | 47 pF | 0805 | RF DC blocks |
| C2 | 100 nF | 0603 | VBUS decoupling |
| C4 | 10 µF | CP_EIA-3216-18_Kemet-A | +5 V bulk tantalum; **polarity-sensitive** |
| C6 | 470 nF | 1206 | `VREG` DC-DC capacitor |
| C9 | 100 nF | 0805 | `VR_PA` shunt |
| D1 | SMBJ5.0A | SMB | VBUS TVS |
| D2 | SS34 | SMA | Series Schottky, VBUS → +5 V |
| FB1 | Ferrite bead | 0805 | VBUS filter |
| FB2 | Ferrite bead | 0805 | +3.3 V → +3.3VA isolation |
| FL1 | 0900FM15K0039 | Johanson balun/filter | Balun + harmonic filter |
| J1 | USB-C 16P | USB4105-xx-A | 5 V input |
| J2 | 1 × 11 pin | 2.54 mm header | Host interface |
| J3 | SMA | Amphenol 132289 edge-mount | 50 Ω antenna connector |
| L1 | 15 µH | LQH2MCN150K02L | SX1262 internal DC-DC inductor |
| L2 | 27 nH | 0603 | PA bias RF choke |
| R1, R2 | 5.1 kΩ | 0603 | USB-C CC1/CC2 |
| R3 | 10 kΩ | 0603 | NSS pull-up |
| TP1, TP2, TP4, TP6 | GND | 2.0 mm plated hole | Mounting/test points |
| TP3 | +3.3 V | 2.0 × 2.0 mm test pad | Test point |
| TP5 | +5 V | 2.0 × 2.0 mm test pad | Test point |
| U1 | TPS7A2033PDBVR | SOT-23-5 | 3.3 V ultra-low-noise LDO |
| U2 | PE4259 | SC-70-6 | SPDT RF switch |
| U3 | SX1262IMLTRT | QFN-24 4 × 4 mm | LoRa transceiver |
| Y1 | 32 MHz | Crystal 3225 4-pin | Clock reference |

**Total component count:** 34 units (25 BOM lines, including test points and connectors).

> **Manufacturing note:** The `LCSC Part #` column in [`PRODUCTION_FILES/bom.csv`](PRODUCTION_FILES/bom.csv) is empty. This BOM is not ready for direct JLCPCB assembly without part-number mapping. See AUD-04.

### Production Files

| File | Contents |
| :--- | :--- |
| [`PRODUCTION_FILES/LoRa_Node_Project_-_GEN_1_1.zip`](PRODUCTION_FILES/LoRa_Node_Project_-_GEN_1_1.zip) | Gerber, drill, and fabrication files |
| [`PRODUCTION_FILES/bom.csv`](PRODUCTION_FILES/bom.csv) | Bill of Materials |
| [`PRODUCTION_FILES/positions.csv`](PRODUCTION_FILES/positions.csv) | Component positions / CPL |
| [`PRODUCTION_FILES/designators.csv`](PRODUCTION_FILES/designators.csv) | Designator list |
| [`PRODUCTION_FILES/netlist.ipc`](PRODUCTION_FILES/netlist.ipc) | IPC-D-356A netlist |

### Assembly Notes

- **C4** is a 10 µF tantalum capacitor on the +5 V rail. The original footprint has reversed polarity relative to the schematic; during manual assembly, C4 was rotated 180°. `positions.csv` still records C4 at 0° rotation, so the CPL **must not** be used as-is. Correct the footprint and CPL before the next build.
- **D1** and **D2** are diodes; verify cathode orientation.
- **U3** is a QFN-24 with exposed pad; ensure correct solder paste and reflow.
- **FL1** is an 0805 IPD with pin 1 as `RFO`; verify orientation.
- **J2 pin 1** is VBUS/5 V. Verify continuity before connecting a host.
- **J3** is an SMA edge-mount; verify center pin connection to C8/U2 and shield connection to GND.
- Use ESD precautions when handling the SX1262, PE4259, and FL1.

---

## Errata and Audit

This section combines the errata from the technical report with the results of a re-audit against the design database. The intent is to separate **design issues** from **documentation errors**.

### Summary of Findings

| ID | Severity | Finding | Impact | Status |
| :--- | :--- | :--- | :--- | :--- |
| **ERR-01** | High | RF impedance ≈ 76.45 Ω instead of 50 Ω | Mismatch, reduced range, PA stress | Accepted; Gen 2 uses 4-layer |
| **ERR-02** | High | C4 polarity reversed relative to footprint | Tantalum damage/rupture risk | 180° rotation workaround |
| **AUD-01** | High | J2 pin order in legacy README reversed | Power/SPI miswiring risk | README corrected |
| **AUD-02** | Medium | Legacy board dimensions 70 × 20 mm | Enclosure fit risk | Corrected to 65.4 × 25.45 mm |
| **AUD-03** | Medium | Measured 30–40 Ω vs calculated 76.45 Ω | Actual impedance uncertain | VNA/TDR required |
| **AUD-04** | Medium | LCSC part numbers missing from BOM | Cannot assemble directly | Part mapping required |
| **AUD-05** | Medium | J2 pin 1 is raw VBUS | USB backfeed risk | Usage warning added |
| **AUD-06** | Low | DIO3 unconnected / no TCXO | TCXO configuration will fail | By design |
| **AUD-07** | Low | FL1 passband ends at 928 MHz | Limited margin at 923 MHz | Verification required |

### ERR-01 — RF Impedance Mismatch

**Evidence:**

- Actual RF trace: CPWG W = 0.32 mm, S = 0.20 mm, H = 1.6 mm.
- Calculated result: Z₀ ≈ 76.45 Ω.
- System target: 50 Ω.
- For 50 Ω on the same stack, W must be ≈ 1.08 mm (CPWG) or 2.69 mm (microstrip).

**Impact:**

- Reflection and VSWR > 1.5 : 1.
- Mismatch loss of approximately 0.19 dB at 76.45 Ω.
- Reduced range and PA efficiency; the PA may be stressed at high output power.
- The board is not suitable for long-range or RF certification testing.

**Mitigation:**

- Use only for short-range laboratory evaluation.
- Use a 50 Ω attenuator/load during TX testing.
- Do not operate at maximum power without measurement.
- Gen 2: migrate to a 4-layer stack-up with an internal ground plane, H ≈ 0.20 mm, W ≈ 0.34 mm.

### ERR-02 — C4 Polarity

**Evidence:**

- C4 is a 10 µF tantalum capacitor on the +5 V rail.
- In the `CP_EIA-3216-18_Kemet-A` footprint, pin 1 is the positive terminal.
- Gen 1 netlist: C4 pin 1 = `GND`, pin 2 = `+5V`.
- Therefore, the footprint polarity is reversed relative to the schematic.

**Impact:**

- A tantalum capacitor installed with incorrect polarity can overheat, fail, or rupture.
- A short on the +5 V rail is possible.

**Mitigation:**

- During manual assembly, rotate C4 by 180°.
- Clearly mark the prototype.
- Gen 2: correct the footprint orientation and add DRC/ERC checks.

> **Documentation correction:** The technical report refers to C4 as the “LDO output capacitor.” Per the netlist, C4 is on the **+5 V input rail**, not the LDO output. This is a documentation correction, not a design change.

### AUD-01 — J2 Pin Order Reversed

**Evidence:**

- Actual netlist:
  - Pin 1 = `VBUS`
  - Pin 2 = `/ENABLE_LDO`
  - Pin 3 = `GND`
  - Pin 4 = `+3.3VA`
  - Pin 5 = `/DIO1`
  - Pin 6 = `/BUSY_LoRa`
  - Pin 7 = `/RESET_LoRa`
  - Pin 8 = `MISO`
  - Pin 9 = `MOSI`
  - Pin 10 = `SCK`
  - Pin 11 = `NSS`
- Legacy README listed the reverse order: `NSS → 5V`.

**Impact:**

- If a host is wired according to the legacy order, 5 V may be applied to SPI/NSS pins and GND may be swapped.
- Risk of damage to the SX1262 and host MCU.

**Mitigation:**

- Use the actual pinout table in this README.
- Verify wiring with a multimeter before applying power.
- Correct the silkscreen or cable labels in the next build.

### AUD-02 — Board Dimensions

**Evidence:**

- `Edge.Cuts` rect: (65.3175, 50.5725) to (130.7175, 76.0225).
- Dimensions: 65.4 × 25.45 mm.
- Legacy document: 70 × 20 mm.

**Impact:**

- Enclosure, mounting holes, and mechanical clearance may be incorrect.
- Gen 2 mechanical references may be misleading.

**Mitigation:**

- Use 65.4 × 25.45 mm.
- Re-measure with calipers after receiving the board.
- Update the mechanical documentation.

### AUD-03 — Measured vs Calculated Impedance

**Evidence:**

- PCB title block note: “measured ~30–40 Ohm vs 50 Ohm target.”
- Technical report calculation: Z₀ ≈ 76.45 Ω from trace geometry and stack-up.

**Impact:**

- No fully trusted value for actual impedance.
- The difference may be due to measurement method, actual stack-up, trace width, or interpretation error.

**Mitigation:**

- Perform VNA/TDR measurements on the RF trace.
- Record S11, VSWR, and Z₀ at 920–923 MHz.
- Store measurement data in the repository.
- Use the measured result to decide whether Gen 1 is suitable for a given test.

### AUD-04 — BOM Not Assembly-Ready

**Evidence:**

- All `LCSC Part #` fields in `bom.csv` are empty.
- Some footprints are generic package names (1206, 0805, 0603) without a specific part number.

**Impact:**

- JLCPCB/assembly house cannot order components automatically.
- Risk of incorrect or unavailable parts.

**Mitigation:**

- Map every designator to an LCSC part number.
- Verify value, tolerance, voltage rating, and size.
- Keep the final BOM separate from the draft BOM.

### AUD-05 — J2 Pin 1 Is Raw VBUS

**Evidence:**

- Netlist: J2 pin 1 = `VBUS`.
- D2 is between FB1 and the `+5V` rail, not between J2 and VBUS.
- D2 blocks `+5V` → VBUS, but does not block VBUS → USB host.

**Impact:**

- If an external 5 V source is connected to J2 pin 1 while USB-C is connected, the host USB port may be backfed.
- If USB-C is not connected, J2 pin 1 can be used as a 5 V input, but it still passes through D2 to reach the +5 V rail.

**Mitigation:**

- Do not connect USB-C and an external 5 V supply to J2 simultaneously.
- Label the cable “VBUS / 5 V.”
- For Gen 2, consider a proper ideal-diode/ORing solution.

### AUD-06 — DIO3 Unconnected / No TCXO

**Evidence:**

- U3 pin 6 (`DIO3`) = `unconnected-(U3-DIO3-Pad6)`.
- The clock uses a 32 MHz crystal, Y1.

**Impact:**

- If firmware configures a TCXO via DIO3, the radio will not receive the expected clock.
- Frequency stability depends on the crystal and internal calibration.

**Mitigation:**

- Do not enable TCXO control in firmware.
- Use the 32 MHz crystal configuration.
- Perform image and frequency calibration per the datasheet.

### AUD-07 — FL1 at the Upper Passband Edge

**Evidence:**

- FL1 passband: 862–928 MHz.
- Legal band: 920–923 MHz.
- Second/third harmonics fall within the specified stopbands.

**Impact:**

- Theoretically acceptable, but passband margin above 923 MHz is limited.
- Component tolerance or matching changes may affect performance.

**Mitigation:**

- Measure FL1 S11/S21 at 920, 922, and 923 MHz.
- Verify harmonics at the intended TX power.
- If margin is insufficient, consider an additional filter or an alternative component in Gen 2.

---

## Bring-up and Operation

### Safety Warnings

- Use a current-limited power supply for initial power-up.
- Do not connect an antenna or dummy load without an attenuator when testing high power in the lab.
- Do not connect USB-C and an external 5 V supply to J2 simultaneously.
- Verify C4 polarity before applying power.
- Use an ESD wrist strap when handling the board.

### Bring-up Checklist

1. **Visual inspection**
   - Check for solder bridges, especially on U3 QFN and U2 SC-70.
   - Verify orientation of C4, D1, D2, FL1, and U3 pin 1.
   - Verify that J2 pin 1 is connected to VBUS.

2. **Continuity test**
   - `VBUS` to J1 VBUS and J2 pin 1.
   - `GND` to J1 GND, J2 pin 3, TP1/2/4/6, and SMA shield.
   - `+5V` to TP5 and U1 pin 1.
   - `+3.3V` to TP3 and U1 pin 5.
   - `+3.3VA` to U3 pins 1/10/11 and U2 pin 6.
   - No short between `+5V`, `+3.3V`, `+3.3VA`, and `GND`.

3. **Power-up without RF load**
   - Apply 5 V with a low current limit (e.g., 100 mA).
   - Measure TP5 ≈ 5 V (minus the D2 drop).
   - Drive `ENABLE_LDO` HIGH; measure TP3 ≈ 3.3 V.
   - Measure `+3.3VA` at J2 pin 4.
   - Check quiescent current; power down immediately if it is excessive.

4. **Clock and SPI**
   - Verify the 32 MHz crystal with an oscilloscope/probe.
   - Reset the SX1262 and wait for `BUSY` LOW.
   - Read the chip register/version over SPI.
   - Verify SPI mode and clock against the datasheet.

5. **RF TX**
   - Configure DIO2 as the RF switch control.
   - Use a 50 Ω load/attenuator.
   - Start at low power; measure frequency, output power, and harmonics.
   - Increase power gradually while monitoring current and temperature.

6. **RF RX**
   - Connect a signal generator through an attenuator.
   - Measure RSSI/PER at known signal levels.
   - Compare against the calculated sensitivity.

7. **Antenna test**
   - Perform only after conducted testing is complete.
   - Use a 920–923 MHz antenna with good VSWR.
   - Comply with duty-cycle and EIRP limits.

### Quick Verification Table

| Point | Expected value | Notes |
| :--- | :--- | :--- |
| TP5 | ≈ 5 V | After FB1 and D2; Schottky drop is normal |
| TP3 | ≈ 3.3 V | Only when `ENABLE_LDO` is HIGH |
| J2 pin 4 | ≈ 3.3 V | +3.3VA rail |
| U3 pin 7 (`VREG`) | Per internal DC-DC | Measure with a scope; use care |
| U3 pin 24 (`VR_PA`) | PA bias | Do not short to GND |
| U2 pin 4 | 0 V or 3.3 V | Follows DIO2 |
| J3 center | Connected to C8/U2 pin 5 | No DC path to ground |

---

## Firmware Integration

Gen 1 has no onboard MCU. The host must provide SPI, reset, busy, DIO1, and LDO enable control.

### Recommended Initialization Sequence

```text
1. Set ENABLE_LDO = HIGH.
2. Wait for +3.3V and +3.3VA to stabilize.
3. Reset SX1262:
   - NRESET = LOW for at least 100 µs.
   - NRESET = HIGH.
   - Wait for BUSY = LOW.
4. Configure DIO2 as RF switch control.
5. Select DC-DC regulator mode.
6. Calibrate the image for the 920–923 MHz band.
7. Configure the PA for SX1262.
8. Set the RF frequency to 920–923 MHz.
9. Configure LoRa parameters (SF, BW, CR, preamble, sync word).
10. Configure DIO1 IRQ.
11. Enter TX or RX mode.
```

### Key Configuration

| Item | Value / note |
| :--- | :--- |
| **DIO2 as RF switch** | Enable; DIO2 HIGH = TX, LOW = RX |
| **DIO3 / TCXO** | Do not enable; DIO3 is unconnected |
| **Regulator** | Internal DC-DC, with L1 15 µH and C6 470 nF |
| **Frequency** | 920–923 MHz; start at 923 MHz for testing |
| **PA** | SX1262 high-power PA; start at low power |
| **SPI** | NSS active low; SCK maximum 16 MHz; check BUSY |
| **Logic level** | 3.3 V; do not apply 5 V to SPI pins |
| **NSS** | 10 kΩ pull-up to +3.3VA; safe during host boot |
| **Reset** | Active LOW; do not leave floating |
| **DIO1** | Configure as IRQ (TxDone/RxDone/Timeout) |

### Pseudocode

```c
/* Pseudocode; API names depend on the SX126x driver in use. */

enable_ldo(true);
delay_ms(10);

sx126x_reset();
sx126x_wait_busy_low();

sx126x_set_standby(SX126X_STANDBY_RC);
sx126x_set_regulator_mode(SX126X_REGULATOR_DC_DC);
sx126x_set_dio2_as_rf_switch(true);
sx126x_set_dio3_as_tcxo_ctrl(false);

sx126x_calibrate_image(920, 923);
sx126x_set_pa_config(/* SX1262 PA config */);
sx126x_set_rf_frequency(923000000);

sx126x_set_packet_type(SX126X_PACKET_TYPE_LORA);
sx126x_set_modulation_params(/* SF, BW, CR */);
sx126x_set_packet_params(/* preamble, header, payload, CRC, invertIQ */);

sx126x_set_dio_irq_params(/* TxDone | RxDone | Timeout */);
sx126x_set_tx_params(/* power, ramp time */);
```

> Always refer to the SX1261/2 datasheet and the selected driver. The function names above are illustrative, not a final API.

---

## Test Plan

| No. | Test | Method | Criteria / target | Status |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Visual and polarity | Microscope / visual | No solder bridges; C4 correct | Required |
| 2 | Short test | Multimeter | No short between rails | Required |
| 3 | +5 V rail | DMM | ≈ 5 V after D2 | Required |
| 4 | +3.3 V rail | DMM | 3.3 V ± 3% | Required |
| 5 | +3.3VA rail | DMM/scope | 3.3 V, low noise | Required |
| 6 | LDO enable | DMM | LDO off when EN LOW, on when HIGH | Required |
| 7 | Crystal | Scope/counter | 32 MHz within tolerance | Required |
| 8 | SPI | Logic analyzer | Stable communication, correct BUSY | Required |
| 9 | TX frequency | Spectrum analyzer | 920–923 MHz | Required |
| 10 | TX power | Power meter | Per setting, within limits | Required |
| 11 | Harmonics | Spectrum analyzer | Per regulatory limits | Required |
| 12 | S11/VSWR | VNA | Target < 2:1; Gen 1 likely fails | Important |
| 13 | RX sensitivity | Signal generator + BER/PER | Close to −148 dBm plus front-end loss | Important |
| 14 | Range test | RSSI/PER | Short-range, line-of-sight | Laboratory |
| 15 | Thermal | Thermal camera/thermocouple | No excessive hotspots | Important |
| 16 | Current consumption | DMM/scope | RX/TX per datasheet | Important |

**Estimated link budget (typical, not measured):**

| Direction | Block | Loss/Gain | Result |
| :--- | :--- | :---: | :---: |
| TX | SX1262 PA | +22.0 dBm | +22.0 dBm |
| TX | FL1 insertion loss | −1.1 dB | +20.9 dBm |
| TX | PE4259 insertion loss | −0.35 dB | +20.55 dBm |
| TX | C8 47 pF | ≈ −0.01 dB | +20.54 dBm |
| TX | Antenna gain (2 dBi example) | +2.0 dBi | **≈ +22.54 dBm EIRP** |
| RX | Antenna + C8 + PE4259 + FL1 | ≈ −1.86 dB | — |
| RX | Chip sensitivity | −148 dBm | **≈ −146.1 dBm** |

The figures above are estimates based on datasheets. Impedance mismatch, component tolerance, and actual layout can degrade performance.

---

## Limitations and Roadmap

### Gen 1 Limitations

- **RF impedance is not 50 Ω** on the 0.32 mm CPWG trace.
- **2-layer 1.6 mm stack-up** cannot achieve 50 Ω with narrow traces.
- **C4 polarity** is reversed in the original footprint.
- **No TCXO**; DIO3 is unconnected.
- **No onboard MCU**; the host must provide SPI and control.
- **No RF shield**; susceptible to external interference.
- **No onboard antenna**; a 920–923 MHz antenna must be connected to SMA J3.
- **USB-C is power-only**; D+/D− and SBU are not connected.
- **J2 pin 1 is raw VBUS**; USB backfeed risk.
- **No fuse/resettable polyfuse** on the 5 V path; use a current-limited supply.
- **BOM has no LCSC part numbers**.
- **No stored VNA/power measurement data**.
- **Not certified** for commercial use.

### Gen 2 Roadmap

| Area | Improvement |
| :--- | :--- |
| **Stack-up** | 4-layer, internal ground plane, ≈ 0.20 mm prepreg |
| **Impedance** | 50 Ω CPWG at ≈ 0.34 mm width |
| **Footprint** | Correct C4 polarity and add DRC |
| **Clock** | Consider TCXO if required |
| **RF** | Shield, additional filtering, and passband margin |
| **Power** | Ideal diode/ORing for dual input |
| **Manufacturing** | BOM with LCSC part numbers and test fixture |
| **Documentation** | Store VNA, power, and sensitivity data |

---

## Repository Structure

```text
LoRa_Project/
├── README.md                         # This complete documentation
├── DATASHEETS/                       # Component datasheets
│   ├── SX1261.PDF
│   ├── Semtech SX1262 Application.pdf
│   ├── Johanson_0900FM15K0039001E.pdf
│   ├── PE4259_Peregrine_Semiconductor.pdf
│   └── tps7a20.pdf
├── DOCUMENTATION/                    # 3D renders, layers, and impedance screenshots
│   ├── ACTUAL_IMPEDANCE.png
│   ├── BOTTOM_VIEW.png
│   ├── FIRST_LAYER.png
│   ├── JLCPCB_RECOMMENDED_IMPEDANCE.png
│   ├── SECOND_LAYER.png
│   ├── TARGET_IMPEDANCE.png
│   ├── TOP_VIEW.png
│   └── WHOLE_LAYOUT.png
├── KICAD_ARCHIVES/                   # Native KiCad project
│   ├── LoRa_Communication_Module.kicad_pcb
│   ├── LoRa_Communication_Module.kicad_pro
│   └── LoRa_Communication_Module.kicad_sch
├── PRODUCTION_FILES/                 # Fabrication and assembly files
│   ├── LoRa_Node_Project_-_GEN_1_1.zip
│   ├── bom.csv
│   ├── designators.csv
│   ├── positions.csv
│   └── netlist.ipc
└── REPORTS/                          # Technical report and schematic exports
    ├── LoRa_Communication_Module.pdf
    ├── LoRa_Communication_Module.svg
    └── LoRa_Node_Gen1_Technical_Report.docx
```

---

## References

### Datasheets and Application Notes

- Semtech, **SX1261/SX1262 Data Sheet**, Rev. 1.1, December 2017.
- Semtech, **SX1262 Application Note**.
- Johanson Technology, **0900FM15K0039001E — 862–928 MHz Impedance-matched Filter for Semtech SX126x**.
- Peregrine Semiconductor, **PE4259 — SPDT High Power UltraCMOS RF Switch, 10 MHz–3.0 GHz**.
- Texas Instruments, **TPS7A20 — 300 mA Ultra-Low-Noise LDO**.

### Regulations and Standards

- **Permenkominfo No. 2 of 2023** on the Use of Radio Frequency Spectrum under Class Licence.
- **Kepmenkominfo No. 260 of 2024** on Technical Standards for Short-Range Devices (SRD).
- **LoRaWAN Regional Parameters — AS923-2**.

### Project Documents

- [`REPORTS/LoRa_Node_Gen1_Technical_Report.docx`](REPORTS/LoRa_Node_Gen1_Technical_Report.docx) — full technical report.
- [`REPORTS/LoRa_Communication_Module.pdf`](REPORTS/LoRa_Communication_Module.pdf) — schematic PDF.
- [`REPORTS/LoRa_Communication_Module.svg`](REPORTS/LoRa_Communication_Module.svg) — schematic SVG.

---

## License and Credits

**Design and documentation:** Maulana Farizki (`Kelepon_goreng`).

This repository does not include an explicit `LICENSE` file. For reuse, redistribution, or commercial use, contact the project owner. The design includes third-party work (footprints, logos, and datasheets) that is subject to the respective licenses.

---

## Glossary

| Term | Meaning |
| :--- | :--- |
| **AS923-2** | LoRaWAN regional parameter set for the 920–923 MHz band |
| **CPWG** | Coplanar Waveguide with Ground |
| **DC block** | Series capacitor that blocks DC while passing RF |
| **EIRP** | Effective Isotropic Radiated Power |
| **IPD** | Integrated Passive Device |
| **LDO** | Low-Dropout Regulator |
| **PA** | Power Amplifier |
| **SPDT** | Single-Pole Double-Throw |
| **SRD** | Short-Range Device |
| **VSWR** | Voltage Standing Wave Ratio |
| **Z₀** | Characteristic impedance |

---

## Documentation Changelog

| Date | Version | Change |
| :--- | :--- | :--- |
| 2026-10-26 | Rev 1 | Hardware design and technical report |
| 2026-12-08 | README v1.1 | Complete documentation; pinout, dimensions, BOM, and impedance audit reconciliation |
| 2026-12-08 | README v1.2 | Technical English rewrite for electronics engineering review |

---

> **Disclaimer:** Gen 1 is a discontinued laboratory prototype. The information in this README is compiled from the design files, netlist, BOM, datasheets, and available technical report. Always verify the physical board by measurement before use. RF transmitter operation must comply with the applicable Indonesian spectrum regulations.
