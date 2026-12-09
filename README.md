# 🚁 Drone Telemetry System (YOLOv8 Target Lock)

![Drone Telemetry HUD](assets/hud-demo.png)

## 📌 Project Overview

Real-time computer vision and telemetry Heads-Up Display (HUD) built with **Python**, **Ultralytics YOLOv8**, and **OpenCV** for autonomous search-and-rescue drones and obstacle/target tracking.

The system processes a live camera or video feed frame-by-frame, runs object detection on a standardized `640x640` pipeline, highlights targets with tactical HUD overlays, locks onto objects inside the central targeting corridor, and logs mission telemetry to disk.

---

## ⚙️ Key Engineering Features

- **Real-Time YOLOv8 Inference (`yolov8n.pt`):** Fast neural network object detection using streaming inference on `640x640` frames.
- **Confidence Threshold Filtering:** Enforces a **60% (`0.6`) confidence threshold** to eliminate ghost detections and false positives.
- **Autonomous Target Lock Logic:** Monitors the center **20% corridor** (`lock_left = 256` to `lock_right = 384`) of the `640x640` frame:
  - **Red Box (`TARGET LOCKED`):** Object bounding-box center lies inside the central lock zone.
  - **Green Box (`SCANNING`):** Object is tracked outside the central lock zone.
- **Simulated Proximity & Live FPS Telemetry:** Estimates relative target distance (`1000 / (box_height + 1)`), renders center crosshairs, and displays real-time FPS on the HUD.
- **Automated Mission Telemetry Logging (`mission_log.csv`):** Records `Timestamp`, `Object`, `Confidence`, `Status`, `CenterX`, `CenterY`, and `SimulatedDistance` every 10 frames.

---

## 🛠️ Tech Stack

- **Python 3**
- **Ultralytics YOLOv8** (`yolov8n.pt`)
- **OpenCV (`cv2`)**
- **CSV & Datetime** (standard library telemetry logging)

---

## ▶️ Quick Start

```bash
pip install ultralytics opencv-python
python drone_detection.py
```

*(Press **`q`** to stop the mission and save telemetry logs to `mission_log.csv`.)*

---

## 👨💻 Author

**Muqsit Hassan**
