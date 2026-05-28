# Real-Time Pothole Detection & Severity Estimation for ADAS Vehicles

**Anticipatory, multi-sensor pothole detection with severity scoring — from edge to cloud, built for Intelligent Transportation Systems (ITS).**

Most ADAS watch other vehicles, pedestrians, and lane markings — but treat the road surface as if it were flawless. This project makes the **road surface a first-class ADAS input**: it detects potholes *ahead* of the wheel, judges *how severe* each one is, and reports geo-tagged events to a live cloud dashboard that can notify municipal authorities.

> Not just *"is there a pothole?"* — but *"how severe is it?"*

![Status](https://img.shields.io/badge/status-prototype-success)
![Model](https://img.shields.io/badge/model-YOLOv8n-blue)
![mAP@0.5](https://img.shields.io/badge/mAP%400.5-92%25-brightgreen)
![Speed](https://img.shields.io/badge/throughput-32_FPS-orange)
![Edge](https://img.shields.io/badge/edge-Raspberry_Pi_5_%2B_Hailo--8-red)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Live Dashboard — RoadWatch](#live-dashboard--roadwatch)
- [System Architecture](#system-architecture)
- [Pothole Severity Index (PSI)](#pothole-severity-index-psi)
- [Results](#results)
- [Hardware](#hardware)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Roadmap](#roadmap)
- [Paper & Citation](#paper--citation)
- [Authors](#authors)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Overview

This is a real-time, multi-sensor, deep-learning framework that integrates a **YOLOv8-nano** detector with an **IMU analytics** pipeline and **LiDAR / ultrasonic** ranging to deliver anticipatory pothole detection and severity estimation for ADAS-equipped vehicles.

Two common approaches each fail on their own:

- **Vision-only** detectors struggle in low light, glare, rain, and shadow.
- **IMU-only** methods only register an impact *after* the wheel has already hit the defect.

Their weaknesses do not overlap, so the system **fuses** them: vision provides early warning and localization, the IMU provides weather-robust confirmation and a physical measure of impact, and LiDAR/ultrasonic ranging validates each visual detection. Every confirmed event is scored on a continuous **0–10 Pothole Severity Index (PSI)** and pushed to a cloud dashboard for city-scale road-condition mapping.

The detector was trained on a **custom Indian-road dataset** (2,742 images → 5,206 after augmentation) and deployed on an embedded edge platform.

---

## Key Features

- **Anticipatory detection** — spots potholes ahead of the vehicle using a forward camera.
- **Tri-modal sensor fusion** — vision + IMU + LiDAR/ultrasonic on a single low-power edge node.
- **Pothole Severity Index (PSI)** — a continuous 0–10 score mapped to three operational tiers.
- **Decision-level validation** — LiDAR depth and ultrasonic range cross-check rejects shadows, patches, and lane markings.
- **Real-time edge inference** — 92% mAP@0.5 at 32 FPS (~31 ms) on Raspberry Pi 5 + Hailo-8.
- **Edge-to-cloud loop** — geo-tagged events stream to a crowd-sourced map; hazardous defects auto-notify the responsible authority.
- **Live monitoring dashboard** — a Leaflet-based control-room UI (see below).
- **Standards-aware** — examined against ISO 26262, ISO 21448 (SOTIF), and SAE J3016 Level-1.

---

## Live Dashboard — RoadWatch

`pothole_dashboard.html` is a self-contained, single-file web dashboard (Leaflet + vanilla JS) that visualizes detected potholes on a live map.

**Features**

- Interactive map with potholes color-coded by severity (green = minor, amber = moderate, red = hazardous).
- KPI strip: total detected, hazardous / moderate / minor counts, network-average PSI, and authority tickets.
- Live detections feed with a streaming event log; click an event to fly the map to it.
- Severity breakdown bars, severity/road/vehicle filters, search, and pause/resume controls.
- Click any marker for a detail popup (PSI, tier, GPS, vehicle, confidence, timestamp) with a one-click *Notify Authority* action for hazardous defects.

**Run it**

```bash
# Option 1 — just open the file
open pothole_dashboard.html          # macOS
# or double-click it in your file manager

# Option 2 — serve locally (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000/pothole_dashboard.html
```

> The map requires an internet connection to load tiles. It uses CARTO dark tiles by default and automatically falls back to OpenStreetMap.

> **Note:** the dashboard currently streams **simulated demonstration data** so it is interactive out of the box. To connect it to the real system, replace the data generator with calls to your cloud API — the rendering functions (`addPothole`, `renderFeed`, `updateKPIs`) are data-driven, so only the data source changes.

---

## System Architecture

A synchronized, six-stage edge-to-cloud pipeline:

```
 ┌──────────────┐   ┌───────────────┐   ┌──────────────┐   ┌────────────┐   ┌──────────────┐
 │   1. SENSE   │ → │  2. DETECT    │ → │ 3. VALIDATE  │ → │ 4. SCORE   │ → │ 5. RESPOND   │
 │ cam·IMU·LiDAR│   │  YOLOv8n      │   │ LiDAR + US   │   │   PSI 0–10 │   │ alert+brake  │
 │ ·ultrasonic  │   │  detection    │   │ cross-check  │   │  3 tiers   │   │ +cloud/auth. │
 │ ·GPS         │   │               │   │              │   │            │   │              │
 └──────────────┘   └───────────────┘   └──────────────┘   └────────────┘   └──────────────┘
```

1. **Sensor input** — forward camera, MPU-6050 IMU, TF-Luna LiDAR, HC-SR04 ultrasonic, GPS.
2. **Detection** — YOLOv8n runs on the Hailo-8 accelerator, emitting boxes, confidence, and positions.
3. **Validation** — vision detections are cross-checked against LiDAR depth and ultrasonic range.
4. **Severity** — PSI fuses vision geometry, depth, and IMU impact dynamics into a 0–10 score.
5. **Response & reporting** — driver alert + graduated deceleration; geo-tagged event pushed to the cloud; municipal authority notified for hazardous defects.

Frontal obstacle ranging is fused hierarchically: `< 80 cm → stop`, `80–150 cm → averaged`, `> 150 cm → LiDAR`.

---

## Pothole Severity Index (PSI)

A continuous **0–10** score combining vision geometry, ranging-based depth, and IMU impact dynamics, mapped to three tiers:

| Tier | PSI range | In-vehicle response | Cloud / authority action |
|------|-----------|---------------------|--------------------------|
| **Minor** | `PSI < 4.5` | Silent dashboard indicator | Logged for trend analysis |
| **Moderate** | `4.5 ≤ PSI ≤ 7` | Audible/haptic alert + advisory deceleration | Broadcast to nearby vehicles; routine repair ticket |
| **Hazardous** | `PSI > 7` | Firm graduated deceleration + persistent warning | Automatic high-priority municipal notification (GPS, image, timestamp) |

---

## Results

YOLOv8n was selected from four candidates for the best accuracy/latency balance on embedded hardware.

**Detection performance (held-out test set)**

| Metric | Value |
|--------|-------|
| Precision | 92% |
| Recall | 88% |
| F1-score | 90% |
| mAP@0.5 | 92% |
| mAP@0.5:0.95 | 67% |
| Throughput | 32 FPS (~31 ms/frame) |

**Model selection study**

| Model | mAP@0.5 | mAP@0.5:0.95 | FPS | Edge suitability |
|-------|:------:|:------------:|:---:|:----------------:|
| YOLOv5s | 89% | 61% | 20 | Moderate |
| YOLOv7-tiny | 90% | 63% | 26 | Good |
| **YOLOv8n** | **92%** | **67%** | **32** | **Best** |
| YOLOv8s | 94% | 71% | 20 | Heavy |

**Confusion matrix** (2,000 instances): 880 TP · 120 FN · 77 FP · 923 TN.

**Dataset**

| Parameter | Milestone 1 | Milestone 2 | Milestone 3 |
|-----------|:----------:|:----------:|:----------:|
| Images collected | 500 | 1,500 | 2,742 |
| After augmentation | 1,200 | 3,000 | 5,206 |

Split: 2,500 train / 143 validation / 63 test · single `pothole` class · Indian road conditions.

---

## Hardware

| Component | Part | Role |
|-----------|------|------|
| Edge computer | Raspberry Pi 5 | Central processing & sensor fusion |
| AI accelerator | Hailo-8 (AI HAT) | Runs the quantized YOLOv8n model |
| Camera | RGB, 640×640 | Forward road view |
| IMU | MPU-6050 (I²C, 100 Hz) | Vertical acceleration & angular motion |
| LiDAR | TF-Luna | Frontal distance & depth cues |
| Ultrasonic | HC-SR04 | Short-range obstacle / blind-spot |
| GPS | — | Geo-tagging detections |
| Power | 12 V / 24 V → DC-DC | Vehicle-compatible regulated supply |

The module operates strictly as an **auxiliary ADAS unit** over CAN bus — it issues alerts and recommendations and **never overrides** the braking or steering ECUs.

---

## Tech Stack

- **Detection:** Ultralytics YOLOv8 (PyTorch), OpenCV
- **Edge deployment:** ONNX → Hailo (`.pt → .onnx → .hef`), 8-bit integer quantization
- **Training:** Google Colab (NVIDIA Tesla T4), SGD, 100 epochs, 640×640, mosaic/HSV/flip augmentation
- **Dashboard:** Leaflet, HTML/CSS, vanilla JavaScript
- **Cloud (planned):** time-series store + web dashboard, V2X / store-and-forward connectivity

---

## Repository Structure

> Suggested layout — adapt to your actual files.

```
.
├── README.md
├── LICENSE
├── dashboard/
│   └── pothole_dashboard.html     # RoadWatch live monitoring dashboard
├── model/
│   ├── train.py                   # YOLOv8n training script / config
│   ├── export_hailo.md            # .pt → .onnx → .hef conversion notes
│   └── weights/                   # trained weights (.pt / .hef)
├── edge/
│   ├── fusion.py                  # sensor-fusion + PSI logic
│   └── sensors/                   # IMU, LiDAR, ultrasonic, GPS drivers
├── data/
│   └── dataset.yaml               # dataset config (single `pothole` class)
├── docs/
│   ├── paper.pdf                  # research paper
│   └── figures/                   # architecture, results, hardware images
└── requirements.txt
```

---

## Getting Started

### 1. Clone

```bash
git clone https://github.com/<your-username>/pothole-detection-adas.git
cd pothole-detection-adas
```

### 2. Run the dashboard

```bash
python3 -m http.server 8000
# open http://localhost:8000/dashboard/pothole_dashboard.html
```

### 3. (Optional) Train the detector

```bash
pip install ultralytics
# train YOLOv8n on the custom dataset
yolo detect train model=yolov8n.pt data=data/dataset.yaml \
    epochs=100 imgsz=640 batch=16 optimizer=SGD
# run inference
yolo detect predict model=model/weights/best.pt source=path/to/road.jpg
```

> The custom dataset and trained weights are available from the corresponding author on reasonable request.

---

## Roadmap

- [ ] Quantify per-class PSI accuracy on a labelled ground-truth set
- [ ] Stereo / denser depth for true geometric severity
- [ ] Native cellular-V2X integration for low-latency peer alerts
- [ ] Federated learning (improve the model without uploading raw imagery)
- [ ] Transformer multi-frame temporal model for small/occluded defects
- [ ] Rural & low-connectivity field validation; low-carbon impact study
- [ ] Connect the dashboard to a live backend (REST API + database)

---

## Paper & Citation

This work is described in detail in our research paper (targeted at the *International Journal of Intelligent Transportation Systems Research*, Springer). See [`docs/paper.pdf`](docs/).

```bibtex
@article{bendre2025pothole,
  title   = {Real-Time Pothole Detection and Severity Estimation System for
             ADAS-Enabled Vehicles Using YOLOv8 and IMU-Based Sensor Analytics
             within Intelligent Transportation Systems},
  author  = {Bendre, Varsha S. and Pawar, Aniket and Aglave, Vishakha and Chaudhary, Soham},
  journal = {Manuscript submitted for publication},
  year    = {2025}
}
```

---

## Authors

- **Dr. Varsha S. Bendre** — Project Guide (corresponding author)
- **Aniket Pawar**
- **Vishakha Aglave**
- **Soham Chaudhary**

Department of Electronics & Telecommunication Engineering,
Pimpri Chinchwad College of Engineering (PCCOE), Nigdi, Pune, Maharashtra, India.

---

## License

Released under the [MIT License](LICENSE). You are free to use, modify, and distribute this work with attribution.

---

## Acknowledgements

The authors thank the Department of Electronics & Telecommunication Engineering, PCCOE, Pune, for laboratory facilities, and gratefully acknowledge the guidance of the project guide and coordinator.
