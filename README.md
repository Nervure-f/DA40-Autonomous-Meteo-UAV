<div align="center">

# ✈️ Autonomous Meteorological UAV
### *Scaled Unmanned Aerial Platform Based on the Diamond DA40*

[🇬🇧 English](README.md) • [🇷🇺 Русский](README_RU.md)

</div>

---

## Project Overview
This repository documents the end-to-end design, aerodynamic analysis, avionics integration, and construction of an autonomous fixed-wing meteorological UAV modeled after the **Diamond DA40**.

The primary engineering objective of this project is to build a reliable unmanned platform for atmospheric data collection **without using a 3D printer**—relying exclusively on accessible materials (extruded polystyrene XPS foam and 3 mm birch plywood) and hand-soldered onboard electronics.

---

## Key Specifications & Aerodynamics

| Parameter | Value | Notes |
| :--- | :---: | :--- |
| **Wingspan ($b$)** | `1400 mm` | Hot-wire cut XPS foam core |
| **Fuselage Length** | `~950 mm` | Birch plywood internal frame + XPS shell |
| **Max Takeoff Weight (MTOW)** | `1.0 – 1.1 kg` | Including battery and meteorological payload |
| **Wing Area ($S$)** | `0.206 m²` | Tapered wing planform |
| **Mean Aerodynamic Chord (MAC)** | `0.147 m` | — |
| **Wing Loading** | `~53.4 g/dm²` | Optimized for stable low-speed flight |
| **Reynolds Number ($Re$)** | `140,000 – 150,000` | At cruise speed |
| **Stall Speed ($V_{stall}$)** | `~8.6 m/s` | ~31 km/h |
| **Cruise Speed ($V_{cruise}$)** | `14 – 15 m/s` | ~50–54 km/h |

---

## System Architecture

### 1. Airframe & Manufacturing
* **Materials:** Extruded polystyrene (XPS) for lifting surfaces and fuselage shaping; 3 mm birch plywood for structural bulkheads, motor mount, and wing spar reinforcement.
* **Fabrication:** Custom-built hot-wire foam cutter for precision wing profiling; manual woodworking without additive manufacturing.

### 2. Avionics & Propulsion
* **Flight Controller:** STM32F405RGT6 running **ArduPilot (ArduPlane)**.
* **Control & Telemetry:** RC-transmitter-free architecture. Fully autonomous mission execution and real-time control from a laptop or smartphone via **HC-12 (433 MHz)** wireless transceivers in **Mission Planner**.
* **Propulsion:** Brushless motor A2212, 30A ESC, 3S LiPo battery.
* **Payload:** Meteorological sensor suite (temperature, humidity, barometric pressure) and a Pitot tube for airspeed measurement.

### 3. Simulation & Design
* **Aerodynamics:** Wing polar analysis and aerodynamic modeling in **XFLR5** (`/aerodynamics/xflr5`).
* **Electronics:** Power distribution and sensor wiring schematics designed in **EasyEDA** (`/electronics/easyeda`).

---

## Repository Structure
* `/aerodynamics` — XFLR5 project files, airfoil coordinates, and aerodynamic calculations.
* `/cad-blueprints` — Scaled 3-view drawings and 1:1 cutting templates.
* `/electronics` — EasyEDA schematics, wiring diagrams, and HC-12 telemetry setup.
* `/firmware-config` — ArduPlane parameter backups and PID tuning logs.
* `/docs` — Step-by-step build log, Bill of Materials (BOM), and flight test reports.
* `/notes` — Personal notes and observations.

---

## Build Progress
- [ ] Concept & scale sizing based on Diamond DA40 3-view blueprints
- [ ] Preliminary aerodynamic calculations ($S$, MAC, $Re$, $V_{stall}$)
- [ ] Wing polar verification & stability analysis in XFLR5
- [ ] Avionics schematic design in EasyEDA & board soldering
- [ ] Hot-wire wing cutting & fuselage assembly
- [ ] Ground tests, SITL simulation & maiden autonomous flight

---

## Author
A slightly weird person.

