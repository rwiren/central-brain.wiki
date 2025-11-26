# Command Center Dashboard

The **Central Brain Command Center** is designed for high-contrast, at-a-glance situational awareness. It separates "Quality Data" (tracked targets) from "Raw Volume" (signal rate) to provide a clear picture of the airspace and hardware health.

![Command Center Dashboard](https://github.com/rwiren/central-brain/blob/main/assets/command-center-dashboard-3.jpg)

## 1. Heads-Up Display (HUD)

The HUD row is segmented into System Health monitoring (historical charts) and Airspace Metrics (real-time Stat panels).

### 🛠️ System Health Monitoring (Historical Charts)

This section tracks host stability and resource usage, using **Time series** visualization for historical trending:

* **CPU Temp:** Charts the RPi's thermal load (scaled 20°C to 80°C).
* **CPU Usage:** Tracks processing load (scaled 0% to 100%).
* **RAM Usage:** Tracks memory utilization (scaled 0% to 100%).
* **Disk Usage:** Tracks storage consumption (scaled 0% to 100%).
* **System | Uptime:** Displays host stability as a large **Stat** number (e.g., 3.45 days).

### ✈️ Airspace Metrics (Stat Panels)

* **Aircraft Seen (Last 15m)**
    **What it shows:** The total number of *unique* aircraft detected within the reception range over the last 15 minutes.
    * **Logic:** It counts unique `icao24` tags that have reported an Altitude.

**InfluxQL Query (Active Aircraft Count):**
```sql
SELECT count("c") FROM (
  SELECT last("alt_baro_ft") as "c" 
  FROM "local_aircraft_state" 
  WHERE time > now() - 15m 
  GROUP BY "icao24"
)