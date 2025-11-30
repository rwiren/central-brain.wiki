# 🛠️ Tools: Red Team Suite

The **Red Team Suite** is a collection of Python utilities designed to validate the integrity of the **Central Brain**'s security pipelines (`spoof-detector` and `physics-guard`).

> **🎯 Philosophy:** In aviation security, we cannot wait for a hostile state actor to attack us to verify our defenses work. We must simulate the attack vectors ourselves to ensure the logic engines are awake and reacting correctly.

---

## 1. 🛰️ Spoof Simulator (GPS)
**Script:** `tools/spoof_simulator.py`

This tool performs a **Database Injection Attack** to simulate a GNSS spoofing event where the local receiver is "moved" to a false location while the global network reports the true location.

> **🛡️ Alert Validation:** The critical red spike visible in the [System Visualization & Logic Architecture](https://github.com/rwiren/central-brain/wiki/System-Visualization-&-Logic-Architecture) dashboard was generated using this tool.

### ⚙️ How it Works
1.  Connects to the Central Brain's InfluxDB (`readsb` database).
2.  Injects a **"Local"** report for aircraft `TEST99` at **Helsinki (EFHK)**.
3.  Injects a **"Truth"** report for the same aircraft at **Tallinn (EETN)** (~85km away).
4.  Forces the `spoof-detector` logic to calculate a massive drift delta (>2km), triggering the alarm.

### 🚀 Usage
```bash
# Run from your Client (Mac/PC)
python3 tools/spoof_simulator.py
````

### ✅ Verification
MQTT: aviation/alerts receives a GPS SPOOFING DETECTED payload.

Grafana: The "GPS Drift" graph spikes to ~100km and turns red.

Logs: The Security Alerts table populates with the specific drift distance.

## 2. 🚀 Physics Integrity Tester (Kinematics)
Script: tools/physics_test.py

This tool simulates a Kinematic Anomaly to verify that the physics-guard engine correctly identifies physically impossible aerial maneuvers (e.g., erroneous data or synthetic injection).

### ⚙️ How it Works
Injects a synthetic target with callsign DARKSTAR (FAST01).

Accelerates the target from 400 kts to 2150 kts (Mach 3.25) over a 20-second interval.

Simulates a stratospheric altitude of 60,000ft to ensure ground speed calculations are consistent.

### 🚀 Usage
```bash
# Run from your Client (Mac/PC)
python3 tools/physics_test.py
```

### ✅ Verification
Terminal Output:

```Plaintext
[4/5] Target DARKSTAR | Speed: 2100 kts (Mach 3.17)
      >>> THIS SHOULD TRIGGER A PHYSICS ALERT! <<<
MQTT: aviation/alerts receives a PHYSICS_VIOLATION_MACH payload.
```

Grafana: The "Physics Alerts" table logs the specific Mach number (e.g., 3.17) exceeding the 0.95 limit.