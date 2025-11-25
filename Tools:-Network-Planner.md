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
* **Requirements:** `pip install folium`

---

---

## 🧮 3D Solver Engine

Want to verify the math? This interactive notebook runs the actual **Levenberg-Marquardt** physics engine used in the Central Brain. It simulates clock jitter (hardware noise) and proves the "Core 4" geometry can achieve a valid 3D lock.

<p align="left">
  <a href="https://colab.research.google.com/github/rwiren/central-brain/blob/main/tools/mlat_solver.ipynb" target="_blank">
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
📡 Core-4 Solver | Center: 60.2458, 24.8881

✈️  SIMULATION TARGET:  (60.3, 24.95, 9144.0)
⏱️  INPUTS (ns):        [107313  38318  72291  61197]
----------------------------------------
🎯 CALCULATED POS:     (60.3000, 24.9500, 9139.8m) ✅
📉 RESIDUAL COST:      0.00000
📏 ERROR:              Horiz: 2.8m | Vert: 4.2m

🟢 STATUS: 3D LOCK CONFIRMED (PHYSICS MATCH)
