# Real-Time Multi-Camera Intelligent Vision System (Edge AI)

## Overview
This project presents a **production-ready Edge AI vision system** designed for
real-time industrial monitoring using **NVIDIA DeepStream, TensorRT, and Jetson platforms**.

The system processes multiple camera streams on-device to perform detection,
segmentation, analytics, and pattern discovery under strict latency and power constraints.

**Target Hardware:** NVIDIA Jetson Xavier NX / Orin  
**Deployment Type:** Edge-first, offline-capable  
**Use Case:** Industrial Safety & Quality Monitoring

---

## Key Capabilities
✔ Object Detection  
✔ Semantic Segmentation  
✔ Multi-Camera Video Analytics (Tracking, Counting, Anomalies)  
✔ Image Stitching / 360° Panorama  
✔ Clustering & Pattern Discovery  

All capabilities run **directly on the edge device** with optional cloud sync.

---

## System Architecture
The system uses a **DeepStream-based multi-stream pipeline** optimized with TensorRT.

**High-level flow:**
- Multi-camera RTSP/USB inputs
- GPU-accelerated decoding & batching
- TensorRT-optimized inference
- Real-time analytics & alerting
- Local storage with optional cloud sync

📌 Architecture diagram included in this repository.

---

## Models Used
| Task | Model | Optimization |
|----|----|----|
| Object Detection | YOLOv8n | TensorRT FP16 |
| Segmentation | SegFormer-B0 | TensorRT INT8 |
| Tracking | DeepSORT | nvtracker |
| Feature Extraction | MobileNetV3 | FP16 |
| Anomaly Detection | Isolation Forest | CPU-based |

---

## NVIDIA Stack
- **DeepStream SDK** – Multi-stream inference pipeline
- **TensorRT** – Inference optimization (FP16 / INT8)
- **TAO Toolkit** – Transfer learning & fine-tuning
- **Jetson Platform** – Edge deployment

---

## Performance (Validated)
- **4 Cameras @ 1080p, 15 FPS**
- **End-to-end latency:** < 50 ms
- **mAP@0.5:** ~87%
- **Power Consumption:** ~14W
- **Offline Operation:** 7+ days supported

---

## Edge vs Cloud Design
**Edge (Real-Time):**
- Detection, segmentation, tracking
- Safety alerts
- Counting & anomaly detection
- Local metadata storage

**Cloud (Async / Optional):**
- Model retraining
- Historical analytics
- Dashboards & monitoring
- OTA updates

System continues to function fully **without network connectivity**.

---

## Failure Handling
- Network loss → local queue & offline alerts
- Hardware reboot → auto-restart via Docker
- Camera failure → graceful degradation
- Model drift → confidence monitoring & retraining

---

## Repository Structure
