# 🦅 Central Brain: ADS-B Security & Intelligence

Welcome to the documentation for the **Central Brain**, a distributed sensor fusion platform designed to detect GPS spoofing, monitor airspace integrity, and visualize airport operations in real-time.

---
## 📚 1. Documentation & Guides
* **[Hardware Setup](https://github.com/rwiren/central-brain/wiki/Hardware-Setup)** - Component selection, assembly, and Precision Timing (PPS).
* **[Data Schema](https://github.com/rwiren/central-brain/wiki/Data-Schema)** - InfluxDB measurements (`local_aircraft_state` vs `global_aircraft_state`) and unit definitions.
* **[Squawk Codes](https://github.com/rwiren/central-brain/wiki/Reference:-Squawk-Codes)** - Reference: Squawk codes.

---

## 🧠 2. Logic Engines & Intelligence
The system runs Python-based microservices to analyze traffic in real-time.

* **[Logic Engine: Runway Tracker](https://github.com/rwiren/central-brain/wiki/Logic-Engines-and-Intelligence)** - Virtual Air Traffic Controller. Detects Landing, Takeoff, Taxiing, and Aborts.

* **[Logic Engine: Spoofing and Physics](https://github.com/rwiren/central-brain/wiki/Logic-Engines)** - Logic behind Spoofing and Physics Detection.

* **[MLAT-Verification](https://github.com/rwiren/central-brain/wiki/MLAT-Verification)** - Multilateration explained (2D / 3D).

---

## 📊 3. Visualization
* **[Grafana Dashboards](https://github.com/rwiren/central-brain/wiki/Grafana-Dashboards)** - Deep dive into the Central Command (C2) interface and the new Live Runway panel.
* **[Reference: Squawk Codes](https://github.com/rwiren/central-brain/wiki/Reference:-Squawk-Codes)** - Guide to transponder codes (7700 Emergency, 7500 Hijack, etc).

---

## 🛡️ 4. Tools & Red Team
We authenticate our defenses by simulating attacks.

* **[Tools: Red Team Suite](https://github.com/rwiren/central-brain/wiki/Tools:-Red-Team-Suite)** - Scripts to inject fake GPS spoofing and hypersonic targets (`physics_test.py`).
* **[Tools: Network Planner](https://github.com/rwiren/central-brain/wiki/Tools:-Network-Planner)** - Utility for calculating optimal MLAT receiver placement.

---

## 📐 Architecture Overview

[![Mermaid Complex Diagram](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/mermaid_complex_diagram-2.png)](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/mermaid_complex_diagram-2.png)

---

### 🆘 Troubleshooting
TBA

