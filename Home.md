# 🦅 Central Brain: ADS-B Security & Intelligence

Welcome to the documentation for the **Central Brain**, a distributed sensor fusion platform designed to detect GPS spoofing, monitor airspace integrity, and visualize airport operations in real-time.

---
## 📚 1. Documentation & Guides
* **[Hardware Setup](https://github.com/rwiren/central-brain/wiki/Hardware-Setup)** - Component selection, assembly, and Precision Timing (PPS).
* **[Data Schema](https://github.com/rwiren/central-brain/wiki/Data-Schema)** - InfluxDB measurements (`local_aircraft_state` vs `global_aircraft_state`) and unit definitions.

---

## 🧠 2. Logic Engines & Intelligence

* **[Logic Engine: Runway Tracker](https://github.com/rwiren/central-brain/wiki/Logic-Engines-and-Intelligence)** - Virtual Air Traffic Controller. Detects Landing, Takeoff, Taxiing, and Aborts.

* **[Logic Engine: Spoofing and Physics](https://github.com/rwiren/central-brain/wiki/Logic-Engines)** - Logic behind Spoofing and Physics Detection.

* **[MLAT Verification & TDoA Physics](https://github.com/rwiren/central-brain/wiki/MLAT-Verification)** - Multilateration explained (2D / 3D).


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

This diagram illustrates the data lifecycle within the ecosystem, detailing how raw RF signals are transformed into actionable security intelligence across a distributed multi-node architecture.

**1. The Sensing Layer (Node 1: RPi4 Sensor)**
The remote physical interface responsible for signal acquisition.
* **Signal Path:** Captures 1090MHz signals via Antenna/RTL-SDR and decodes them into structured aircraft messages (`Readsb Feeder`).
* **Precision Timing:** Utilizes a **GNSS / RTK** module for high-precision PPS (Pulse Per Second) timing, essential for multilateration.
* **Health:** A `Telegraf Agent` sidecar pushes hardware telemetry (CPU/Temp) downstream.

**2. The Central Brain (Node 2: RPi5 Server)**
The core processing unit for data fusion and analysis.
* **Ingestion:** Aggregates raw TCP streams from sensors and enriches them with global "Truth Data" fetched from **FlightRadar24** and **OpenSky Network**.
* **Data Lake (InfluxDB):** The central hub storing all local positions, global references, system health, and alerts for real-time querying.
* **Logic Engines:** Independent microservices analyzing the stream:
    * **Physics Guard:** Flags impossible maneuvers (e.g., Mach > 0.95).
    * **Runway Tracker:** Geofences aircraft to detect landing/takeoff events.
    * **Spoof Detector:** Compares *Local* vs. *Truth* data; triggers alerts if drift > 2km.

**3. The Action Layer**
* **Output:** **Grafana** renders the [Command Dashboard](https://github.com/rwiren/central-brain/wiki/Grafana-Dashboards) while critical alerts are published to **MQTT**.
* **Red Team:** The **Spoof Simulator** validates defense logic by injecting synthetic attack vectors into the datastore.


### 📐 End-to-End System Architecture

This diagram illustrates the complete data lifecycle within the **Central Brain** ecosystem, detailing how raw RF signals are transformed into actionable security intelligence across a distributed multi-node architecture.

#### **1. The Sensing Layer (Node 1: RPi4 Sensor)**
The remote physical interface responsible for raw signal acquisition. It is designed to be lightweight and stateless to minimize maintenance at the edge.
* **Signal Path:** A high-gain antenna captures **1090MHz** ADS-B signals, which are demodulated by an **RTL-SDR** dongle and decoded into digital frames by the `Readsb Feeder`.
* **Precision Timing:** Utilizes a **GNSS / RTK** module to provide high-precision **PPS (Pulse Per Second)** timestamping, which is essential for future Multilateration (MLAT) calculations.
* **Health Telemetry:** A `Telegraf Agent` sidecar monitors CPU temperature, load, and disk usage, pushing metrics downstream to the central database to ensure sensor uptime.

#### **2. The Central Brain (Node 2: RPi5 Server)**
The core processing unit where data fusion, storage, and advanced analysis occur.
* **Ingestion & Aggregation:**
    * **Readsb Aggregator:** Receives the raw TCP stream from remote sensors and converts it into a normalized JSON API for internal microservices.
    * **External Truth:** The `fr24-poller` and `adsb-feeders` services fetch global reference data from **FlightRadar24** and **OpenSky Network** via HTTPS. This "Truth Data" provides the baseline for spoofing detection.
* **Data Lake (InfluxDB):** The central persistence layer. It stores all local positions, global references, system health metrics, and security alerts for real-time querying and historical analysis.
* **Logic Engines:** A suite of independent Python microservices that analyze the data stream in real-time:
    * **Runway Tracker (FIDS):** Acts as a virtual ATC. It uses **Vector Logic** (Heading alignment) to assign runways and a **Ground Clamp** physics filter to distinguish between Landing, Takeoff, and Taxiing events.
    * **Spoof Detector:** Validates signal integrity by cross-referencing the *Local Sensor* view against the *External Reference* view. If the spatial drift exceeds **2.0 km**, it triggers a `GPS SPOOFING DETECTED` alert.
    * **Physics Guard:** Monitors kinematic integrity, flagging impossible maneuvers (e.g., speeds > **Mach 0.95** or vertical rates > **6000 fpm**).

#### **3. The Action Layer**
The system's output interfaces for operators and automated response systems.
* **Visualization:** **Grafana** queries InfluxDB to render the **Central Command (C2) Dashboard**, providing a unified view of airspace traffic, security alerts, and sensor health.
* **Alerting:** Critical security events (Spoofing, Physics Violations) are published to the local **MQTT Broker** (`aviation/alerts`) for immediate notification or downstream automation.
* **Red Team Tools:** The **Spoof Simulator** validates the defense logic by injecting synthetic attack vectors (fake GPS data) directly into the datastore to ensure the watchdog services are active and responding correctly.


---

### 🆘 Troubleshooting
TBA

