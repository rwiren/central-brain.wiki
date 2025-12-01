# 🧠 Logic Engines & Intelligence

The **Central Brain** is not just a passive database; it runs three concurrent Python microservices that analyze the ADS-B stream in real-time to extract intelligence and detect threats.

---

## 1. Runway Tracker (The "ATC" Logic)
**Service:** `runway-tracker` | **Version:** v2.7.2
**Role:** Determines aircraft intent (Landing, Takeoff, Taxiing) relative to the airport.

### 📐 Vector Logic (Runway Assignment)
Unlike simple distance checks, the tracker uses the aircraft's **Magnetic Heading** to assign a specific Runway ID.

| Heading Range | Assigned Runway | Logic |
| :--- | :--- | :--- |
| **120° - 180°** | **15** | Approaches from North-West, landing South-East. |
| **190° - 250°** | **22** | Approaches from North-East, landing South-West. |
| **300° - 360°** | **33** | Departures heading North. |
| **010° - 070°** | **04** | Arrivals/Departures to North-East. |
| *Other* | **?? / GND** | Crosswind leg or Taxiing. |

### 🛡️ The "Ground Clamp"
To prevent false "Landing" alerts while a plane is simply rolling to the gate, the system applies a physics filter:
> **IF** Altitude < 100ft **AND** Speed < 60kts:
> **THEN** Force state to **TAXIING** (Ignore Vertical Speed fluctuations).

### 🌐 Global Data Fusion (Self-Healing)
If the local ADS-B signal is incomplete (missing Squawk code or Callsign), the tracker performs a **"Deep Search"**:
1.  Checks local cache memory.
2.  Queries the `global_aircraft_state` table (populated by OpenSky/FR24) to find historical metadata for that specific aircraft frame (ICAO hex).

---

## 2. Physics Guard (Kinematic Integrity)
**Service:** `physics-guard` | **Version:** v0.9
**Role:** Validates that target movement obeys the laws of physics.

### Thresholds
Any target violating these rules triggers a `PHYSICS_VIOLATION` alert to MQTT.

* **Speed Limit:** **Mach 0.95** (approx 600-660 kts depending on altitude).
    * *Purpose:* Detects synthetic targets injected with unrealistic speeds.
* **Vertical Rate:** **±6000 fpm**.
    * *Purpose:* Detects erroneous altitude decoding or aggressive military-style maneuvers not typical for civil traffic.

---

## 3. Spoof Detector (GPS Integrity)
**Service:** `spoof-detector` | **Version:** v2.1
**Role:** Compares Local Sensor data against Global "Truth" networks.

### The Drift Algorithm
Every 15 seconds, the system compares the position of aircraft seen by **both** the local RTL-SDR and the OpenSky Network.

$$\Delta d = \text{GeodesicDistance}(P_{local}, P_{global})$$

* **Green State:** $\Delta d < 200m$ (Normal GPS error margin).
* **Red State (Alert):** $\Delta d > 2.0km$ (Hard Alert).
    * *Meaning:* The local receiver is seeing a plane in a significantly different location than the rest of the world, indicating a potential local GPS spoofing attack or severe timing desynchronization.