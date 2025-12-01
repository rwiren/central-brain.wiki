# 📘 Data Schema Reference (InfluxDB)

The **Central Brain** stores all telemetry in the `readsb` database. The schema is divided into four logical domains:

1.  **Flight Tracking:** Live positions (Local) vs. Truth (Global).
2.  **Intelligence & Logic:** Alerts, Runway events, and Physics scores.
3.  **Sensor Performance:** RF signal quality and GPS precision.
4.  **Infrastructure:** Hardware health (CPU, Disk, RAM) from Telegraf.

---

## 1. Flight Tracking Layers

### `local_aircraft_state`
**Source:** RTL-SDR (Local Feeder)
**Frequency:** Real-time (~2 Hz)
The primary feed used for the Live Map and Runway Tracker.
* **Fields:** `lat`, `lon`, `alt_baro_ft`, `gs_knots`, `track`, `vert_rate`, `squawk`, `callsign`
* **Tags:** `icao24`

### `global_aircraft_state`
**Source:** OpenSky Network (API Poller)
**Frequency:** ~30s
The "Truth" layer used for cross-referencing and spoof detection.
* **Fields:** `lat`, `lon`, `baro_alt_m`, `gs_mps`, `squawk`, `callsign`
* **Tags:** `icao`

---

## 2. Intelligence & Logic Engines

### `runway_events`
**Source:** Runway Tracker
**Populates:** FIDS Panel (Live Runway)
* **Fields:** `altitude`, `speed`, `squawk`, `callsign`, `value` (1.0)
* **Tags:** `event` (landing/takeoff), `runway` (15/22/04)

### `security_alerts`
**Source:** Spoof Detector / Physics Guard
**Populates:** Alert Logs
* **Fields:** `message` (Text), `diff_km` (Drift distance)
* **Tags:** `type` (GPS_SPOOFING, PHYSICS_VIOLATION), `icao`

### `gps_drift`
**Source:** Spoof Detector
**Populates:** Drift Graph
* **Fields:** `drift_km` (Distance between Local and Global report)
* **Tags:** `icao`

### `physics_alerts`
**Source:** Physics Guard
* **Fields:** `value` (e.g., Mach number), `message`
* **Tags:** `type` (MACH_BREACH, VSI_EXCEEDED)

---

## 3. Sensor & Signal Performance

### `local_performance`
**Source:** Readsb Stats
**Populates:** "Signal Noise Floor" & "Message Rate" panels.
* **Fields:**
    * `messages`: Total message count per period.
    * `signal_db`: RSSI (Signal Strength).
    * `strong_signals`: Count of signals > -3dBFS (Receiver saturation).
    * `remote_modes`: Count of Mode-S messages.

### `gps_detailed` / `gps_tpv`
**Source:** GPSD (via Telegraf)
**Populates:** "GPS Accuracy" panels.
* **Fields:** `lat`, `lon`, `alt`, `epx` (Lat Error), `epy` (Lon Error), `satellites_used`.

---

## 4. Infrastructure (Telegraf & System Observer)

### `disk`
**Source:** Telegraf
**Populates:** Storage Monitoring
* **Fields:** `used_percent`, `free`, `total`
* **Tags:** `path` (e.g., `/`, `/var/lib/influxdb`)

### `cpu`
**Source:** Telegraf
* **Fields:** `usage_idle`, `usage_user`, `usage_system`

### `mem`
**Source:** Telegraf
* **Fields:** `used_percent`, `available`, `cached`

### `system_stats`
**Source:** Python System Observer
* **Fields:** `cpu_temp` (RPi Core Temp), `uptime` (Seconds)

### `weather_local`
**Source:** System Observer (NOAA API)
* **Fields:** `wind_speed_kt`, `wind_dir_deg`, `visibility_miles`, `temperature_c`