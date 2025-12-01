# 📘 Data Schema Reference (InfluxDB)

The **Central Brain** stores all telemetry in the `readsb` database. The schema is optimized for time-series analysis, with distinct measurements for aircraft tracking, system health, and security events.

---

## 1. Aircraft Telemetry

### `local_aircraft_state`
**Source:** RTL-SDR (Local Feeder)
**Frequency:** ~2 Hz (Real-time)
This is the primary "Live" table used for the map and runway logic.

| Field Key | Type | Description |
| :--- | :--- | :--- |
| `lat` | Float | Latitude (Decimal Degrees) |
| `lon` | Float | Longitude (Decimal Degrees) |
| `alt_baro_ft` | Integer | Barometric Altitude (Feet) |
| `gs_knots` | Float | Ground Speed (Knots) |
| `track` | Float | Magnetic Heading (0-360°) |
| `v_rate_fpm` | Integer | Vertical Speed (Feet/Min) |
| `squawk` | String | Transponder Code (e.g., "4621") |

**Tags (Indexed):** `callsign`, `icao24`

---

### `global_aircraft_state`
**Source:** OpenSky Network (API Poller)
**Frequency:** ~30s (Truth Data)
Used by the **Spoof Detector** to validate local positions.

| Field Key | Type | Description |
| :--- | :--- | :--- |
| `lat` | Float | Global Network Latitude |
| `lon` | Float | Global Network Longitude |
| `baro_alt_m` | Float | Altitude (Meters) |
| `gs_mps` | Float | Ground Speed (Meters/Sec) |
| `squawk` | String | Transponder Code |

**Tags (Indexed):** `callsign`, `icao`

---

## 2. Intelligence & Events

### `runway_events`
**Source:** Runway Tracker Logic
**Frequency:** Event-based (On State Change)
Populates the FIDS (Flight Information Display) panel.

| Field Key | Type | Description |
| :--- | :--- | :--- |
| `event` | Tag | `landing`, `takeoff`, `taxiing`, `aborted_takeoff` |
| `runway` | Tag | Active Runway ID (`15`, `22`, `04`, `GND`) |
| `callsign` | String | Flight Number (e.g., "FIN79K") |
| `squawk` | String | Squawk Code (e.g., "4621") |
| `altitude` | Float | Altitude at event trigger time |
| `speed` | Float | Speed at event trigger time |

### `security_alerts`
**Source:** Spoof Detector / Physics Guard
**Frequency:** Event-based (On Violation)

| Field Key | Type | Description |
| :--- | :--- | :--- |
| `message` | String | Human-readable alert text |
| `diff_km` | Float | Calculated distance between Local vs. Global position |
| `type` | Tag | `GPS_SPOOFING`, `PHYSICS_VIOLATION` |
| `icao` | Tag | Target Identifier |

---

## 3. System Health

### `system_stats`
**Source:** System Observer
**Frequency:** 5s

| Field Key | Type | Description |
| :--- | :--- | :--- |
| `cpu_usage` | Float | CPU Load (%) |
| `cpu_temp` | Float | Core Temperature (°C) |
| `ram_usage` | Float | Memory Usage (%) |
| `uptime` | Integer | System Uptime (Seconds) |

**Tags (Indexed):** `host` (`Central-Brain` vs `RPi4-Sensor`)

### `weather_local`
**Source:** System Observer (NOAA API)
**Frequency:** 5-15 min

| Field Key | Type | Description |
| :--- | :--- | :--- |
| `wind_speed_kt` | Float | Wind Speed (Knots) |
| `wind_dir_deg` | Float | Wind Direction (Degrees) |
| `visibility_miles`| Float | Visibility (Miles) |
| `temperature_c` | Float | Ambient Temp (°C) |