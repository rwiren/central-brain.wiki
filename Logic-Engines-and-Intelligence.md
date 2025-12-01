# 🧠 Logic Engine: Runway Tracker

**Service:** `runway-tracker`
**Version:** v3.0.0 (Part of Release v1.4.0)

The **Runway Tracker** is a Python-based microservice that acts as a virtual Air Traffic Controller. Instead of just plotting dots on a map, it analyzes the **physics** (Speed, Altitude, Vertical Rate) and **geometry** (Heading, Position) of every aircraft to determine its intent.

---

## 🧭 Vector Logic & Wind Alignment
The core intelligence of the tracker is its ability to assign a specific **Runway ID** to an aircraft based on its magnetic heading.

The system uses a **±30° Cone of Tolerance** to lock a plane to a runway vector.

[![Runway Alignment Logic (Click to enlarge)](https://github.com/rwiren/central-brain/blob/main/assets/runway_alignment.png)](https://github.com/rwiren/central-brain/blob/main/assets/runway_alignment.png?raw=true)

### 🔢 Runway Assignment Table

| Runway ID | Heading Range | Grafana Color | Usage |
| :--- | :--- | :--- | :--- |
| **15** | 120° - 180° | 🟣 Purple | Primary Arrivals (South Wind) |
| **22** | 190° - 250° | 🟠 Orange | Primary Departures (West Wind) |
| **04** | 010° - 070° | 🔵 Blue | Crosswind / Noise Abatement |
| **33** | 300° - 360° | 🔴 Red | North Departures (Rare) |
| **GND** | N/A | ⚪ Gray | Taxiing (Heading is irrelevant) |

---

## ⚡ Physics State Machine
The tracker decides **what** the plane is doing by analyzing its kinematic state against specific thresholds.

### 1. The "Ground Clamp" (Taxiing)
* **Purpose:** Prevents false "Landing" alerts when a plane is just rolling to the gate.
* **Logic:** `IF Altitude < 100ft AND Speed < 60kts`
* **Result:** Status forced to **TAXIING**.

### 2. Landing Detection
* **Logic:** `Vertical Speed < -400 fpm`
* **Context:** Must be within **15km** of the airport.
* **Feature:** Uses **Calculated VSI**. If the transponder reports `0` vertical speed but the altitude is dropping over time, the system calculates the rate manually to catch the landing.

### 3. Takeoff Detection
* **Logic:** `Vertical Speed > 500 fpm` AND `Speed > 100 kts`
* **Context:** High energy state indicating departure.

### 4. Aborted Takeoff (RTO)
* **Logic:**
    1.  System tracks a plane accelerating to **>80 kts** (High Energy Roll).
    2.  Plane suddenly slows to **<20 kts** while still on the ground (<500ft).
* **Result:** Triggers a **CRITICAL ALERT** (Red) on the dashboard.

---

## 🧬 Data Fusion (Self-Healing)
The system is designed to handle incomplete ADS-B data packets.

* **Missing Callsign?** The tracker checks the database history (last 15 minutes) to see if the callsign was heard previously. If not, it falls back to the **ICAO Hex** code so the plane is still visible.
* **Missing Squawk?** Similar to callsigns, the system hunts through local and global history layers to find the transponder code if it drops out of the live feed.