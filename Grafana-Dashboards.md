# Command Center Dashboard

The **Central Brain Command Center** is designed for high-contrast, at-a-glance situational awareness. It separates "Quality Data" (tracked targets) from "Raw Volume" (signal rate) to provide a clear picture of the airspace and hardware health.

![Command Center Dashboard](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/command-center-dashboard-3.jpg)

## 1. Heads-Up Display (HUD)

The top row provides immediate system status metrics.

### ✈️ Aircraft Seen (Last 15m)
**What it shows:** The total number of *unique* aircraft detected within the reception range over the last 15 minutes.
* **Why 15m?** This provides a "Traffic Volume" metric rather than just a momentary snapshot, allowing you to gauge airspace density even if signals are intermittent.
* **Logic:** It counts unique `icao24` tags that have reported an Altitude. We use Altitude instead of Latitude because Mode-S frames often broadcast altitude before a GPS lock is established.

**InfluxQL Query:**
```sql
SELECT count("c") FROM (
  SELECT last("alt_baro_ft") as "c" 
  FROM "local_aircraft_state" 
  WHERE time > now() - 15m 
  GROUP BY "icao24"
)