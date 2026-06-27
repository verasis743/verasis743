# Verasis Kour

**PhD Researcher → ML / IoT Engineer**  
University of Jammu · Thesis submitted, defense pending

I build machine learning systems that run on edge hardware and solve real
industrial problems — not just models that score well on benchmarks.

My doctoral research delivered an end-to-end IoT-integrated predictive
maintenance framework validated across **220 electromechanical machines
at 20 SMEs** — from sensor data collection on Raspberry Pi 4 to
real-time fault alerts via MQTT and Node-RED.

---

## What I Work On

**Multimodal Deep Learning**  
Fusing thermal and acoustic sensor data into a single CNN that outperforms
either modality alone — 99.33% fault classification accuracy under clean
conditions, robust across 5 noise types at SNRs from +20 to −10 dB.

**IoT & Edge Deployment**  
Full-stack sensor pipelines: INMP441 MEMS microphones, ESP32, Raspberry Pi 4,
Mosquitto MQTT broker, Node-RED dashboards. Sub-200ms end-to-end inference
latency without GPU dependency.

**Fault Diagnosis & Predictive Maintenance**  
Thermal CNN, acoustic CNN, early-fusion multimodal CNN, and GMM-based
anomaly detection — each validated on real industrial machines across
multiple SME environments.

---

## Featured Projects

### [Early-Fusion Multimodal CNN for Electromechanical Fault Diagnosis](https://github.com/verasis743/predictive-maintenance-multimodal-cnn)

Combines thermal imaging (3-channel RGB) and acoustic log-mel spectrograms
(1-channel) into a 4-channel fused input for a lightweight depthwise
separable CNN — designed for deployment on Raspberry Pi 4 via ONNX Runtime.

| | |
|---|---|
| **Accuracy** | 99.33% (clean test set) |
| **Machines evaluated** | 31 electromechanical machines |
| **Noise robustness** | 5 noise types × 6 SNR levels (−10 to +20 dB) |
| **Edge deployment** | ONNX → Raspberry Pi 4 → MQTT → Node-RED |
| **Framework** | PyTorch 2.x, torchaudio, albumentations |

---

### [GMM-Based Fault Signature Modelling for IoT Deployment](https://github.com/verasis743/gmm-fault-signature-iot)

GPU-free statistical fault classifier validated across 160 electromechanical
machines at 20 SMEs — designed for Raspberry Pi 4 deployment via ONNX and
MQTT. Corresponding Springer journal paper published 2024.

| | |
|---|---|
| **Machines evaluated** | 160 across 20 SMEs |
| **Pipeline** | STFT → DTW → PCA → Mahalanobis → GMM |
| **Deployment** | CPU-only · joblib → Raspberry Pi 4 → MQTT → Node-RED |
| **Publication** | Springer, *Automatic Control and Computer Sciences* (2024) |
| **Framework** | librosa · scikit-learn · scipy · joblib |

---

## Publication

**GMM Based Fault Signature Estimation of Electromechanical Machines
for Small and Medium-Sized Enterprises in IoT Environment**  
*Automatic Control and Computer Sciences*, Vol. 58, Issue 6, pp. 663–678 (2024)  
Springer / Pleiades Publishing · DOI: [10.3103/S014641162470113X](https://link.springer.com/article/10.3103/S014641162470113X)

---

## Technical Skills

**ML & Deep Learning:** PyTorch · TensorFlow · CNN · GMM · UMAP · scikit-learn  
**Audio & Signal Processing:** torchaudio · librosa · log-mel spectrograms · SNR-controlled noise  
**Computer Vision:** OpenCV · albumentations · thermal imaging  
**IoT & Edge:** Raspberry Pi 4 · ESP32 · INMP441 · MQTT · Mosquitto · Node-RED · ONNX Runtime  
**Languages:** Python · MATLAB  
**Tools:** Git · Jupyter · Spyder · Linux

---

## Qualifications

- UGC-NET with Junior Research Fellowship (JRF) — Electronics & Communication Engineering
- GATE — Electronics & Communication Engineering
- PhD, University of Jammu *(thesis submitted, defense pending)*

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Verasis%20Kour-0077B5?style=flat&logo=linkedin)](https://www.linkedin.com/in/verasiskour)
