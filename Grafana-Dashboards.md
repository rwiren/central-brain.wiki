# 📊 Grafana Dashboards

## Visualization Strategy: The Two-Tier Architecture

To prevent information overload and separate *Operational Status* from *Engineering Telemetry*, the visualization layer is split into two distinct dashboards.

### 1. Central Command (C2)
**Purpose:** High-level situational awareness and security monitoring.
**Target Audience:** Operator / Security Analyst.

> "Is the airspace secure, and is the system running?"

**Key Modules:**
* **Live Air Traffic Map:** Real-time plotting of local ADS-B traffic.
* **GPS Integrity Status:** A "Go/No-Go" indicator for spoofing or jamming detection.
* **Capture Efficiency:** A calculated ratio comparing local reception against the OpenSky Network (detects blind spots).
* **Max Radar Range:** Live calculation of the furthest tracked target (e.g., >200km).
* **Signal Strength:** Monitoring of RF "Strong Signals" to detect nearby interference.

---

### 2. Infrastructure & Diagnostics
**Purpose:** Hardware health, signal physics, and debugging.
**Target Audience:** Engineer / Sysadmin.

> "Why is the system degraded?"

**Key Modules:**
* **Systematic Drift Analysis:** Graphs comparing Local GPS vs. OpenSky Network reported positions to calculate drift error in meters.
* **The Integrity Monitor:** Raw satellite telemetry (Satellite Count, HDOP/VDOP error estimates).
* **Hardware Telemetry:** RPi4/RPi5 CPU thermal throttling, RAM usage, and disk I/O.
* **Receiver Performance:** Detailed signal noise floor (dB) and message rate processing.

---

## 🛰 Feature Spotlight: GPS Integrity Monitoring

The system continuously monitors the GNSS receiver state to detect Jamming (Signal Loss) or Spoofing (Position Drift).

The dashboard below captures a real-world test event showing the transition between three critical hardware states:

![GPS Integrity State Transitions](https://github.com/rwiren/central-brain/blob/main/assets/gps_fix_status.jpg)

### State Definitions:

#### 🟩 3D Fix (Secure)
* **Condition:** Receiver is locked on >4 satellites with good geometry.
* **System Behavior:** Spoofing detection is **Active**. The system compares local coordinates against ADS-B data and calculates error margins in meters.
* **Data Source:** High-precision data from `gps_detailed` table.

#### 🟥 No Fix (Jammed/Disconnected)
* **Condition:** Complete loss of GNSS signal or hardware disconnect.
* **System Behavior:** Immediate **Critical Alert**. This indicates either a hardware failure or an active jamming attack on the L1 frequency.
* **Data Source:** `gps_tpv` status = 0.

#### 🟨 2D Fix (Degraded)
* **Condition:** System is tracking <4 satellites (e.g., window obstruction or weak signal).
* **System Behavior:** Integrity checks are paused (downgraded), but position data is still logged.
* **Technical Note:** In this state, the U-Blox chipset stops calculating precise error statistics (EPX/EPY) to save bandwidth. The dashboard automatically falls back to monitoring `uSat` (Satellite Count) and `gps_data` (Basic Error) to maintain a valid trend line without data gaps.