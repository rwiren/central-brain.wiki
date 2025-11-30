# 🧠 Central Brain Wiki

Welcome to the technical documentation for the **Secure Skies / Central Brain** project. This wiki contains detailed reference materials, mathematical theory, and hardware guides that complement the main repository.

### 1. [Hardware Build Guide](Hardware-Setup)

* Component Selection & Assembly
* Architecture: RPi 4 Sensor Node vs RPi 5 Central Brain

---

#### ⏱️ Precision Timing Module (The "Heartbeat")
Status: 🟢 Arrived :-)

To enable the high-precision MLAT calculations required for the "Central Brain," I´m upgrading the primary Sensor Node with RTK-grade GNSS hardware. Using [PPS](https://en.wikipedia.org/wiki/Pulse-per-second_signal) over gpio bypasses standard USB latency issues.

---

### 2. [Deep Logic & Theory](Logic-Engines)
* **Spoofing Detection:** The math behind Euclidean distance checks.
* **Physics Guard:** Mach number calculations and vertical rate limits.
* **Runway Geofencing:** Polygon definitions for EFHK runways.

### 3. [Data Schema Reference](Data-Schema)
* **InfluxDB Structure:** Full breakdown of `local_aircraft_state` vs `global_aircraft_state`.
* **Field Dictionaries:** Type definitions and unit conversions (Knots vs Meters/sec).

### 4. [Dashboards & Visualization](Grafana-Dashboards)
* **Panel Explanations:** How to interpret the "Signal Noise Floor" vs "Active Targets".
* **JSON Models:** Importable dashboard configurations.
* **Alerting Rules:** How visual thresholds (Green/Red) are triggered.
* **[Red Team Suite](https://github.com/rwiren/central-brain/wiki//Tools:-Red-Team-Suite)**

### 5. [MLAT / TDoA](MLAT-Verification)
* **Concept:** Time Difference of Arrival explained.
* **Synchronization:** How we sync clocks between nodes.
* **[Cool :-) Network Planner Tool](https://github.com/rwiren/central-brain/wiki/Tools:-Network-Planner)**

---

### 🆘 Troubleshooting
TBA
