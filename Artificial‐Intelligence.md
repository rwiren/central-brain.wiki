# 🧠 Artificial Intelligence

The **Central Brain** integrates advanced Machine Learning models to detect anomalies that standard physics checks (e.g., Mach limit) might miss. This module was developed as part of the **AI Training** program.

---

## 🎯 Objective
**Goal:** Detect sophisticated GPS spoofing attacks where the fake trajectory is "smooth" enough to pass simple kinematic filters but violates the complex, multidimensional patterns of real flight physics.

**Data Source:** 7-Day flight history from Helsinki-Vantaa (EFHK), comprising >500,000 data points.

---

## 🤖 Model Architectures

### 1. Trajectory Prediction (LSTM)
**Type:** Sequence Modeling (Long Short-Term Memory)
**Function:** Predicts the *next* aircraft position based on the last 10 seconds of flight history.
* **Input:** `[t-10 ... t]` (Lat, Lon, Alt, Speed, Heading)
* **Output:** Predicted state at `t+1`.
* **Anomaly Logic:** If `Distance(Predicted, Real) > Threshold`, the aircraft is deviating from its expected physical path (e.g., impossible acceleration or teleportation).

### 2. Anomaly Detection (Autoencoder)
**Type:** Unsupervised Deep Learning (Reconstruction)
**Function:** Learns the "shape" of normal commercial flight maneuvers.
* **Encoder:** Compresses the 10s flight sequence into a low-dimensional "latent space."
* **Decoder:** Attempts to reconstruct the original path from the latent representation.
* **Anomaly Logic:** If `Reconstruction_Error (MSE) > Threshold`, the flight path is "abnormal" (e.g., a zigzag spoofing pattern that the model has never seen before).

---

## 🛠️ Training Workflow (M4 Max Optimized)

The training pipeline is offloaded to a high-performance workstation (MacBook Pro M4 Max) due to the computational intensity of recurrent neural networks.

1.  **Harvest:** The `fetch_training_data.py` script pulls raw telemetry from the RPi5 InfluxDB.
2.  **Normalize:** Data is scaled to `0-1` range using `MinMaxScaler`.
3.  **Sequence:** Data is sliced into sliding windows (10s sequences).
4.  **Train:** Models are trained using TensorFlow/Keras with Metal (GPU) acceleration.
5.  **Deploy:** The lightweight `.h5` model files and `scaler.gz` are transferred back to the RPi5 for real-time inference.