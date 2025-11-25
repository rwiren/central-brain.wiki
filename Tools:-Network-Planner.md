# Network Planning Tool

Planning a 3D MLAT network requires precise geometry. We have created a Python tool that allows you to input your receiver locations and visualize the "Service Volume" (Polygon) and "Truth Box" geometry.

## The Goal
To achieve a **3D Fix** (Lat, Lon, Alt), you need 4 receivers that surround the area of interest (e.g., the airport).

![Helsinki Core 4 Geometry](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/mlat_network_map.jpg)
*Fig 1: The "Truth Box" configuration around Helsinki-Vantaa.*

<p align="center">
  <a href="https://rwiren.github.io/central-brain/mlat_network_map.html" target="_blank">
    <b>🔍 Open Interactive Full-Screen Map</b>
  </a>
</p>

---

## 🛠️ Build Your Own Network
Do you want to test your own receiver locations? You can run our planning tool directly in your browser using Google Colab. No installation required.

### Instructions:
1. Click the **"Open in Colab"** button below.
2. In the code, look for the section marked `# CONFIGURATION`.
3. Change the `coords` to match your own receiver locations.
4. Press the **Play** button (▶️) to generate your map.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rwiren/central-brain/blob/main/tools/mlat_planner.ipynb)

---

### Source Code
If you prefer to run this locally on your own machine:

* **File:** [`tools/mlat_planner.py`](https://github.com/rwiren/central-brain/blob/main/tools/mlat_planner.py)
* **Requirements:** `pip install folium numpy scipy`

---

## 🧮 3D Solver Engine

Want to verify the math? This interactive notebook runs the actual **Levenberg-Marquardt** physics engine used in the Central Brain. It simulates clock jitter (hardware noise) and proves the "Core 4" geometry can achieve a valid 3D lock.

<p align="left">
  <a href="https://colab.research.google.com/github/rwiren/central-brain/blob/main/tools/mlat_physics_engine.ipynb" target="_blank">
    <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open Solver In Colab">
  </a>
</p>

### Source Code
* **File:** [`tools/mlat_solver.py`](https://github.com/rwiren/central-brain/blob/main/tools/mlat_solver.py)
* **Requirements:** `pip install numpy scipy`

### Sample Output
<details>
<summary><b>🔻 Click to view successful simulation log</b></summary>

```text
📡 Loading Core-4 Configuration: ['RX1', 'RX2', 'RX3', 'RX4']

✈️  SIMULATION TARGET:  (60.3172, 24.9633, 9144.0)
⏱️  Simulated TDoA Jitter: +/- 15ns

=== SOLVER DIAGNOSTICS ===
🎯 POSITION (LLA):     (60.3171, 24.9634, 9129.5m)
📉 RELIABILITY (Cost): 6.02e-37  <-- Close to zero means perfect intersection.
📏 HORIZ. ERROR:       15.5m    <-- Positional accuracy on the map.
📏 VERTICAL ERROR:     14.5m    <-- Altitude accuracy (Z-axis stability).

🟢 STATUS: 3D LOCK CONFIRMED (READY FOR LIVE DATA)
```

Note on Variability: The error values and calculated position will change slightly each time the notebook is executed. This is intentional. The solver adds a random $\pm 15\text{ns}$ timing jitter (noise) to the simulated signal, proving that the MLAT engine is robust and stable enough to overcome real-world hardware imperfections.
