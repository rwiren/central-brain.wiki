This section details the analytical methods used by the spoof-detector and physics-guard services to validate the integrity and credibility of aircraft state vectors.

🔬 Spoofing Detection: Geodesic Distance Check
The primary method for identifying false position reports is comparing the locally received position against a trusted global source (OpenSky Network).

Goal: Determine if the aircraft seen by the local receiver is in the same location as the globally confirmed aircraft.

Method: The operational system uses the Geodesic (Haversine) Formula to calculate the true shortest distance between two Lat/Lon points on the Earth's surface. * Alert Trigger: An alert is generated if the Geodesic distance between the local position and the truth position exceeds a configurable threshold (DIST_THRESHOLD_KM, typically 2.0 km).

⏱️ Data Integrity: TDoA Context
Purpose: Ensuring data is valid for advanced correlation and future TDoA (Time Difference of Arrival) security checks.

Method: The Sensor Node (RPi 4) is configured with the ZED-F9P module to provide a high-precision PPS (Pulse Per Second) timing signal. This allows the system to timestamp data packets with nanosecond accuracy, which is the foundational requirement for robust TDoA-based position verification.

Physics Guard & Anomaly Checks
These checks verify the credibility of the reported kinematics (speed, altitude, vertical rate) to detect impossible or malicious data streams.

✈️ Physics Guard: Mach Number and Vertical Rate Limits
This logic identifies aircraft reports that violate the basic laws of physics or standard aviation operating limits.

Mach Number Limit: Commercial aircraft cannot sustain supersonic speeds in normal flight.

Check: The reported Ground Speed (gs_knots) is converted to Mach number based on altitude. If the calculated Mach number exceeds the safe operational threshold (e.g., Mach 0.9), a MACH_BREACH alert is triggered.

Vertical Rate Limit: Commercial aircraft cannot ascend or descend too quickly without breaking up.

Check: The reported Vertical Rate (v_rate_fpm) is checked against hard limits (e.g., 5,000 feet per minute).

📐 Runway Geofencing
This module defines safe and restricted polygonal zones around critical infrastructure to detect unauthorized low-altitude flights or spoofed approaches.

Goal: Define safety perimeters around critical infrastructure (Helsinki-Vantaa EFHK runways).

Detection: An alert is triggered if an aircraft violates a pre-defined safety polygon or heading/altitude rule for the runway.