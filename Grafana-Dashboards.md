# 📊 System Visualization & Logic Architecture

The `central-brain` project utilizes **Grafana** sitting on top of **InfluxDB** to visualize real-time sensor fusion data from the distributed BalenaOS fleet.

To prevent operator information overload, the visualization strategy follows a strict **"Two-Tier" Architecture**, separating *Operational Status* from *Engineering Diagnostics*.

### 🔗 Quick Navigation
The dashboards features smart links to seamlessly switch contexts:
* **Diagnostics / Central Button:** Located in the top-right toolbar, this instantly toggles between the two dashboards.

> **🕒 Standard Operating Procedure:**
> These dashboards are optimized for a **15-minute** time window to highlight immediate tactical trends and rapid signal changes.

---

# 📊 Grafana Dashboards

## 1. 🦅 Central Command Dashboard

The **Central Command Dashboard** is the primary interface for the ADS-B sensor network. It fuses real-time signal data with logic-derived events to provide a "Air Traffic Control" style view of the airspace.

* **Purpose:** High-level situational awareness, airspace security, and "OK/Not-OK" status.
* **Target Audience:** Security Analyst / Operator.
* **Design Philosophy:** "Heads-Up Display" (HUD). High contrast, dark mode, large metrics, minimal noise.

> **Operational Question:** "Can we trust the system?"

[![Central Command v1.4](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/central_dashboard_v1.4.0.png)](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/central_dashboard_v1.4.0.png)
*(Snapshot: v1.4.0 / 2025-12-01)*

---

### 🧠 Logic Deep Dive: Key Quadrants

#### **A. 🌍 Live Air Traffic Map (Top Left)**
The geospatial core of the system.
* **Data Source:** Real-time from the local RTL-SDR receiver + OpenSky Network correlation.
* **Visualization:** Dark-mode Leaflet map plotting real-time aircraft positions.
* **Tactical Value:** Provides immediate visual confirmation of coverage range and tracking fidelity.
* **Metadata:** Displays Callsign (e.g., `FIN79K`) directly on the map.



#### **B. ⚙️ System Health & Telemetry (Top Right)**
A "Traffic Light" status monitor for the distributed hardware fleet.
* **Architecture:** Push-based telemetry using `Telegraf`.
* **Central-Brain:** The RPi5 Server (Local).
* **RPi4-Sensor:** The Remote Sensor Node (Pushes data over LAN).
* **Uptime:** Monitors the stability of both the Central Brain (RPi5) and the Remote Sensor (RPi4).
* **CPU/Temp:** Green/Orange/Red thresholds prevent thermal throttling surprises.
* **Total Alert Count:** Total Count of Alerts, last hour, currently simulated values only. 
* **Efficiency:** Measures the percentage of locally tracked aircraft vs. total airspace traffic.
* **Message Rate:** Tracks the global volume of ADS-B frames processed per second (e.g., ~26 msg/s).



#### **C. ✈️ Live Runway Logic (FIDS) (Center Band)**
This panel acts as an intelligent **Flight Information Display System**. Unlike raw data tables, this view is filtered by a Python logic engine (`runway-tracker`) that applies physics rules to determine aircraft intent.

* **The Logic:** The backend calculates vector, altitude, and speed relative to the specific geofence of EFHK (Helsinki Vantaa) runways.

The system uses **Vector Mathematics** to assign a specific runway ID to each event.
* **15 / 33:** Calculated based on headings 150° / 330° (±30° tolerance).
* **22 / 04:** Calculated based on headings 220° / 040° (±30° tolerance).
* **GND:** Used when the aircraft is taxiing and heading is irrelevant.

The system categorizes traffic into four distinct states based on kinematics:

| Event | Icon | Condition |
| :--- | :--- | :--- |
| **LANDING** | 🛬 | Aircraft is descending (>400 fpm) and aligned with a runway threshold. |
| **TAKEOFF** | 🛫 | Aircraft is climbing (>500 fpm) and accelerating (>100 kts) from a runway. |
| **TAXIING** |   | Aircraft is on the ground (<100 ft), moving slowly (5-60 kts), with stable vertical speed. |
| **ABORT** | 🚨 | **Critical Event.** Aircraft accelerated to takeoff speed (>80 kts) but stopped before becoming airborne. This is also called "Cancelled Takoff" and will trigger a separate alert.|


**Weather:** Pulls local METAR data from EFHK. Script currently in `system-observer/` folder. 


#### **D. 🛡️  Security & Spoof Detection (Bottom)**
The "Blue Team" defense layer powered by the `spoof-detector` container (`watchdog.py`).
* **The Logic:** Compares **Local Sensor Data** against **Global "Truth" / Reference Data** (OpenSky/FR24) every 15/120 seconds.
* **Graph:** Plots the "Drift Distance" (Delta in km).
    * **Red Line/Fill:** **ADS-B/GPS Spoofing Detected.** The graph fills red when the drift exceeds **2.0 km**, visually screaming "Danger" to the operator.
* **Alert Log:** A tabular history of specific ICAO tags that triggered security rules.

* **Physics Guard:** (Background) Validates that no aircraft violates kinematic laws (e.g., Mach > 0.95 speed breaches).

**🛡️ Simulation Note:** The critical alert state (red spike) visible in the screenshot above was generated using the project's Red Team utility: `tools/spoof_simulator.py`. This tool injects synthetic, conflicting telemetry into the datastore to validate the watchdog's detection thresholds and end-to-end alert pipeline.
* **[Spoof Simulator tool](https://github.com/rwiren/central-brain/wiki/Tools:-Spoof-Simulator)**

---

## 2. 🛠 Infrastructure & Diagnostics Dashboard
* **Purpose:** Deep-dive hardware telemetry, signal physics, and root-cause analysis.
* **Target Audience:** Systems Engineer / RF Specialist.
* **Design Philosophy:** "Glass Cockpit." Dense time-series data for trend analysis and hardware validation.

> **Operational Question:** "Is the hardware performing optimally?"

[![Infrastructure Dashboard v2.2](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/infrastructure_v2.2.png)](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/infrastructure_v2.2.png)

https://github.com/rwiren/central-brain/blob/main/assets/infrastructure_v2.2.png

*(Snapshot: v2.2.0 / 2025-12-02 showing new RF telemetry)*

### 📡 New Feature: RF Performance Monitoring (v2.1.0)
To validate the installation of **1090MHz Bandpass Filters** and **High-Gain Antennas**, the dashboard now includes a dedicated RF Telemetry row powered by the `adsb-logger` service.

#### **A. RSSI Monitor (Signal Quality)**
* **Query:** `SELECT mean("avg_rssi") FROM "adsb_stats"`
* **Visualization:** Smooth time-series with a gradient fill.
* **Interpretation:**
    * **-40dB to -30dB (Yellow):** Weak signal or high noise floor.
    * **-25dB to -15dB (Green/Blue):** **Ideal Operating Range.** This "Sweet Spot" indicates the filter is successfully crushing background noise (GSM/LTE interference) while preserving the ADS-B signal.
    * **>-5dB (Purple):** Signal saturation/clipping (Gain too high).

#### **B. Max Range (Antenna Performance)**
* **Query:** `SELECT max("max_range_km") FROM "adsb_stats"`
* **Visualization:** Area chart plotting the furthest aircraft detected in each 10s window.
* **Value:** Provides immediate visual proof of antenna upgrades (e.g., verifying a jump from 150km to 300km after installing a 60cm antenna).

---

### 🛰 Feature Spotlight: Adaptive GPS Integrity Monitoring

The system features a **Self-Healing Visualization Logic** designed to handle the variable nature of GNSS reception. It monitors the U-Blox chipset state and automatically switches data sources/queries to prevent "No Data" gaps during signal fades.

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

### 📥 Download Dashboard
You can replicate this exact visualization setup by importing the JSON model below:
* **[Infrastructure_Dashboard_v2.1.json](https://github.com/rwiren/central-brain/blob/main/dashboards/Infrastructure_Dashboard_v2.1.json)**

---

# 🌍 Geospatial Data Assets

The system hosts a local GeoJSON gazetteer to provide airport context on the Grafana Command Center maps. This ensures critical landmark data is available even in offline/air-gapped scenarios.

### Local Airport Database
* **Endpoint:** `http://<central-brain-ip>:3000/public/gazetteer/airports.geojson`
* **Format:** Standard GeoJSON (`FeatureCollection`)

This file contains the precise coordinates and metadata for major global airports, including the primary operating base **EFHK (Helsinki-Vantaa)**.