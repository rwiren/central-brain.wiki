# 🛡️ Tools: Spoof Simulator (Red Team)

The **Spoof Simulator** (`tools/spoof_simulator.py`) is a "Red Team" utility designed to validate the integrity of the **Central Brain**'s security pipeline.

> **🛡️ Simulation Note:** The critical alert state (red spike) visible in the [System Visualization & Logic Architecture](https://github.com/rwiren/central-brain/wiki/System-Visualization-&-Logic-Architecture) dashboard was generated using this tool. It injects synthetic, conflicting telemetry into the datastore to validate the watchdog's detection thresholds and end-to-end alert pipeline.

## 🎯 Purpose
In a real-world scenario, GPS spoofing is rare and difficult to reproduce on demand. To ensure the `spoof-detector` service is actually watching and reacting correctly, we cannot wait for a hostile state actor to jam us. We must simulate the attack.

This tool performs a **Database Injection Attack**:
1.  It connects to the central InfluxDB instance.
2.  It writes a **"Local"** position report for a fake aircraft (`TEST99`) at **Helsinki (EFHK)**.
3.  It simultaneously writes a **"Truth"** (OpenSky/FR24) report for the *same* aircraft at **Tallinn (EETN)** (~85km away).
4.  This forces the `spoof-detector` logic to calculate a massive drift delta, triggering the alarm system.

## ⚙️ Configuration

The script is designed to run from your **Workstation/Laptop** (Client), injecting data into the **Raspberry Pi** (Server) over the LAN.

1.  Open `tools/spoof_simulator.py`.
2.  Update the target IP address to match your Central Brain:

```python
# ==========================================
# CONFIGURATION
# ==========================================
# REPLACE THIS WITH YOUR "CENTRAL RASPBERRY PI'S" IP ADDRESS
pi_ip = "192.168.x.xxx"  <-- Update this

INFLUX_PORT = 8086
DB_NAME = 'readsb'