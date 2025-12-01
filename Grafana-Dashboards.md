# 📊 System Visualization & Logic Architecture

The `central-brain` project utilizes **Grafana** sitting on top of **InfluxDB** to visualize real-time sensor fusion data from the distributed BalenaOS fleet.

To prevent operator information overload, the visualization strategy follows a strict **"Two-Tier" Architecture**, separating *Operational Status* (C2) from *Engineering Diagnostics*.

> **🕒 Standard Operating Procedure:**
> These dashboards are optimized for a **15-minute** time window to highlight immediate tactical trends and rapid signal changes.
> *Note: Wiki screenshots may depict a 1-hour window solely for demonstration purposes to visualize longer-term data stability.*

---

# 📊 Grafana Dashboards

The **Central Command Dashboard** is the primary interface for the ADS-B sensor network. It fuses real-time signal data with logic-derived events to provide a "Air Traffic Control" style view of the airspace.

[![Central Command v1.4](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/central_dashboard_v1.4.0.png)](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/central_dashboard_v1.4.0.png)
*(Snapshot: v1.4.0 / 2025-12-01)*

---

## ✈️ The Live Runway Panel (FIDS)
This panel acts as an intelligent **Flight Information Display System**. Unlike raw data tables, this view is filtered by a Python logic engine (`runway-tracker`) that applies physics rules to determine aircraft intent.

### Event Classification
The system categorizes traffic into four distinct states based on kinematics:

| Event | Icon | Condition |
| :--- | :--- | :--- |
| **LANDING** | 🛬 | Aircraft is descending (>400 fpm) and aligned with a runway threshold. |
| **TAKEOFF** | 🛫 | Aircraft is climbing (>500 fpm) and accelerating (>100 kts) from a runway. |
| **TAXIING** | 🚕 | Aircraft is on the ground (<100 ft), moving slowly (5-60 kts), with stable vertical speed. |
| **ABORT** | 🚨 | **Critical Event.** Aircraft accelerated to takeoff speed (>80 kts) but stopped before becoming airborne. |

### Runway Logic
The system uses **Vector Mathematics** to assign a specific runway ID to each event.
* **15 / 33:** Calculated based on headings 150° / 330° (±30° tolerance).
* **22 / 04:** Calculated based on headings 220° / 040° (±30° tolerance).
* **GND:** Used when the aircraft is taxiing and heading is irrelevant.

---

## 🌍 Live Traffic Map
* **Data Source:** Real-time `local_aircraft_state` from the RTL-SDR receiver.
* **Features:**
    * **Dark Mode Geometry:** High-contrast overlay for night-ops visibility.
    * **Live Trails:** Visualizes the approach path vectors.
    * **Metadata:** Displays Callsign (e.g., `FIN79K`) directly on the map.

## 🛡️ Security & Integrity
* **Spoof Detection:** Monitors the GPS position drift between the Local Sensor and the Global OpenSky Network. Spikes >2km trigger an alert.
* **Physics Guard:** (Background) Validates that no aircraft violates kinematic laws (e.g., Mach > 0.95 speed breaches).

## ⚙️ System Health
* **Uptime:** Monitors the stability of both the Central Brain (RPi5) and the Remote Sensor (RPi4).
* **Efficiency:** Measures the percentage of locally tracked aircraft vs. total airspace traffic.
* **Message Rate:** The "Pulse" of the RF environment (msg/sec).


## 1. 🦅 Central Command (C2) Dashboard
**Purpose:** High-level situational awareness, airspace security, and "Go/No-Go" status.
**Target Audience:** Security Analyst / Operator.
**Design Philosophy:** "Heads-Up Display" (HUD). High contrast, dark mode, large metrics, minimal noise.

> **Operational Question:** "Is the airspace secure, and is the sensor grid trustworthy?"

[![Central Command Dashboard v0.9](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/central_dashboard_2025-11-30.jpg)](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/central_dashboard_2025-11-30.jpg)
*> **Click the image above to view full size.** (Snapshot: v0.9.0-beta / 2025-11-30)*


### 🧠 Logic Deep Dive: Key Quadrants

#### **A. Live Air Traffic Map (Top Left)**
The geospatial core of the system.
* **Data Source:** Local `readsb` receiver + OpenSky Network correlation.
* **Visualization:** Dark-mode Leaflet map plotting real-time aircraft positions.
* **Tactical Value:** Provides immediate visual confirmation of coverage range and tracking fidelity.

#### **B. System Health & Telemetry (Top Right)**
A "Traffic Light" status monitor for the distributed hardware fleet.
* **Architecture:** Push-based telemetry using `Telegraf`.
    * **Central-Brain:** The RPi5 Server (Local).
    * **RPi4-Sensor:** The Remote Sensor Node (Pushes data over LAN).
* **Status Indicators:**
    * **CPU/Temp:** Green/Orange/Red thresholds prevent thermal throttling surprises.
    * **Message Rate:** Tracks the global volume of ADS-B frames processed per second (e.g., ~50 msg/s).

#### **C. Live Runway Logic (FIDS) (Center Band)**
A dynamic Flight Information Display System powered by the `runway-tracker` service.
* **The Logic:** The backend calculates vector, altitude, and speed relative to the specific geofence of EFHK (Helsinki Vantaa) runways.
* **Visualization:**
    * **Event Icons:** 🛬 (`landing`) vs 🛫 (`takeoff`).
    * **Runway Coloring:** Distinct colors for Runway 15 (Arrivals) vs Runway 22R (Departures).
    * **Value:** Instant situational awareness of airport operations without needing to interpret raw map dots.

#### **D. Security & Spoof Detection (Bottom)**
The "Red Team" defense layer powered by the `spoof-detector` container (`watchdog.py`).
* **The Logic:** Compares **Local Sensor Data** against **Global Truth Data** (OpenSky/FR24) every 15 seconds.
* **Graph:** Plots the "Drift Distance" (Delta in km).
    * **Green Line (Flat):** Normal operation. Local sensor matches global truth.
    * **Red Spike/Fill:** **GPS Spoofing Detected.** The graph fills red when the drift exceeds **2.0 km**, visually screaming "Danger" to the operator.
* **Alert Log:** A tabular history of specific ICAO tags that triggered security rules.

**🛡️ Simulation Note:** The critical alert state (red spike) visible in the screenshot above was generated using the project's Red Team utility: `tools/spoof_simulator.py`. This tool injects synthetic, conflicting telemetry into the datastore to validate the watchdog's detection thresholds and end-to-end alert pipeline.
* **[Spoof Simulator tool](https://github.com/rwiren/central-brain/wiki/Tools:-Spoof-Simulator)**

---

## 2. 🛠 Infrastructure & Diagnostics Dashboard
**Purpose:** Deep-dive hardware telemetry, signal physics, and root-cause analysis.
**Target Audience:** Systems Engineer / Sysadmin.
**Design Philosophy:** "Glass Cockpit." Dense time-series data for trend analysis.

> **Operational Question:** "Why is the system degraded?"

### 🛰 Feature Spotlight: Adaptive GPS Integrity Monitoring

The system features a **Self-Healing Visualization Logic** designed to handle the variable nature of GNSS reception. It monitors the U-Blox chipset state and automatically switches data sources/queries to prevent "No Data" gaps during signal fades.

The dashboard below captures a real-world test event showing the transition between three critical hardware states:

![GPS Integrity State Transitions](https://github.com/rwiren/central-brain/blob/main/assets/gps_fix_status.jpg?raw=true)

#### 🟩 State 1: 3D Fix (Secure)
* **Condition:** Receiver is locked on **>6 satellites** with strong geometry.
* **System Behavior:** Spoofing detection is **Active**. The system compares local coordinates against ADS-B data and calculates error margins in meters.
* **Data Source:** High-precision error estimates (`epx`, `epy`) from the `gps_detailed` table.
* **Smart Query:** Uses `fill(previous)` to maintain solid trend lines even if the hardware update rate fluctuates.

#### 🟥 State 2: No Fix (Jammed/Disconnected)
* **Condition:** Complete loss of GNSS signal (L1 frequency) or USB disconnect.
* **System Behavior:** Immediate **Critical Alert**.
* **Logic:** This acts as a "Deadman Switch." If the container cannot communicate with the hardware path `/dev/ttyACM0`, the dashboard flags a hardware failure or active jamming event.

#### 🟨 State 3: 2D Fix (Degraded)
* **Condition:** System is tracking <4 satellites (e.g., window obstruction, multipath interference, or weak signal).
* **The Problem:** In this state, U-Blox chipsets often stop calculating precise error statistics (EPX/EPY) to save bandwidth, causing standard dashboards to show "No Data."
* **The Solution:** The dashboard automatically falls back to monitoring **Raw Satellite Count** (`uSat`) and **Basic Error** (`eph`) from the `gps_data` table. This ensures the operator still has visibility into the *degradation* rather than seeing a blank screen.

---

## ⚙️ Backend Logic Engines

The visual layer is powered by a distributed microservices architecture running on **BalenaOS**.

### 1. `spoof-detector` (Container: `spoof-detector`)
**Source File:** `watchdog.py`
This is the analytical "Brain" of the operation. It performs real-time data validation by cross-referencing local sensors against global datasets.

* **Input:** Polls **InfluxDB** every 15 seconds to fetch:
    1.  **Truth Data:** `global_aircraft_state` (derived from OpenSky Network/FR24 API).
    2.  **Local Data:** `aircraft` (derived from the local `readsb` receiver).
* **Algorithm:**
    * Matches aircraft by ICAO hex code.
    * Calculates the **Haversine Distance** (Great Circle) between the *Local Report* and the *Network Report*.
* **Trigger:** If the spatial delta exceeds **2.0 km**, it logs a critical alert ("GPS SPOOFING DETECTED") to InfluxDB (`security_alerts`) and publishes a JSON payload to the local **MQTT** broker (`aviation/alerts`).

### 2. `runway-tracker` (Container: `runway-tracker`)
**Source File:** `src/main.py`
* **Function:** Monitors aircraft vectors relative to airport geometry.
* **Output:** Generates `runway_events` in InfluxDB, populating the FIDS table with simple, readable status updates (Landing/Takeoff).

### 3. `adsb-feeders` (Container: `adsb-feeders`)
**Source:** `readsb` / `dump1090-fa`
This container manages the Software Defined Radio (SDR) hardware and data ingestion pipeline.
* **Function:** Demodulates 1090MHz RF signals from the USB receiver.
* **Optimization:** Configured with adaptive gain control to maximize range without introducing noise floor distortion, feeding the "Signal Strength" and "Message Rate" panels in the Central dashboard.

# 🌍 Geospatial Data Assets

The system hosts a local GeoJSON gazetteer to provide airport context on the Grafana Command Center maps. This ensures critical landmark data is available even in offline/air-gapped scenarios.

### Local Airport Database
**Endpoint:** `http://<central-brain-ip>:3000/public/gazetteer/airports.geojson`
**Format:** Standard GeoJSON (`FeatureCollection`)

This file contains the precise coordinates and metadata for major global airports, including the primary operating base **EFHK (Helsinki-Vantaa)**.