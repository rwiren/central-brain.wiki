# Command Center Dashboard

The **Central Brain Command Center** provides immediate situational awareness by distinguishing between valid tracked targets ("Quality Data") and raw signal noise ("Raw Volume"). It aggregates data from distributed sensor nodes (RPi 4) and the central processing unit (RPi 5) into a unified view.

## 1. Heads-Up Display (HUD)

The HUD row is the primary status monitor, segmented into **System Health** (hardware telemetry) and **Airspace Metrics** (ADS-B signal processing).

### 🛠 System Health Monitoring (Historical Charts)
This section visualizes the `system_stats` measurement pushed by the custom Python `system-observer` service running on each node. It allows for filtering health data by specific device (e.g., `host: Central-Brain` or `host: RPi4-Sensor`).

* **CPU Temp:** Tracks the thermal load of the device's processor to prevent throttling.
* **CPU Usage:** Monitors the aggregate processing load to detect potential resource saturation or hung processes.
* **RAM Usage:** Tracks memory utilization to identify potential memory leaks or OOM (Out of Memory) risks over time.
* **Disk Usage:** Monitors storage consumption on the root partition, critical for preventing log-fill crashes.
* **System | Uptime:** Displays the continuous runtime of the host operating system since the last reboot.

### ✈️ Airspace Metrics (Stat Panels)
This section aggregates real-time flight tracking data from the `readsb` decoder.

* **Aircraft Seen (Last 15m):** Displays the total number of *unique* verified aircraft detected within reception range.
    * **Logic:** To avoid counting thousands of raw position updates as separate "aircraft," this panel uses a nested InfluxQL query. It first selects the *last known altitude* for every `icao24` hex code, and then counts those distinct tags. This effectively filters out noise and ghost signals that lack valid altitude telemetry.
    ```sql
    SELECT count("c") FROM (
        SELECT last("alt_baro_ft") as "c"
        FROM "local_aircraft_state"
        WHERE time > now() - 15m
        GROUP BY "icao24"
    )
    ```

* **Message Rate:** The "heartbeat" of the SDR (Software Defined Radio). This tracks the raw volume of ADS-B Mode-S messages received per second (`msg/s`). A sudden drop to 0 indicates a hardware failure (USB/Antenna disconnect).

* **OpenSky Count:** Represents the volume of aircraft visible via the OpenSky Network API (Network Traffic) compared to local reception coverage.

* **Total Alert Count:** Linked to the `watchdog` container. This increments whenever the logic engine detects an anomaly, such as a spoofed GPS signal or an aircraft violating a geofenced zone.
