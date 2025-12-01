# 📟 General Aviation Reference: Squawk Codes

**Squawk codes** (Transponder Codes) are 4-digit octal identifiers assigned by Air Traffic Control (ATC). They allow radar systems and ADS-B receivers (like the Central Brain) to identify aircraft status and intent.

---

## 🚨 The "Big Three" (Emergency Codes)
If the **Runway Tracker** detects these, the aircraft is highlighted as a critical event.

| Code | Meaning | PPL Mnemonic | Dashboard Impact |
| :--- | :--- | :--- | :--- |
| **7500** | **Hijacking** | *"Seven Five - Taken Alive"*<br>*(or "Man with a Knife")* | ⚫ **SEVERE.** Unlawful interference on board. |
| **7600** | **Radio Failure** | *"Seven Six - Radio Nix"* | 🟠 **WARNING.** Aircraft has lost voice comms. Expect them to follow standard lost comms procedures (light gun signals at tower). |
| **7700** | **General Emergency** | *"Seven Seven - Going to Heaven"* | 🔴 **CRITICAL.** Distress (Engine failure, medical issue, fire). Likely diverting to nearest suitable runway immediately. |

---

## 🇪🇺 Standard Codes (Europe / Finland)
Unless assigned a specific "Discrete" code by ATC for flight following, aircraft use these standard generic codes.

| Code | Usage | Context |
| :--- | :--- | :--- |
| **7000** | **VFR Standard** | General Aviation (Cessnas, Pipers) flying visually in uncontrolled airspace. Very common on weekends around Malmi/Nummela. |
| **2000** | **IFR Standard** | Commercial jets entering an area without a specific code assignment (often seen entering from oceanic/Russian airspace). |
| **1000** | **Mode S / ADS-B** | Used when the aircraft identification is handled purely by the Mode-S hex code (modern standard). |

---

## 🧠 System Behavior: Missing Codes

### Why do I see `0000` or `----`?
ADS-B data (1090 MHz) is transmitted in split packets to save bandwidth.
1.  **Position Packet:** "I am here (Lat/Lon)." (Sent frequently).
2.  **Status Packet:** "My Squawk is 4621." (Sent less frequently).

A receiver often hears *where* the plane is before it hears *who* the plane is.

### The "Memory" Logic (v2.3+)
To prevent the dashboard from flickering `----`, the **Runway Tracker** implements a persistence layer:
* If a plane broadcasts a code (e.g., `4621`) **once**, the system remembers it.
* Even if subsequent position packets lack the code, the system fills it in from memory.
* **Note:** `0000` is sometimes used as a placeholder in the database if the aircraft *never* broadcast a code during the tracking window.

### Technical Note: Octal System
Squawk codes are **Base-8 (Octal)**. The digits can only range from **0 to 7**.
* ✅ Valid: `1234`, `7700`, `0521`
* ❌ Impossible: `8900`, `1294` (There are no "8" or "9" buttons in a cockpit transponder).