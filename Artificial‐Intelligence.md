# 🧠 Artificial Intelligence & Machine Learning

* **Project:** Secure Skies (ADS-B Anomaly Detection)
* **Status:** Model Training (Phase 3)
* **Hardware:** Training on Apple Silicon (M4 Max), Inference on Edge (RPi 5).

The Central Brain utilizes a **Dual-Model Architecture** to detect GPS spoofing attacks that are subtle enough to bypass standard kinematic filters (e.g., "smooth" spoofing).

---

## 1. Data Understanding & Profiling
Before training, we performed a deep audit of the dataset to validate its suitability for sequence modeling.

**Dataset Metadata:**
* **Source:** `readsb` (Local) + OpenSky Network (Global)
* **Window:** 7 Days (2025-11-25 to 2025-12-02)
* **Volume:** **562,884** validated flight vectors
* **Unique Aircraft:** 333 distinct airframes

### A. Spatial & Temporal Scope
We first verified that the sensor data covers the intended operational area and reflects realistic traffic patterns.

| **Spatial Coverage (Map)** | **Traffic Volume (Time)** |
| :--- | :--- |
| ![Spatial Map](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/analysis/01_spatial_coverage.png) | ![Traffic Volume](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/analysis/03_traffic_volume.png) |
| **Analysis:** The sensor provides high-density coverage of the Helsinki-Vantaa (EFHK) approach corridors and the HEL-ARN flight path. | **Analysis:** Distinct diurnal cycles are visible (peaks at 07:00 and 17:00), confirming the dataset captures a realistic operational rhythm. |

### B. Flight Physics Validation
We analyzed the kinematic properties of the targets to ensure they obey aerodynamic laws.

| **Flight Envelope (Alt vs Speed)** | **Correlation Matrix** |
| :--- | :--- |
| ![Flight Envelope](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/analysis/02_flight_envelope.png) | ![Correlation](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/analysis/05_correlation_matrix.png) |
| **Analysis:** The data shows a clear linear relationship between Altitude and Ground Speed, consistent with standard flight profiles. Ground traffic (0ft) is clustered at <40kts. | **Analysis:** Strong positive correlation (**0.53**) between Altitude and Speed. The model learns this relationship; a target at **200 ft** moving at **500 kts** will trigger an anomaly. |

### C. Sequence Continuity & Quality
For **LSTM (Long Short-Term Memory)** models to work, we need continuous, unbroken chains of data.

| **Single Trajectory (Sequence)** | **Missing Data (Heatmap)** |
| :--- | :--- |
| ![Trajectory](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/analysis/06_single_trajectory.png) | ![Missing Data](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/analysis/04_missing_data_heatmap.png) |
| **Analysis:** The blue (Alt) and red (Speed) lines show a smooth, continuous takeoff profile without signal gaps, validating the use of 10s sliding windows. | **Analysis:** Core physics columns (`lat`, `lon`, `alt`) show near-100% completeness (purple). Metadata fields show gaps (yellow), justifying the decision to focus AI purely on Physics. |

---

## 2. Model Architecture

We employ two distinct neural network architectures to cross-verify anomalies.

### Model A: Trajectory Predictor (LSTM)
* **Type:** Supervised Regression
* **Input:** Sequence of 10 previous state vectors $(t_{-9} ... t_0)$.
* **Output:** Predicted state at $t_{+1}$.
* **Logic:** "Where *should* the plane be in 1 second?"
* **Trigger:** If the actual position deviates from the predicted position by > **200m** (Mean Squared Error), it flags a **Kinematic Anomaly**.

### Model B: Autoencoder (Reconstruction)
* **Type:** Unsupervised Anomaly Detection
* **Function:** Compresses flight paths into a lower-dimensional latent space and attempts to reconstruct them.
* **Training:** Trained *only* on verified, normal commercial flights.
* **Logic:** The model learns the "shape" of normal flight. If it cannot reconstruct a new path (high reconstruction error), that path is likely **Spoofed** or **Manually Injected**.

---

## 3. Model Performance & Evaluation
After training (Run ID: `LEGACY`), we evaluated the models against a hold-out test set (last 20% of the timeline) to verify their "Physics Consistency."

### A. Predictive Accuracy vs. Anomaly Thresholds
We analyze the LSTM's ability to navigate (Lat/Lon) and the Autoencoder's ability to quantify "Normalcy."

| **Trajectory Prediction (LSTM)** | **Anomaly Threshold (Autoencoder)** |
| :--- | :--- |
| ![LSTM Trajectory](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/evaluations/lstm_trajectory_LEGACY.png) | ![AE Distribution](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/evaluations/autoencoder_distribution_LEGACY.png) |
| **Analysis:** The LSTM (Red) tracks the Actual flight path (Blue) with high precision. Deviations are negligible, confirming the model has learned the physics of turns and velocity. | **Analysis:** The reconstruction error histogram follows a standard distribution. The **95th Percentile (Red Line)** is established as the "Tripwire." Any flight scoring to the right of this line is flagged as **Spoofed**. |

### B. The "Model Battle" (Physics Consistency)
To maximize reliability, we compare the outputs of both models simultaneously against reality. The visual below proves that the Autoencoder (Green) understands the physics of the flight just as well as the Predictive LSTM (Red).

![Model Comparison](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/evaluations/comparison_models_LEGACY.png)


## 4. Model Selection: The "Architecture Battle"

To determine the optimal model for Edge Deployment (Raspberry Pi 5), we conducted a head-to-head battle between a standard **LSTM** (Long Short-Term Memory) and a **GRU** (Gated Recurrent Unit).

### A. The Hypothesis
While we train on a high-power Apple M4 Max, the inference happens on a Raspberry Pi that is already busy running several scripts and writing databases (`InfluxDB`). We tested whether the mathematically simpler GRU could match the accuracy of the heavier LSTM.

### B. The Results
The GRU outperformed the LSTM by an order of magnitude in accuracy, while being significantly lighter.

| Metric | LSTM (Standard) | GRU (RPi Optimized) | Result |
| :--- | :--- | :--- | :--- |
| **MSE (Error)** | `0.000031` | **`0.000002`** | **15x Improvement** |
| **MAE (Absolute)** | `0.002878` | **`0.000587`** | **Precise Tracking** |
| **Behavior** | Showed bias/offset during stable flight and panic during deceleration. | Tracked physics (inertia/momentum) near perfectly. | **Stable** |

### C. Visual Proof
In the chart below, notice how the **LSTM (Red)** hallucinates the altitude (offset by ~800ft) and spikes during speed changes. The **GRU (Blue)** tracks the Actual path (Black) almost pixel-perfectly.

![Architecture Battle](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/evaluations/battle_lstm_vs_gru_20251202-062217.png)

### D. Engineering Decision: Why GRU for RPi5?
Even though our training laptop (M4 Max) can handle the LSTM easily, we selected the **GRU** for the Raspberry Pi for three operational reasons:

1.  **Math Efficiency:** An LSTM has 4 "gates" (Input, Forget, Output, Cell) requiring 4 matrix multiplications per data point. The GRU has only 3 gates. This results in **~25% fewer calculations per second**, freeing up CPU cycles for the software defined radio.
2.  **Latency:** When tracking 200+ targets simultaneously in a busy airspace (e.g., HEL/EFHK), that 25% savings translates to lower latency, ensuring alerts are generated in real-time.
3.  **Thermal Management:** The RPi5 acts as a central node for various environments. A lighter model generates less heat, preventing CPU throttling during summer operations and more resources to perform other tasks as well.

---

## 📉 Phase 5: Deep Learning & Convergence Test
We performed an overnight "Deep Training" session (Run ID: `20251202-065402`) on the Apple M4 Max (2000 Epochs, 3:59:04 ~4 hours) to see if the LSTM simply needed more time to converge.

### Results
| Model | Short Training (30 Epochs) | Deep Training (2000 Epochs) | Insight |
| :--- | :--- | :--- | :--- |
| **GRU** | `0.000002` | `0.000003` | **Converged Immediately.** 4 hours of extra training yielded no benefit. High efficiency confirmed. |
| **LSTM** | `0.000031` | `0.000020` | **Improved, but flawed.** Error reduced by 35%, but the "Overshoot/Panic" behavior during maneuvers persisted. |
| **Autoencoder** | `0.000331` | `0.000264` | **Improved.** The definition of "Normalcy" tightened by ~20%. |

### Final Decision
The **GRU (Gated Recurrent Unit)** is confirmed as the production model for the Central Brain.
1.  It learns the physics of flight almost instantly (high efficiency).
2.  It remains stable during sudden maneuvers (unlike the LSTM).
3.  It is computationally cheaper for the Raspberry Pi 5.

![Deep Learning Battle](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/evaluations/battle_lstm_vs_gru_20251202-065402.png)

---

## 6. Operational Deployment
* **Training Pipeline:**
    * `fetch_training_data.py`: Harvests time-series from InfluxDB.
    * `train_models.py`: Trains models using TensorFlow/Metal on High-Performance Workstation.
* **Inference Engine (RPi 5):**
    * Loads `.h5` models.
    * Subscribes to the live `readsb` JSON stream.
    * Buffers data into 10s batches.
    * Publishes `AI_SPOOF_PROBABILITY` to MQTT.
