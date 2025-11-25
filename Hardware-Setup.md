# Hardware Setup Guide

This page details the specific components and best practices for building and maintaining the host hardware for the Central Brain project.

## 1. Host Hardware Specifications (Bill of Materials)

The Central Brain is designed to run on a modern Raspberry Pi for performance and efficiency.

* **Primary Host:** Raspberry Pi 4 or 5 (4GB RAM minimum recommended).
* **Storage:** High-speed NVMe SSD (via M.2 adapter/HAT) for running containers and handling high-volume InfluxDB writes.
* **Cooling:** Active cooling (fan/heatsink) is required for sustained performance, especially when logging to an NVMe drive and running the SDR receiver simultaneously.

## 2. ADS-B Reception (SDR) Components

| Component | Model/Spec | Purpose |
| :--- | :--- | :--- |
| SDR Dongle | RTL-SDR (1090MHz optimized) | Receives raw 1090MHz ADS-B radio signals. |
| ADS-B Filter | 1090MHz Bandpass Filter | Reduces out-of-band noise (4G/5G/Wi-Fi) common in urban environments. |
| Antenna | 1090MHz Vertical Antenna | Standard antenna for omnidirectional reception. |

## 3. Precision Timing Module (The "Heartbeat")

To enable high-accuracy TDoA (Time Difference of Arrival) calculations for spoofing detection, nanosecond-level clock synchronization is required. This module provides the necessary atomic clock precision.

| Component | Model | Purpose |
| :--- | :--- | :--- |
| **GNSS Receiver** | simpleRTK2B (u-blox ZED-F9P) | Provides L1/L2 Multi-band GPS reception and nanosecond-perfect **PPS (Pulse Per Second)** signal to the Raspberry Pi. |
| **Interface** | ArduSimple RPi Adapter | Connects the F9P directly to the Pi's GPIO UART/PPS pins, avoiding USB jitter. |
| **Antenna** | Helical Multiband (IP67) | High-gain active antenna for reliable satellite lock even in urban canyons. |

**Why this matters:** For Time Difference of Arrival (TDoA) calculations, all sensors must have synchronized clocks. The ZED-F9P allows us to timestamp every ADS-B packet with atomic clock precision.

## 4. Environmental Notes

### Antenna Placement
The 1090MHz signal is line-of-sight. For optimal reception, the antenna must be placed as high as possible with an unobstructed view of the horizon.

### Thermal Management
Active cooling is critical. The SDR dongle, the Raspberry Pi CPU, and the NVMe controller generate significant heat. Monitoring the CPU temperature via the `system-observer` container is mandatory.