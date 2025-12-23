# VTOL rcplane — Pixhawk + Raspberry Pi (Project Wiki)

> Student-built VTOL rcPlane combining fixed-wing efficiency with multicopter VTOL capability.  
> Companion computer (Raspberry Pi) for high-level autonomy, Pixhawk 2.4.8 for low-level flight control.

---

## 🔎 Table of contents
- [Project Summary](#project-summary)  
- [System Architecture (interactive)](#system-architecture-interactive)  
- [Hardware — current BOM (summary)](#hardware---current-bom-summary)  
- [Software Stack & Integration](#software-stack--integration)  
- [Current Status & Progress tracker](#current-status--progress-tracker)  
- [Testing, Tuning & Flight Plan](#testing-tuning--flight-plan)  
- [Project Management & Repo Layout](#project-management--repo-layout)  
- [References & Useful Links (collapsible)](#references--useful-links-collapsible)  
- [FAQ / Next steps](#faq--next-steps)

---

## Project Summary
This repository documents a 10-week semester project to design, build and demonstrate a small-scale **QuadPlane VTOL**: a winged airframe that uses vertical motors for takeoff/landing and transitions to fixed-wing forward flight for efficient cruise. The system uses:

- **Pixhawk 2.4.8** running ArduPlane (QuadPlane mode) for attitude control, VTOL transitions and mission execution.  
- **Raspberry Pi 4 (8 GB)** as a companion computer for MAVLink control, video streaming, and higher-level perception (obstacle detection/avoidance).  
- A ~2 m wingspan foam airframe, tilt motors for VTOL, servos for control surfaces, and 4S LiPo power.

---

## System Architecture (interactive)

<details>
<summary><strong>Click to expand: Architecture diagram & data flow</strong></summary>

### High level flow
1. **Pilot / Ground Station** ↔ Telemetry Radio (433/900 MHz) ↔ **Pixhawk**  
2. **Raspberry Pi** ↔ Pixhawk (UART / MAVLink) — high-level commands, vision triggers, logs  
3. **Pi Camera** → GStreamer → Ground Laptop (UDP) for live HD video  
4. **Sensors:** GPS/Compass (on Pixhawk), Ultrasonic (Pi or Pixhawk) → used for safety/avoidance  
5. **Power & distribution:** 4S LiPo → ESCs & PDB → motors/servos → Pixhawk power module

### Interaction notes
- Pixhawk handles fast control loops (stabilization) and executes AUTO missions.  
- Raspberry Pi runs DroneKit/pymavlink scripts for mission automation, perception-triggered actions, and video streaming.  
- Use MAVLink messages to command mode switches, upload missions and request telemetry.

</details>

---

## Hardware — current BOM (summary)

> This is a short summary. Full BOM with links and prices is stored in `hardware/bom_components.md`.

| # | Component | Qty | Unit Price (₹) | Purpose |
|---|-----------|-----:|---------------:|---------|
| 1 | Raspberry Pi 4 Model-B (8GB) | 1 | 9,499 | Companion computer |
| 2 | 64GB MicroSD (Class 10) | 1 | 699 | OS & logs |
| 3 | ReadytoSky 3115 900KV motor | 2 | 2,499 | Tilt VTOL motors |
| 4 | ReadytoSky 30A ESC | 2 | 749 | ESCs for motors |
| 5 | Tower Pro MG995 servos | 6 | 369 | Control surfaces + tilt |
| 6 | Digital servo tester | 1 | 139 | Bench/test tool |
| 7 | GeniusX 4S 8000 mAh LiPo | 2 | 6,299 | Main + spare battery |
| 8 | Pi Camera v2 (8MP) | 1 | 1,749 | Video & vision |
| 9 | GYUS42 ultrasonic sensor | 1 | 1,499 | Obstacle sensing |
|10 | XT60 connector pair | 1 | 30 | Power connections |
|11 | YRRC 433 MHz telemetry kit | 1 | 7,899 | Pixhawk ↔ GCS telemetry |

> ✅ Want the BOM totals or vendor links added inline? See [FAQ / Next steps](#faq--next-steps)

---

## Software Stack & Integration

- **Flight stack:** ArduPlane + QuadPlane enabled on Pixhawk (Q_ENABLE=1). Configure QuadPlane parameters and transitions in the `firmware/pixhawk/` folder.  
- **Companion computer:** Raspberry Pi OS (64-bit). Use `python3`, `dronekit`/`pymavlink` for MAVLink control.  
- **Vision & stream:** `OpenCV` experiments on Pi; `GStreamer` for low-latency UDP video streaming.  
- **GCS:** Mission Planner (Windows) for parameter tuning, mission upload, and telemetry monitoring.

### Example roles (Pi ↔ Pixhawk)
- Pi: autonomous mission launcher, vision-based obstacle trigger, video stream host.  
- Pixhawk: stabilized flight, smooth transitions, failsafe and RTL.

---

## Current Status & Progress tracker

- Repo scaffold: ✅ `README.md`, `hardware/`, `firmware/`, `docs/`, `tests/`, `logs/`  
- BOM: 🔄 In progress (see `hardware/bom_components.md`)  
- Parts ordered: ⏳ Some parts ordered; Pixhawk kit pending  
- Bench tests: ⏳ servo & ESC tests planned (Week 7)  
- First VTOL hover: ⏳ planned for Week 8  
- Autonomous waypoint flight: ⏳ planned for Week 9

### Progress checklist
- [x] Repo & Project Board created  
- [x] BOM drafted  
- [ ] Hardware ordered & received  
- [ ] Bench power wiring & smoke test  
- [ ] Pixhawk configuration + hardware-in-loop checks  
- [ ] Tethered VTOL hover  
- [ ] Autonomous mission test + obstacle demo  
- [ ] Final report & presentation

---

## Testing, Tuning & Flight Plan

- **Bench tests:** servo directions, tilt mechanism range, ESC/map throttle curve.  
- **Safety:** use a kill-switch, tethering during first hover tests, and a smoke-stop during power-up.  
- **Tuning:** follow ArduPilot QuadPlane tuning guide (stabilize rate PIDs first, then transition parameters).  
- **Data logging:** store `.bin`/`.log` from Pixhawk and Pi logs in `logs/` for each test.

---

## Project Management & Repo Layout
Use GitHub Projects (Kanban) for weekly tasks. Link issues to cards for traceability (design → dev → test → done).

---

## References & Useful Links (collapsible)

<details>
<summary>Click to view references</summary>

1. ArduPilot QuadPlane overview — https://ardupilot.org/plane/docs/quadplane-overview.html  
2. PX4 QuadPlane & FunCub docs — https://docs.px4.io/ (vtol_quadplane guides)  
3. Pixhawk / Pixhawk kit vendors & wiring guides — (Robu, Zbotic, FlyRobo links)  
4. DroneKit / pymavlink tutorials (YouTube / examples)  
5. Instructables & community QuadPlane builds for tilt/servo mechanics

(Full references and the list of sources used in project planning are stored in `docs/references.md`.)

</details>

