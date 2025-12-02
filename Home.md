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

## 📐 5. End-to-End System Architecture

[![Mermaid Complex Diagram](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/mermaid_complex_diagram-2.png)](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/mermaid_complex_diagram-2.png)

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

## 🤖 6. Artificial Intelligence & ML
* **[AI Research & Models](https://github.com/rwiren/central-brain/wiki/Artificial%E2%80%90Intelligence)** - Deep learning for anomaly detection. Details on the Dual-Model architecture (LSTM Trajectory Prediction + Autoencoder Reconstruction) running on the Apple Silicon training pipeline and RPi5 inference edge.

---

## 🔬 Model Selection: The "Architecture Battle"

To determine the optimal model for Edge Deployment (Raspberry Pi 5), we conducted a head-to-head battle between a standard **LSTM** (Long Short-Term Memory) and a **GRU** (Gated Recurrent Unit).

### 1. The Hypothesis
While we train on a high-power Apple M4 Max, the inference happens on a Raspberry Pi that is already busy decoding RF signals (`readsb`) and writing databases (`InfluxDB`). We tested whether the mathematically simpler GRU could match the accuracy of the heavier LSTM.

### 2. The Results
The GRU outperformed the LSTM by an order of magnitude in accuracy, while being significantly lighter.

| Metric | LSTM (Standard) | GRU (RPi Optimized) | Result |
| :--- | :--- | :--- | :--- |
| **MSE (Error)** | `0.000031` | **`0.000002`** | **15x Improvement** |
| **MAE (Absolute)** | `0.002878` | **`0.000587`** | **Precise Tracking** |
| **Behavior** | Showed bias/offset during stable flight and panic during deceleration. | Tracked physics (inertia/momentum) near perfectly. | **Stable** |

### 3. Visual Proof
In the chart below, notice how the **LSTM (Red)** hallucinates the altitude (offset by ~800ft) and spikes during speed changes. The **GRU (Blue)** tracks the Actual path (Black) almost pixel-perfectly.

![Architecture Battle](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/evaluations/battle_lstm_vs_gru_20251202-062217.png)

### 4. Engineering Decision: Why GRU for RPi5?
Even though our training laptop (M4 Max) can handle the LSTM easily, we selected the **GRU** for the Raspberry Pi for three operational reasons:

1.  **Math Efficiency:** An LSTM has 4 "gates" (Input, Forget, Output, Cell) requiring 4 matrix multiplications per data point. The GRU has only 3 gates. This results in **~25% fewer calculations per second**, freeing up CPU cycles for the software defined radio.
2.  **Latency:** When tracking 200+ targets simultaneously in a busy airspace (e.g., HEL/EFHK), that 25% savings translates to lower latency, ensuring alerts are generated in real-time.
3.  **Thermal Management:** The RPi5 acts as a sensor node in various environments. A lighter model generates less heat, preventing CPU throttling during summer operations.


---

### 🆘 Troubleshooting
TBA



