# Logic Engines

This section details the deterministic algorithms and theoretical thresholds used by the `spoof-detector` and `physics-guard` services to validate the integrity of aircraft state vectors. The system employs a multi-tiered defense strategy, moving from fundamental physical plausibility to complex operational signature analysis.

## 1. Security Engine: Hybrid Verification (Spoofing Detection)

The primary Tier 1 security check mitigates the "Single Point of Failure" vulnerability inherent in standalone ADS-B receivers. [cite_start]It relies on the **Hybrid Surveillance Architecture**, comparing the high-frequency, low-latency local stream (RPi 4) against a validated, aggregated global baseline (OpenSky Network)[cite: 4, 6].

### Theoretical Basis: Geodesic Discrepancy
To detect GNSS spoofing (where an aircraft reports a false position) or "Ghost Target" injection, the system calculates the distance between the locally received coordinates ($Lat_{local}, Lon_{local}$) and the global truth source ($Lat_{truth}, Lon_{truth}$) for the identical ICAO 24-bit address.

Because the earth is an oblate spheroid, simple Euclidean distance is insufficient for high-fidelity checks. The engine employs the **Haversine Formula** to determine the Great-circle distance:

$$a = \sin^2\left(\frac{\Delta\phi}{2}\right) + \cos \phi_1 \cdot \cos \phi_2 \cdot \sin^2\left(\frac{\Delta\lambda}{2}\right)$$
$$c = 2 \cdot \text{atan2}(\sqrt{a}, \sqrt{1-a})$$
$$d = R \cdot c$$

Where $\phi$ is latitude, $\lambda$ is longitude, and $R$ is the Earth's radius ($6,371$ km).


### Operational Logic
* **Trigger:** A **SPOOF_ALERT** is generated if the calculated geodesic distance $d$ exceeds the discrepancy threshold.
* [cite_start]**Threshold:** $> 1.0 \text{ NM}$ (approx $1.85 \text{ km}$)[cite: 121].
* **Rationale:** This threshold accounts for minor variances in GPS sensor precision and network latency between the two data paths while flagging significant deviations indicative of a targeted attack.

---

## 2. Kinematic Engine: Physics Guard

This engine filters out data that violates the fundamental laws of physics or the performance envelopes of commercial airframes. It serves as a sanity check against "teleportation" attacks or corrupted data packets.

### Preprocessing: EWMA Filtering
Raw ADS-B rate-of-change metrics (Vertical Speed, Acceleration) suffer from quantization noise. [cite_start]Before logic checks are applied, the system stabilizes these values using an **Exponentially Weighted Moving Average (EWMA)** filter[cite: 33].

$$S_t = \alpha Y_t + (1 - \alpha) S_{t-1}$$

Where $\alpha$ determines the responsiveness to new data. [cite_start]This prevents momentary sensor spikes from triggering false operational alerts[cite: 30].

### A. Mach Number Breach
Commercial airliners in the approach phase cannot sustain supersonic flight.
* **Logic:** The reported Ground Speed ($GS$) is converted to Mach number ($M$) relative to the speed of sound ($c$) at the aircraft's current altitude.
* **Threshold:** $M > 0.95$.
* **Alert:** **MACH_VIOLATION**.

### B. Vertical Phase Plausibility
* **Logic:** Checks for rates of climb/descent that exceed structural or powerplant capabilities.
* [cite_start]**Threshold:** Vertical Speed ($VS$) $> 15,000 \text{ ft/min}$[cite: 117].
* **Alert:** **KINETIC_VIOLATION**. This specifically filters out "teleportation" spoofing where an attacker instantaneously shifts an aircraft's altitude.

---

## 3. Operational Engine: Phase Analysis

This engine analyzes the *intent* of the aircraft by monitoring specific kinematic signatures associated with critical flight phases near EFHK.

### A. Go-Around (Missed Approach) Detection
[cite_start]A Go-Around (GA) is defined by a rapid reversal of the vertical flight phase during the final approach[cite: 44].


**Detection Logic (Tripartite Check):**
1.  [cite_start]**Monitoring Envelope:** The aircraft must be within the critical landing corridor[cite: 54, 57].
    * Altitude $< 5000 \text{ ft}$ MSL.
    * Lateral Distance $< 4 \text{ NM}$ from runway threshold.
2.  **Phase Reversal:** The EWMA-filtered Vertical Speed must transition from negative (descent) to positive (climb).
    * [cite_start]Threshold: $VS > +500 \text{ ft/min}$[cite: 63].
3.  [cite_start]**Sustained Criteria:** To filter out turbulence, the climb must be sustained for $>50\%$ of data points over a 15-second window[cite: 65].

### B. Rejected Takeoff (RTO) Detection
An RTO is a high-energy abort on the runway. [cite_start]Detection distinguishes genuine emergency braking from routine taxi stops using a "Severe Deceleration" signature[cite: 79].

**Detection Logic:**
1.  [cite_start]**Ground Confirmation:** The `Air/Ground` status bit must be `Surface` ($GBS=1$) continuously[cite: 84].
2.  [cite_start]**Energy State:** Ground Speed must exceed takeoff roll initiation speed ($GS > 60 \text{ kts}$)[cite: 87].
3.  **Deceleration Signature:** A braking force exceeding standard operational limits.
    * [cite_start]Threshold: Horizontal Acceleration $a_h \le -3.2 \text{ ft/s}^2$ (approx $-0.1g$)[cite: 91].

---

## 4. Geospatial Engine: Runway Geofencing

This module defines safety perimeters around critical infrastructure to detect unauthorized low-altitude flights or spoofed approaches that do not align with published ILS/GLS corridors.


### EFHK Polygon Definitions
[cite_start]The system uses the **Ray Casting Algorithm** (Point-in-Polygon) to determine if a coordinate pair falls within the exclusion zones of Helsinki-Vantaa's three runways[cite: 17]:

* **Runway 04L/22R (3,500m):** Primary landing runway.
* **Runway 04R/22L (3,060m):** Parallel operations.
* **Runway 15/33 (2,901m):** Crosswind/noise abatement.

### Logic
* **Input:** Aircraft Latitude/Longitude + Barometric Altitude.
* **Check:** If `Altitude < 500 ft AGL` AND `Position != Inside_Runway_Polygon` AND `Velocity > 50 kts`.
* **Alert:** **TERRAIN_PROXIMITY**. This warns of aircraft attempting to land on taxiways, off-field landings, or spoofed positions projecting an aircraft underground or into terminal buildings.