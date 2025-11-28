# 📊 System Visualization & Logic Architecture

The `central-brain` project utilizes **Grafana** sitting on top of **InfluxDB** to visualize real-time sensor fusion data from the BalenaOS fleet. To prevent operator information overload, the visualization strategy follows a **"Two-Tier" Architecture**, strictly separating *Operational Status* from *Engineering Diagnostics*.

---

## 1. 🦅 Central Command (C2) Dashboard
**Purpose:** High-level situational awareness, airspace security, and "Go/No-Go" status.
**Target Audience:** Security Analyst / Operator.
**Design Philosophy:** "Heads-Up Display" (HUD). High contrast, large metrics, minimal noise.

> **Operational Question:** "Is the airspace secure, and is the sensor grid trustworthy?"

![Central Command Dashboard](https://github.com/rwiren/central-brain/blob/main/assets/central_dahboard.jpg?raw=true)

### 🧠 Key Panels & Logic Engines

#### **A. Capture Efficiency Gauge**
A calculated performance metric that determines how "blind" the local sensor is compared to the global truth.
* **The Logic:** It compares the count of unique aircraft UUIDs (`icao24`) detected by the local SDR against the count reported by the OpenSky Network for the same geographic bounding box.
* **Grafana Intelligence:**
    * Uses a **Math Expression** to handle division by zero (if network is down).
    * **> 100% (Purple):** "Hyper-Local" Event. The local sensor is detecting low-altitude drones or aircraft that the global network cannot see (below their horizon).
    * **< 10% (Red):** Critical Failure. Indicates antenna obstruction, cable loss, or severe gain mismatch.

#### **B. GPS Integrity Status**
A binary security indicator derived from the backend `spoof-detector` container.
* **Green (Secure):** Local GNSS coordinates match OpenSky multilateration data within a tight tolerance (<100m).
* **Red (Spoofed):** Systematic drift >200m detected across multiple targets. This indicates a potential localized GPS spoofing attack shifting the sensor's perceived reality.

#### **C. Max Radar Range**
A dynamic calculation of the effective surveillance horizon.
* **Query Logic:** Queries the `readsb` or `flight_ops` table for the maximum distance of any currently tracked object.
    ```sql
    SELECT max("distance_km") FROM "flight_ops" WHERE $timeFilter GROUP BY time(1m) fill(0)
    ```
* **Tactical Value:** Sudden drops in max range (e.g., from 300km to 50km) at night are normal (atmospheric ducting), but drops during the day indicate jamming or antenna failure.

### 🔮 Roadmap: C2 Enhancements
* **NIDS Integration:** Correlate GPS signal loss with Suricata logs to detect WiFi de-auth attacks (common in multi-vector drone jamming).
* **Signal Heatmap:** A polar plot visualizing the antenna's gain pattern to identify physical blind spots (buildings/terrain).

---

## 2. 🛠 Infrastructure & Diagnostics Dashboard
**Purpose:** Deep-dive hardware telemetry, signal physics, and root-cause analysis.
**Target Audience:** Systems Engineer / Sysadmin.
**Design Philosophy:** "Glass Cockpit." Dense time-series data for trend analysis.

> **Operational Question:** "Why is the system degraded?"

### 🛰 Feature Spotlight: Adaptive GPS Integrity Monitoring

The system features a **Self-Healing Visualization Logic** that adapts to hardware degradation. It monitors the U-Blox chipset state and automatically switches data sources to prevent "No Data" gaps during signal fades.

![GPS Integrity State Transitions](https://github.com/rwiren/central-brain/blob/main/assets/gps_fix_status.jpg?raw=true)

#### 🟩 State 1: 3D Fix (Secure)
* **Condition:** Receiver is locked on **>6 satellites** with strong geometry.
* **Data Source:** High-precision error estimates (`epx`, `epy`) from the `gps_detailed` table.
* **Logic:** The system calculates the exact error margin in meters.
    * *Query Strategy:* Uses `fill(previous)` to maintain solid trend lines even if the hardware update rate fluctuates.

#### 🟥 State 2: No Fix (Jammed/Disconnected)
* **Condition:** Complete loss of GNSS signal (L1 frequency) or USB disconnect.
* **Data Source:** `gps_tpv` status code = 0.
* **Logic:** This triggers a critical **"Deadman Switch" Alert**. If the container cannot communicate with `/dev/ttyACM0`, the dashboard immediately flags a hardware failure or active jamming event.

#### 🟨 State 3: 2D Fix (Degraded)
* **Condition:** System is tracking <4 satellites (e.g., window obstruction, multipath interference, or weak signal).
* **The Problem:** In this state, U-Blox chipsets often stop calculating precise error statistics to save bandwidth, causing standard dashboards to show "No Data."
* **The Solution:** The dashboard uses a **Fallback Query** to monitor **Raw Satellite Count** (`uSat`) and **Basic Error** (`eph`) from the `gps_data` table. This ensures the operator still has visibility into the *degradation* rather than seeing a blank screen.

### 📉 Key Diagnostic Panels

#### **A. Systematic Drift Analysis**
Three synchronized graphs (Lat, Lon, Alt) plotting the delta between the *Local Sensor* and *OpenSky Network*.
* **Normal:** Lines hover near 0.
* **Attack:** Lines diverge sharply in one direction (vector spoofing).

#### **B. RF Signal Noise Floor**
Monitors the `rssi` (Received Signal Strength Indicator) of the 1090MHz band.
* **Query Logic:** Queries the `aircraft` table for live signal levels.
    ```sql
    SELECT mean("Sig") FROM "aircraft" WHERE $timeFilter GROUP BY time($__interval) fill(linear)
    ```
* **Analysis:** A rising noise floor suggests wideband jamming or nearby RF interference (e.g., cell towers).

---

## ⚙️ Backend Logic Engines

The visual layer is powered by a microservices architecture running on **BalenaOS**.

### 1. `spoof-detector` (Custom Python Service)
This is the analytical "Brain" of the operation.
* **Input:** Subscribes to local MQTT ADS-B stream + OpenSky REST API.
* **Algorithm:** Performs a Haversine distance calculation between the *reported* position of an aircraft (via ADS-B) and the *calculated* position (via Time-Difference-of-Arrival from OpenSky).
* **Trigger:** If the spatial delta exceeds the threshold (e.g., >200m) for >30 seconds, it writes a `spoof_alarm` tag to InfluxDB.

### 2. `watchdog` (Reliability Service)
* **Function:** Monitors the health of the USB bus and Docker containers.
* **Logic:** If the GPS receiver serial buffer (`/dev/ttyACM0`) returns 0 bytes for >60 seconds, the watchdog assumes a driver crash or USB bus lockup. It issues a `balena-engine restart` command to the specific container or reboots the Host OS to restore surveillance capabilities automatically.

### 3. `adsb-feeders` (Data Ingestion)
* **Function:** Wraps `readsb` and `dump1090-fa` to demodulate 1090MHz RF signals.
* **Optimization:** Configured with adaptive gain control to maximize range without introducing noise floor distortion, feeding the "Signal Strength" panels in the Central dashboard.