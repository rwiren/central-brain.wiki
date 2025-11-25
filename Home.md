# 🧠 Central Brain Wiki

Welcome to the technical documentation for the **Secure Skies / Central Brain** project. This wiki contains detailed reference materials, mathematical theory, and hardware guides that complement the main repository.

### 1. Hardware Build Guide

Details on component selection, assembly, and configuration for the Central Brain host hardware, split between the RPi 4 Sensor Node and the RPi 5 Central Brain.

* **[Complete Hardware Setup Guide](Hardware-Setup)**

---

### 2. [Deep Logic & Theory](Logic-Engines)
* **Spoofing Detection:** The math behind Euclidean distance checks.
* **Physics Guard:** Mach number calculations and vertical rate limits.
* **Runway Geofencing:** Polygon definitions for EFHK runways.

### 3. [Data Schema Reference](Data-Schema)
* **InfluxDB Structure:** Full breakdown of `local_aircraft_state` vs `global_aircraft_state`.
* **Field Dictionaries:** Type definitions and unit conversions (Knots vs Meters/sec).
* **[Full Data Schema](https://github.com/rwiren/central-brain/wiki/Data-Schema)**

### 4. [Dashboards & Visualization](Grafana-Dashboards)
* **Panel Explanations:** How to interpret the "Signal Noise Floor" vs "Active Targets".
* **JSON Models:** Importable dashboard configurations.
* **Alerting Rules:** How visual thresholds (Green/Red) are triggered.
* **[Command Center Configuration](Grafana-Dashboards)** 

### 5. [MLAT / TDoA](MLAT-Verification)
* **Concept:** Time Difference of Arrival explained.
* **Synchronization:** How we sync clocks between nodes.
* **[MLAT Concept explanation](https://github.com/rwiren/central-brain/wiki/MLAT-Verification)**
* **[Cool :-) Network Planner Tool](https://github.com/rwiren/central-brain/wiki/Tools:-Network-Planner)**

---

### 🆘 Troubleshooting
TBA
