# ⚙️ Hardware Setup Guide: Two-Node Architecture

This project uses a distributed **"Sensor & Brain"** topology to isolate sensitive RF reception and timing from heavy processing loads (InfluxDB, Grafana, Spoof Detection).

## 🔭 Node 1: The Sensor (Raspberry Pi 4)

This node is dedicated to radio signal acquisition and precision timing. It acts as the primary data source for the Central Brain.

| Component | Model/Spec | Role/Function |
| :--- | :--- | :--- |
| **Primary Host** | **Raspberry Pi 4** | Dedicated RF Signal Capture and serving local data via HTTP. |
| **RF Decoder** | RTL-SDR V3 Dongle | Receives and decodes raw 1090MHz ADS-B signals. |
| **Antenna** | 1090MHz Antenna + Filter | Captures and cleans the radio signal before decoding. |
| **Timing Module** | u-blox ZED-F9P (RTK) | Provides the **PPS (Pulse Per Second)** signal for high-precision timing required for MLAT/TDoA synchronization. |

**Function:** Decodes 1090MHz RF signals into the Beast binary format and serves the processed data stream to Node 2.

***

## 🧠 Node 2: The Central Brain (Raspberry Pi 5)

This node handles data aggregation, heavy analytics, and the user interface.

| Component | Model/Spec | Role/Function |
| :--- | :--- | :--- |
| **Primary Host** | **Raspberry Pi 5 (16GB RAM)** | Main engine for containers, large-scale processing, and visualization. |
| **Storage** | 1TB NVMe SSD | High-speed, persistent storage for **InfluxDB** (time-series database) and container runtime. |
| **Function** | **Data Ingestion:** Ingests the raw stream from Node 1. |
| **Function** | **Logic Layer:** Runs the **Spoof Detector**, **System Observer**, and core analytics containers. |
| **Function** | **Visualization:** Hosts **InfluxDB**, **Grafana**, and the **OAuth2 Handler** for OpenSky API access. |

***

## 3. Precision Timing Module Details

This module is mounted on the RPi 4 (Sensor Node) and is vital for potential MLAT calculations and accurate timestamping.

| Component | Model | Purpose |
| :--- | :--- | :--- |
| **GNSS Receiver** | simpleRTK2B (u-blox ZED-F9P) | Provides L1/L2 Multi-band GPS reception and nanosecond-perfect **PPS** signal. |
| **Interface** | ArduSimple RPi Adapter | Connects the F9P directly to the RPi's GPIO **avoiding USB jitter**. |
| **Antenna** | Helical Multiband (IP67) | High-gain active antenna for reliable satellite lock. |

**TDoA Importance:** For Time Difference of Arrival (TDoA) calculations, all sensors must have synchronized clocks. The ZED-F9P provides the atomic clock reference.