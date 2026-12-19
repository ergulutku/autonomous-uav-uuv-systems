# autonomous-uav-uuv-systems
Sanitized software and integration documentation covering Teknofest UAV, TÜBİTAK High School UAV, and Unmanned Underwater Systems projects.

# Autonomous UAV & UUV Systems Documentation

> Sanitized engineering notes covering software workflows, perception interfaces, and system verification across unmanned aerial and underwater vehicle competitions.

---

## 📌 Overview
Unmanned aerial vehicles (UAVs) and unmanned underwater vehicles (UUVs) operate under strict timing, sensor noise, and reliability constraints. This repository consolidates high-level architectural notes and verification practices from multi-season competition work without exposing restricted team source code.

---

## 🎯 Timeline & Responsibilities
- **Teknofest UAV (2022–2023):** Software team member supporting mission logic and integration workflows.
- **Teknofest Unmanned Underwater Systems (2024–2025):** Team Captain & primary Software/Hardware Lead (*NDB* entry).
- **TÜBİTAK High School UAV Competition:** Project submissions in February 2025 and February 2026.

---

## ⚙️ Core Technical Domains

### 1. Vision & Perception Interfaces
- Modular camera frame ingestion and lightweight pre-processing pipelines.
- Clean separation between perception outputs (target coordinates, bounding metadata, confidence scores) and downstream mission control.
- Handling degraded visibility, lighting shifts, or partial occlusions with explicit fallback flags.

### 2. Mission State & Control Flow
- Pre-mission self-checks, sensor sanity validation, and fail-safe state transitions on dropped frames or stale telemetry.
- Structured event logging so post-run reviews can separate perception misses from actuator or communication delays.

### 3. Hardware-in-the-Loop & Bench Verification
A staged validation sequence reduces field risk before live runs:

| Stage | Objective | Exit Criteria |
| :--- | :--- | :--- |
| **Unit & Logic Checks** | Verify state transitions and edge cases | Deterministic outputs on synthetic inputs |
| **Telemetry Replay** | Stress-test parsing and timing under load | Zero unhandled exceptions or buffer stalls |
| **Bench / Tethered Run** | Validate power rails, sensors, and actuation | Stable nominal readings under fault injection |
| **Controlled Field Run** | Confirm end-to-end mission behavior | Clean abort/recovery logs and target metrics |

---

## 🧩 Illustrative Interface Contract (Pseudo-Code)

```python
# Conceptual boundary between perception and mission control (illustrative only)
def step_mission(frame_packet, telemetry_state, current_mode):
    if not telemetry_state.is_healthy or frame_packet.is_stale:
        return "HOLD_SAFE", None

    target = frame_packet.primary_target
    if target is not None and target.confidence >= CONF_THRESHOLD:
        return "TRACK_TARGET", target.vector

    return current_mode, None

