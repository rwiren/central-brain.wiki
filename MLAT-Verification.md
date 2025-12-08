# MLAT Verification & TDoA Physics

In the **Central Brain** project, one of our primary security goals is to detect spoofing. To do this, we cannot simply trust the GPS coordinates broadcast by an aircraft. Instead, we use **physics** to verify them. This process is called Multilateration (MLAT).

## 1. The Core Concept: TDoA (Time Difference of Arrival)
Normally, ADS-B relies on the aircraft telling us its location ("I am at GPS coords X, Y"). MLAT ignores this claim and calculates where the aircraft *must be* based on the constant speed of light.

When an aircraft transmits a signal, it travels at $c \approx 300,000$ km/s. If we have two receivers (Station A and Station B) at different locations, the signal will arrive at slightly different times.

* **TDoA:** The difference in arrival time ($t_2 - t_1$).
* **The Hyperbola:** A specific time difference corresponds to a curve of possible locations. With only two stations, we know the aircraft is somewhere on this curve, but we don't know where.

![Fig 1: The Hyperbola](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/mlat_concept_01_hyperbola.png)
*Fig 1: Two stations create a single curve of possibility (Hyperbola).*

---

## 2. The 2D Fix: Why We Need 3 Stations
To determine the Latitude and Longitude (2D position), we need to narrow down the possibilities from an entire line to a single point.

* Adding a **3rd Station** creates a new pair (Station B <-> Station C).
* This generates a second hyperbola.
* The point where the two hyperbolas intersect is the mathematical location of the aircraft.

**Limitation:** This provides a 2D fix (Lat/Lon) but relies on the aircraft reporting its own altitude to solve the geometry. **This is vulnerable to spoofing.**

![Fig 2: The 2D Fix](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/mlat_concept_02_2d_fix.png)
*Fig 2: Three stations create intersecting curves, pinpointing the Latitude and Longitude.*

---

## 3. The 3D Fix: The "Lie Detector" (4 Stations)
In the real world, aircraft fly in 3D space. The TDoA curves are actually 3D surfaces called **hyperboloids**.

To solve for **Latitude**, **Longitude**, AND **Altitude** purely via physics, we need **4 Stations** (e.g., Jorvas, Keimola, Sipoo, +1 South Node).
1.  **Station A-B:** Surface 1
2.  **Station B-C:** Surface 2
3.  **Station C-D:** Surface 3

The intersection of these three surfaces gives us a locked 3D point.

### Security Value: Spoofing Detection
With 4 stations, we calculate the geometric altitude independently.
* **Scenario:** An attacker broadcasts "I am at 30,000ft" (a typical airliner altitude).
* **Physics:** Our MLAT calculation places the signal origin at 50ft (Ground Level).
* **Result:** `Reported_Alt != Calculated_Alt` → **SPOOFING ALERT**.

![Fig 3: The 3D Fix](https://raw.githubusercontent.com/rwiren/central-brain/main/assets/mlat_concept_03_3d_fix.png)
*Fig 3: Four stations create intersecting 3D cones, locking the position in 3D space without trusting the aircraft's data.*


## 🚀 Try It Yourself
Want to visualize this geometry? I´ve built an interactive tool that lets you test your own receiver locations and see the "Truth Box" they create.

👉 **[Launch the Network Planner Tool](https://github.com/rwiren/central-brain/wiki/Tools:-Network-Planner)**

**[How Flightradar24 uses MLAT to counter GPS jamming](https://www.flightradar24.com/blog/aviation-explainer-series/how-flightradar24-uses-mlat-to-counter-gps-jamming/)**