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

### A. Flight Physics Validation (Correlation)
We analyzed the correlation between key kinematic features to ensure the data reflects real-world physics.

![Feature Correlation Matrix](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/analysis/05_correlation_matrix.png)

* **Finding:** Strong positive correlation (**0.53**) between `alt_baro_ft` (Altitude) and `gs_knots` (Ground Speed). This aligns with aerodynamic principles: aircraft fly faster at higher altitudes due to lower air density.
* **AI Implication:** An anomaly detection model can learn this relationship. A target flying at **200 ft** but moving at **500 kts** will immediately stand out as a statistical outlier.

### B. Sequence Continuity (Trajectory)
For **LSTM (Long Short-Term Memory)** models to work, we need continuous, unbroken chains of data.

![Single Flight Trajectory](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/analysis/06_single_trajectory.png)

* **Blue Line:** Altitude | **Red Line:** Speed
* **Analysis:** The plot shows a smooth, continuous takeoff profile without signal gaps.
* **Verdict:** The sensor tracks targets consistently enough to build valid 10-second sliding windows for sequence training.

### C. Data Completeness (Heatmap)
We mapped missing data across the entire dataset to identify sensor blind spots.

![Missing Data Heatmap](https://raw.githubusercontent.com/rwiren/central-brain/main/ai-research/analysis/04_missing_data_heatmap.png)

* **Purple:** Valid Data | **Yellow:** Missing
* **Finding:** Core physics columns (`lat`, `lon`, `alt`, `speed`) show near-100% completeness. Metadata fields (`icao`, `squawk`) show intermittent gaps, justifying our decision to focus the AI purely on **Physics** rather than Metadata.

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

## 3. Operational Deployment
* **Training Pipeline:**
    * `fetch_training_data.py`: Harvests time-series from InfluxDB.
    * `train_models.py`: Trains models using TensorFlow/Metal on High-Performance Workstation.
* **Inference Engine (RPi 5):**
    * Loads `.h5` models.
    * Subscribes to the live `readsb` JSON stream.
    * Buffers data into 10s batches.
    * Publishes `AI_SPOOF_PROBABILITY` to MQTT.