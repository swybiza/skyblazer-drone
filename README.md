<div align="center">

# SkyBlazer — Custom FPV Racing Quadcopter

**A from-scratch, hand-built FPV quadcopter designed for full manual (Acro) flight —
an electrical-engineering platform for power electronics, BLDC motor control, RF links, embedded firmware and, later, onboard autonomy.**

![Status](https://img.shields.io/badge/status-pre--flight%20testing-orange)
![Firmware](https://img.shields.io/badge/firmware-Betaflight-blue)
![Radio](https://img.shields.io/badge/radio%20link-ExpressLRS%202.4%20GHz-informational)
![Power](https://img.shields.io/badge/power-4S%20%2F%206S%20LiPo-yellow)
![Domain](https://img.shields.io/badge/domain-Electrical%20Engineering-purple)

<img src="docs/images/build-electronics-wiring.jpg" alt="SkyBlazer quadcopter on the workbench during electronics integration" width="420">

</div>

---

### At a glance

- **Integrated four subsystems end-to-end:** high-current power path, 3-phase BLDC motor drive, 2.4 GHz control link and 5.8 GHz video link.
- **Electrical design decisions documented and justified:** power distribution, voltage rails, noise/EMI mitigation, antenna placement.
- **Analysis before hardware:** motor-speed, current-budget, thrust-to-weight and flight-time calculations; RF wavelength and antenna sizing.
- **Engineering process:** incremental verification plan (continuity → current-limited power-up → failsafe → flight), version-controlled configuration, build log.

---

## Contents

1. [Project Summary](#1-project-summary)
2. [Engineering Objectives](#2-engineering-objectives)
3. [System Architecture](#3-system-architecture)
4. [Hardware Specification & Design Rationale](#4-hardware-specification--design-rationale)
5. [Engineering Analysis](#5-engineering-analysis)
6. [Electrical Design](#6-electrical-design)
7. [Build Process](#7-build-process)
8. [Firmware & Configuration](#8-firmware--configuration)
9. [Verification & Test Plan](#9-verification--test-plan)
10. [Challenges & Lessons Learned](#10-challenges--lessons-learned)
11. [Roadmap](#11-roadmap)
12. [Skills Demonstrated](#12-skills-demonstrated)
13. [Safety & Compliance](#13-safety--compliance)
14. [About the Author](#14-about-the-author)

---

## 1. Project Summary

| | |
|---|---|
| **Type** | Personal engineering project — independent design, sourcing, assembly and configuration |
| **Platform** | Quadcopter, X configuration, carbon-fibre frame |
| **Flight mode** | Acro (rate mode) — angular-rate stabilisation only, no self-levelling |
| **Flight controller** | STM32 F4-based FC running Betaflight |
| **Control link** | ExpressLRS 2.4 GHz (RadioMaster transmitter) |
| **Video link** | Analog 5.8 GHz FPV (Caddx Ratel 2 + Rush Tank Solo) |
| **Status** | Hardware integrated and configured · Pre-flight checks in progress |

The project covers the full lifecycle of a small UAV: requirements, component selection
under weight/power/cost constraints, mechanical assembly, power-distribution wiring and soldering,
firmware configuration, and a structured test plan leading to first flight and PID tuning.
The airframe is intended to serve later as a test-bed for onboard computing (object tracking,
telemetry, assisted manoeuvres).

---

## 2. Engineering Objectives

| # | Objective | Success criterion |
|---|---|---|
| O1 | Build a reliable, agile quadcopter flyable in full Acro mode | Stable hover and controlled manoeuvres with no oscillation or desyncs |
| O2 | Understand the complete control loop: sensors → FC → ESC → motors | Able to explain and adjust every stage (gyro filtering, PID, DShot, motor output) |
| O3 | Tune the flight controller methodically | Documented PID/filter changes backed by Blackbox logs |
| O4 | Produce professional documentation | Reproducible build: BOM, wiring, configuration and test records in this repo |
| O5 | Prepare the platform for onboard computing | Spare UART and power budget reserved for a companion computer (Raspberry Pi / ESP32) |

---

## 3. System Architecture

```mermaid
flowchart LR
    subgraph GND[Ground]
        TX[RadioMaster<br/>Transmitter<br/>ELRS 2.4 GHz]
        GOG[FPV Goggles<br/>5.8 GHz]
    end

    subgraph AIR[Airframe]
        BAT[LiPo 4S/6S<br/>XT60] --> ESC[4-in-1 ESC<br/>30A BLHeli_S]
        ESC -->|VBAT| FC[Flight Controller<br/>F4 + Betaflight<br/>IMU / Gyro]
        RX[SpeedyBee ELRS<br/>Receiver] -->|CRSF over UART| FC
        FC -->|DShot signal x4| ESC
        ESC --> M1[Motor 1] & M2[Motor 2] & M3[Motor 3] & M4[Motor 4]
        CAM[Caddx Ratel 2<br/>FPV Camera] -->|Analog video| FC
        FC -->|Video + OSD| VTX[Rush Tank Solo<br/>VTX]
        FC -.->|SmartAudio control| VTX
    end

    TX -. RC link .-> RX
    VTX -. video downlink .-> GOG
```

**Signal flow.** Pilot commands are sent over the ExpressLRS link and delivered to the flight
controller via the CRSF serial protocol. The FC fuses gyro data in a high-rate PID loop and
commands the four motors through the 4-in-1 ESC using the digital DShot protocol.
In parallel, the camera feed passes through the FC's OSD chip (battery voltage, flight time, warnings)
and is transmitted to the goggles by the VTX, whose channel and power are set from the FC via SmartAudio.

**Power flow.** The LiPo feeds the ESC directly (high-current path). The FC receives battery
voltage from the ESC harness and generates the regulated 5 V / 9–10 V rails for the receiver,
camera and VTX.

---

## 4. Hardware Specification & Design Rationale

| Subsystem | Component | Why this choice |
|---|---|---|
| Motors | **SPHINX FS2405, 1835 KV** (×4) | Stator size and KV suited to 6S high-voltage, high-efficiency flight; also usable on 4S with reduced top speed |
| Flight controller | **F4 V3S FC, Betaflight** | Mature, well-supported F4 MCU; enough UARTs for receiver, VTX control and a future companion computer; integrated OSD |
| ESC | **4-in-1, 30 A per channel, BLHeli_S** | Single-board ESC simplifies wiring and reduces weight; DShot support; matched to FC stack-mount |
| FPV camera | **Caddx Ratel 2** | Low-latency analog camera with strong dynamic range (good in high-contrast outdoor light) |
| Video transmitter | **Rush Tank Solo** | Adjustable output power, SmartAudio control from the FC, robust thermal design |
| Radio link | **RadioMaster TX + SpeedyBee ELRS 2.4 GHz RX** | ExpressLRS offers low latency, high update rate and long range with a small, light receiver |
| Battery | **LiPo 4S (14.8 V) / 6S (22.2 V), XT60** | 4S for initial, gentler testing; 6S for full performance |

> Components were selected after comparing specifications, community test data and reviews
> (notably the build guides of YouTuber *HORDER SAM*), and sourced via AliExpress to stay within a student budget.

A detailed bill of materials with weights and costs is maintained in [`docs/BOM.md`](docs/BOM.md).

---

## 5. Engineering Analysis

Back-of-the-envelope calculations used during component selection. Values marked *est.*
are estimates to be replaced with measured data after bench and flight testing.

### 5.1 Motor speed

No-load motor speed is approximately `RPM = KV × V`:

| Pack | Nominal V | Full-charge V | No-load RPM (nominal) | No-load RPM (full) |
|---|---|---|---|---|
| 4S | 14.8 V | 16.8 V | ≈ 27,200 | ≈ 30,800 |
| 6S | 22.2 V | 25.2 V | ≈ 40,700 | ≈ 46,200 |

Under load, propeller drag typically reduces this by 15–25 %. Moving from 4S to 6S raises the
achievable RPM by ~50 %, which is why 4S is used for safer first flights and 6S for full performance.

### 5.2 Thrust-to-weight ratio

```
TWR = (4 × max thrust per motor) / all-up weight (AUW)
```

Design target: **TWR ≥ 6 : 1** for responsive freestyle/race flight. Per-motor thrust will be taken
from the manufacturer's thrust table for the chosen propeller, and AUW will be measured with the battery installed
(see [`docs/BOM.md`](docs/BOM.md)).

### 5.3 Current and ESC margin

- 4 motors × peak current must stay within both the ESC rating (4 × 30 A) and the battery's continuous
  discharge capability (`C-rating × capacity`).
- Example: a 1,300 mAh 100C pack can supply 130 A continuous, comfortably above the expected peak draw.
- **Check:** the ESC's maximum cell count must be verified against the pack before flying on 6S.

### 5.4 Flight time estimate

```
t_flight [min] ≈ (usable capacity [Ah] × 0.8) / average current [A] × 60
```

The 0.8 factor reserves 20 % capacity to protect the LiPo. Average current will be read from
Blackbox/OSD after the first flights to replace the estimate with measured values.

---

## 6. Electrical Design

### 6.1 Power distribution

```mermaid
flowchart LR
    BAT["LiPo 4S/6S<br/>14.8–25.2 V"] -->|XT60, high-current leads| CAP["Bulk low-ESR<br/>capacitor"]
    CAP --> ESC["4-in-1 ESC<br/>4 × 3-phase<br/>MOSFET bridges"]
    ESC -->|3 phases each| M["4 × BLDC motors"]
    ESC -->|VBAT + GND + signals<br/>stack harness| FC["Flight controller"]
    FC --> R5["5 V regulator"] --> RX["ELRS receiver"]
    FC --> RV["Video supply rail"] --> CAM["FPV camera"] & VTX["VTX"]
    FC --> DIV["Resistor divider"] --> ADC["MCU ADC<br/>battery voltage"]
```

- **Two current domains.** The motor current (tens of amps) flows only through the battery leads,
  ESC and motor phases. Low-current electronics are supplied from regulated rails on the FC, keeping
  sensitive circuits off the high-current path.
- **Voltage-range check.** Every component's input range was checked against the rail feeding it, and the
  ESC and VTX were checked against the **full-charge 6S voltage (25.2 V)**, not only the nominal 22.2 V.
- **Battery voltage sensing.** VBAT is scaled through a resistor divider into the MCU's 3.3 V ADC.
  The scale factor is calibrated in Betaflight against a multimeter reading, so low-voltage warnings are accurate.

### 6.2 LiPo characteristics used in the design

| Parameter | Per cell | 4S | 6S |
|---|---|---|---|
| Fully charged | 4.20 V | 16.8 V | 25.2 V |
| Nominal | 3.70 V | 14.8 V | 22.2 V |
| Land warning (under load) | ≈ 3.50 V | 14.0 V | 21.0 V |
| Never discharge below | 3.00 V | 12.0 V | 18.0 V |

These thresholds are configured as OSD warnings to protect the pack.

### 6.3 BLDC motor drive & DShot

- Each motor is a **3-phase brushless (BLDC)** machine driven by a three half-bridge MOSFET stage in the ESC.
- **BLHeli_S** firmware uses **sensorless commutation**: it detects the back-EMF zero crossing on the
  un-driven phase to time six-step commutation — no hall sensors needed.
- The FC commands the ESC with **DShot600**, a digital serial protocol:

| Field | Bits | Notes |
|---|---|---|
| Throttle value | 11 | 0–2047 (values 48–2047 = throttle, lower values = commands) |
| Telemetry request | 1 | |
| Checksum (CRC) | 4 | Detects corrupted frames |
| **Frame** | **16** | 600 kbit/s → ≈ 1.67 µs/bit → ≈ 27 µs per frame |

  Compared with analog PWM, DShot needs no ESC calibration, is immune to small timing drift, and
  rejects corrupted commands through the checksum.

### 6.4 Noise, EMI & vibration

| Source | Effect | Mitigation |
|---|---|---|
| MOSFET switching & lead inductance | Voltage spikes on the battery bus can reach above pack voltage and damage the ESC or FC | Low-ESR bulk capacitor at the ESC power pads, voltage rating with margin above 25.2 V; short battery leads |
| High-current wiring near signal lines | Noise coupled into gyro, receiver and video (lines in the FPV image) | Physical separation of power and signal wiring; twisted signal pairs where possible |
| Motor / propeller vibration | Mechanical noise on the gyro → hot motors, oscillation | Soft-mounted FC stack; Betaflight gyro and D-term low-pass filtering; RPM filtering planned (see Roadmap) |

### 6.5 RF links & antennas

| Link | Frequency | Wavelength λ = c/f | Quarter-wave element |
|---|---|---|---|
| Control (ExpressLRS) | 2.4 GHz | ≈ 12.5 cm | ≈ 3.1 cm |
| Video (analog VTX) | 5.8 GHz | ≈ 5.2 cm | ≈ 1.3 cm |

- The two links are in separate bands, so they do not interfere directly; their antennas are still
  mounted apart.
- **Carbon fibre is conductive and blocks RF**, so the antennas are mounted to protrude clear of the frame,
  with the receiver's two antenna elements at an angle to each other to reduce orientation-dependent fades.
- Video antenna polarisation (RHCP/LHCP) must match the goggles' antenna.
- **The VTX is never powered without an antenna attached**, since the RF output stage can be damaged by reflected power.

---

## 7. Build Process

| Stage | Work performed | Status |
|---|---|---|
| 1. Requirements & research | Defined performance goals, compared frames, motors, ESCs and radio systems | ✅ Done |
| 2. Sourcing | Ordered and inspected all components | ✅ Done |
| 3. Mechanical assembly | Frame assembly, motor mounting, stack installation with vibration dampers | ✅ Done |
| 4. Power & signal wiring | Soldered XT60 lead, motor wires to ESC, ESC–FC harness, receiver, camera and VTX | ✅ Done |
| 5. Firmware & configuration | Flashed and configured Betaflight: ports, receiver, motor direction, modes, OSD | ✅ Done |
| 6. Pre-flight verification | Continuity / short check, smoke-stopper power-up, motor direction, failsafe test | 🚧 In progress |
| 7. Maiden flight & tuning | Hover test on 4S, then PID and rate tuning using Blackbox logs | ⏳ Planned |

<p align="center">
  <img src="docs/images/build-assembly-stage1.jpg" alt="Stage 3: frame, motors and stack during mechanical assembly" width="380">
  &nbsp;
  <img src="docs/images/build-electronics-wiring.jpg" alt="Stage 4: electronics integration and wiring on the bench" width="380">
  <br>
  <em>Left: mechanical assembly, receiver antenna and VTX before mounting. Right: electronics integration on the bench.</em>
</p>

A dated, step-by-step record is kept in the [build log](docs/build-log.md).

---

## 8. Firmware & Configuration

- **Firmware:** Betaflight, configured through Betaflight Configurator.
- **Receiver:** CRSF protocol on a dedicated UART; ELRS receiver bound to the transmitter.
- **Motor protocol:** DShot; motor order and direction verified in the Motors tab.
- **Modes:** Arm switch, Acro as the default flight mode, Angle mode available on a switch for first hovers, Beeper.
- **Failsafe:** Configured to drop motors on signal loss (verified before first flight).
- **OSD:** Battery voltage, mAh consumed, flight timer, RSSI / link quality, warnings.
- **VTX:** SmartAudio control from the FC — band/channel/power selectable from the goggles' OSD menu.

The full configuration dump (`diff all`) will be stored in [`config/`](config/) so the build is reproducible
and every tuning change is tracked under version control.

---

## 9. Verification & Test Plan

Testing follows an incremental, risk-reducing order. Full procedure and results table:
[`docs/test-plan.md`](docs/test-plan.md).

1. **Bench — unpowered:** visual inspection, continuity check, no short between battery leads.
2. **Bench — first power-up:** through a smoke-stopper / current-limited supply.
3. **Bench — configuration:** receiver channels, switch modes, motor order & direction (props off).
4. **Bench — failsafe:** turn off transmitter → motors must disarm.
5. **Flight — hover test:** 4S, open field, Angle mode, short duration; check motor temperatures after landing.
6. **Flight — Acro:** progressive manoeuvres; record Blackbox data.
7. **Tuning:** iterate PID/filter settings against Blackbox gyro traces and motor-temperature checks.

**Planned electrical measurements**

| Measurement | Instrument | Purpose |
|---|---|---|
| VBAT ripple during motor spin-up (with / without bulk capacitor) | Oscilloscope | Quantify switching noise and validate the capacitor choice |
| DShot signal integrity at the ESC input | Oscilloscope | Verify clean edges and bit timing (≈ 1.67 µs/bit at DShot600) |
| Regulated rail voltages under load | Multimeter / oscilloscope | Confirm rails stay within component input ranges |
| VBAT ADC calibration | Multimeter vs. OSD reading | Calibrate Betaflight voltage scale for accurate low-battery warnings |
| Thrust, current and efficiency per motor | Thrust stand + power meter | Measured thrust curve, g/W efficiency, real TWR |

---

## 10. Challenges & Lessons Learned

- **Wiring in tight spaces** — planning wire lengths and routing before soldering avoids stress on pads
  and keeps the signal wires away from high-current paths (reduces electrical noise on the gyro).
- **Component compatibility** — voltage ratings (ESC cell count, VTX input range), connector types and
  mounting patterns (stack hole spacing) must be checked as a system, not part by part.
- **Configuration before flight** — most first-flight failures (wrong motor direction, wrong motor order,
  missing failsafe) can be caught on the bench with props removed.
- **Documentation as engineering practice** — keeping a build log and versioned configuration makes
  debugging and tuning traceable.

*This section will be expanded with flight-test findings.*

---

## 11. Roadmap

- [ ] Complete pre-flight verification and maiden flight
- [ ] PID and rate tuning with Blackbox analysis
- [ ] Flash Bluejay ESC firmware to enable bidirectional DShot and Betaflight RPM filtering
- [ ] Oscilloscope measurements of supply ripple and DShot signal (see section 9)
- [ ] Build a simple thrust stand (load cell + HX711 + microcontroller) to measure thrust and efficiency
- [ ] Publish measured data: AUW, thrust-to-weight, current draw, flight time
- [ ] Record and publish FPV flight footage
- [ ] Telemetry dashboard (battery, link quality, GPS) via ELRS telemetry / MAVLink-style data
- [ ] Companion computer (Raspberry Pi / ESP32) on a spare UART for onboard processing
- [ ] Computer-vision features: object tracking or line-following, tested first in simulation
- [ ] Publish all configuration files and code as open source

---

## 12. Skills Demonstrated

| Area | Skills |
|---|---|
| Systems engineering | Requirements definition, component trade-offs, integration of mechanical, electrical and RF subsystems |
| Power electronics | High-current power distribution, LiPo characteristics, bulk decoupling, current & voltage budgets |
| Motor control | 3-phase BLDC drive, sensorless back-EMF commutation, DShot digital protocol |
| Electronics & assembly | Soldering (power and fine-pitch signal pads), wiring for EMI, multimeter-based verification |
| Embedded / firmware | Betaflight configuration, serial protocols (CRSF, SmartAudio), DShot motor control |
| Control systems | PID control loop, rate-mode flight dynamics, filter tuning (in progress) |
| RF & communications | 2.4 GHz ExpressLRS control link, 5.8 GHz analog video, wavelength/antenna sizing, polarisation and placement |
| Testing & safety | Incremental test planning, failsafe validation, risk-reduction procedures |
| Documentation | Technical write-up, version-controlled configuration, build log |

---

## 13. Safety & Compliance

- All flights are performed in open areas away from people, buildings and airports, in accordance with
  local civil aviation regulations.
- Props are always removed during bench work and configuration.
- LiPo batteries are charged with a balance charger, monitored, and stored at storage voltage in a fire-safe bag.
- A failsafe is configured and tested before every first flight after a configuration change.

---

## 14. About the Author

Electrical Engineering student at Ben-Gurion University of the Negev, with a strong interest in
power electronics, embedded systems, RF, robotics and AI.
I built SkyBlazer to learn by doing — taking a real system from component selection through electrical
integration and testing — and as a stepping stone towards smart, autonomous systems.

**Looking for:** a student position in electrical / hardware / embedded engineering.

📫 **Contact:** <!-- Add your LinkedIn / email here --> LinkedIn · Email

---

<sub>This repository is actively maintained. Updates include flight-test results, configuration files and tuning data.</sub>
