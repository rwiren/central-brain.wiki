# 🦅 Central Brain: ADS-B Security & Intelligence

Welcome to the documentation for the **Central Brain**, a distributed sensor fusion platform designed to detect GPS spoofing, monitor airspace integrity, and visualize airport operations in real-time.

---
## 📚 1. Documentation & Guides
* **[Hardware Setup](https://github.com/rwiren/central-brain/wiki/Hardware-Setup)** - Component selection, assembly, and Precision Timing (PPS).
* **[Data Schema](https://github.com/rwiren/central-brain/wiki/Data-Schema)** - InfluxDB measurements (`local_aircraft_state` vs `global_aircraft_state`) and unit definitions.
* **[Grafana Dashboards](https://github.com/rwiren/central-brain/wiki/Grafana-Dashboards)** - Deep dive into the Central Command (C2) interface.

---

## 🧠 2. Logic Engines & Intelligence
The system runs three Python-based microservices to analyze traffic in real-time.

* **[Logic Engine: Runway Tracker](https://github.com/rwiren/central-brain/wiki/Logic-Engine:-Runway-Tracker)** - **(NEW v1.4)** Virtual Air Traffic Controller. Detects Landing, Takeoff, Taxiing, and Aborts using Physics & Vector logic.
* **[Logic Engines and Intelligence](https://github.com/rwiren/central-brain/wiki/Logic-Engines-and-Intelligence)** - Overview of the Spoof Detector and Physics Guard algorithms.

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
[![System Data Flow](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/mermaid_complex_diagram-2.png)](https://github.com/rwiren/central-brain/wiki/System-Visualization-&-Logic-Architecture)