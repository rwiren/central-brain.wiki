# 📊 System Visualization & Logic Architecture

The `central-brain` project utilizes **Grafana** sitting on top of **InfluxDB** to visualize real-time sensor fusion data from the distributed BalenaOS fleet.

To prevent operator information overload, the visualization strategy follows a strict **"Two-Tier" Architecture**, separating *Operational Status* (C2) from *Engineering Diagnostics*.

> **🕒 Standard Operating Procedure:**
> These dashboards are optimized for a **15-minute** time window to highlight immediate tactical trends and rapid signal changes.
> *Note: Wiki screenshots may depict a 1-hour window solely for demonstration purposes to visualize longer-term data stability.*

---

## 1. 🦅 Central Command (C2) Dashboard
**Purpose:** High-level situational awareness, airspace security, and "Go/No-Go" status.
**Target Audience:** Security Analyst / Operator.
**Design Philosophy:** "Heads-Up Display" (HUD). High contrast, large metrics, minimal noise.

> **Operational Question:** "Is the airspace secure, and is the sensor grid trustworthy?"

![Central Command Dashboard](https://github.com/rwiren/central-brain/blob/main/assets/central_dashboard_2025-11-30.jpg?raw=true)

### 🧠 Logic Deep Dive: Key Panels

#### **A. Capture Efficiency Gauge**
A calculated performance metric that determines how "blind" the local sensor is compared to the global truth.
* **The Logic:** It compares the count of unique aircraft UUIDs (`icao24`) detected by the local SDR against the count reported by the OpenSky Network for the same geographic bounding box.
* **The Smart Query:** Uses Grafana Expressions/Transformations to handle "Division by Zero" (if the network is down) and aligns time windows between the two asynchronous data streams.
* **Status Indicators:**
    * **> 100% (Purple): "Hyper-Local" Event.** The local sensor is detecting low-altitude drones or aircraft (e.g., helicopters, GA) that the global network cannot see due to horizon limitations.
    * **< 10% (Red): Critical Failure.** Indicates antenna obstruction, coaxial cable loss, or severe gain mismatch.

* **Status Indicators:**
    * **> 100% (Purple): Local Superiority.** The local sensor is receiving ADS-B messages from low-altitude General Aviation (GA) aircraft, (e.g., helicopters or larger drones) or airport ground traffic that are below the horizon for distant network receivers.
    * **< 10% (Red): Reception Failure.** The local sensor is missing the vast majority of traffic confirmed by the network, indicating antenna obstruction, cable faults, or incorrect gain settings.

#### **B. GPS Integrity Status**
A binary security indicator derived from the backend `spoof-detector` container (`watchdog.py`).
* **Green (Secure):** Local GNSS coordinates match OpenSky multilateration data within a tight tolerance (<100m).
* **Red (Spoofed):** Systematic drift >2.0km detected across multiple targets. This indicates a potential localized GPS spoofing attack shifting the sensor's perceived reality.

#### **C. Max Radar Range**
A dynamic calculation of the effective surveillance horizon based on real physics.
* **Data Source:** Queries the `readsb` table (`cpr_local_range` field) or `flight_ops` for the maximum distance of any currently tracked object.
* **Tactical Value:** Sudden drops in max range (e.g., from 300km to 50km) *at night* are normal (atmospheric ducting), but drops *during the day* indicate jamming or antenna hardware failure.

#### **D. Signal Strength (RF Noise Floor)**
Monitors the signal quality of the 1090MHz band.
* **Query Logic:** Aggregates live signal levels from the `aircraft` table.
    ```sql
    SELECT mean("Sig") FROM "aircraft" WHERE $timeFilter GROUP BY time($__interval) fill(linear)
    ```
* **Analysis:** A rising noise floor (e.g., RSSI moving from -20dB to -5dB) without a corresponding increase in message rate suggests wideband jamming or nearby RF interference (e.g., 4G/5G towers).

### 🔮 Roadmap: Planned Expansions
The following modules are in development to populate the remaining screen real estate on the Central Dashboard:

1.  **MLAT Sync Status:**
    * **Goal:** Visualize the synchronization health of the Multilateration cluster.
    * **Implementation:** A status panel tracking the number of synchronized peers from `mlat-client`. If peers drop to 0, the system loses the ability to passively track non-ADS-B targets.
2.  **Local Weather Overlay (METAR):**
    * **Goal:** Aviation context.
    * **Implementation:** Fetching live METAR/TAF data for the nearest airport (e.g., EFHK/Vantaa) to correlate reduced radar range with heavy precipitation or fog conditions.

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

### 📉 Advanced Diagnostic Panels

#### **A. Systematic Drift Analysis (Vector Spoofing)**
Three synchronized graphs (Lat, Lon, Alt) plotting the delta between the *Local Sensor* and *OpenSky Network*.
* **Normal:** Lines hover near 0 meters with minor oscillation.
* **Attack Vector:** If lines diverge sharply in one direction (e.g., Latitude drifting North while Longitude stays stable), it indicates a "Smart Spoofing" attack moving the sensor virtually.

#### **B. Hardware Telemetry**
Monitors the physical health of the compute nodes (RPi4 Sensor & RPi5 Brain).
* **Thermal Throttling:** Alerts if CPU temperature exceeds 80°C.
* **Resource Exhaustion:** Monitors RAM usage and Disk I/O to prevent buffer overflows during high-traffic events.

---

## ⚙️ Backend Logic Engines

The visual layer is powered by a distributed microservices architecture running on **BalenaOS**.

### 1. `spoof-detector` (Container: `spoof-detector`)
**Source File:** `watchdog.py`
This is the analytical "Brain" of the operation. It performs real-time data validation by cross-referencing local sensors against global datasets.

* **Input:** Polls **InfluxDB** every 15 seconds to fetch:
    1.  **Truth Data:** `global_aircraft_state` (derived from OpenSky Network API).
    2.  **Local Data:** `aircraft` (derived from the local `readsb` receiver).
* **Algorithm:**
    * Matches aircraft by ICAO hex code.
    * Calculates the **Haversine Distance** (Great Circle) between the *Local Report* and the *Network Report*.
* **Trigger:** If the spatial delta exceeds **2.0 km**, it logs a critical alert ("GPS SPOOFING DETECTED") and publishes a JSON payload to the local **MQTT** broker (`aviation/alerts`).

### 2. `telegraf-agent` (Container: `telegraf-agent` on RPi4)
**Role:** The Hardware Messenger.
* **Function:** Connects directly to the U-Blox GPS via `gpsd` and the raw `readsb` socket on the Sensor Node.
* **Intelligence:** Configured to push metrics over the local network to the remote InfluxDB instance on the Central Brain (RPi5). It handles the parsing of NMEA streams into structured time-series data.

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

#### Sample Entry (EFHK):
```json
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [ 24.968208, 60.318716 ]
  },
  "properties": {
    "name": "Helsinki Vantaa",
    "gps_code": "EFHK",
    "iata_code": "HEL",
    "wikipedia": "[http://en.wikipedia.org/wiki/Helsinki-Vantaa_Airport](http://en.wikipedia.org/wiki/Helsinki-Vantaa_Airport)"
  }
}