# 📌 Project 1 – Proposal

## Title of Topic
**Mobile: Posture Monitoring & Real-Time Fall Detection with Emergency Contact Alerts (On-Device Pose Estimation, Optional Wear OS Fusion)**

## Author
**Nikhil Chowdary Nettem**

---

## One-Paragraph Summary
Falls are a leading cause of injury among seniors, and traditional wearable-based detection systems suffer from compliance and battery limitations. This project investigates a **computer vision–first solution**: real-time fall detection using **on-device human pose estimation models** running on smartphones. Models such as **MoveNet (Google Research), MediaPipe BlazePose, YOLO-pose, and RTMPose** will be explored for their efficiency and accuracy in mobile inference. Fall detection will rely on extracted features including **torso pitch angle, hip/shoulder displacement, velocity changes, and post-impact stillness**, combined through temporal logic. A built-in emergency workflow will issue a **10–15 second “I’m OK?” countdown**, followed by an **SMS alert with GPS location** if the user does not respond. To enhance robustness, an **optional Wear OS extension** will stream accelerometer/gyroscope data to verify impact and reduce false positives. This approach emphasizes **on-device privacy, real-time inference, and feasibility** for a deployable prototype.

---

## Table of Contents
- [1. Introduction and Problem Definition](#1-introduction-and-problem-definition)
- [2. Sensor Possibilities](#2-sensor-possibilities)
- [3. Pose Estimation and Feature Extraction](#3-pose-estimation-and-feature-extraction)
- [4. Successes and Failures (Prior Work)](#4-successes-and-failures-prior-work)
- [5. The Challenges](#5-the-challenges)
- [6. The Future and Conclusions](#6-the-future-and-conclusions)
- [Sources](#sources)

---

## 1. Introduction and Problem Definition
- Why falls are a critical safety issue for seniors.  
- Limitations of wearable-only solutions (user compliance, charging, comfort).  
- Opportunity for **vision-only, smartphone-based fall detection** that is private and portable.  

---

## 2. Sensor Possibilities
- **Primary sensor:** Smartphone RGB camera for pose estimation.  
- **Optional extension:** Wear OS watch IMU (accelerometer + gyroscope) via Data Layer API.  
- Android stack: CameraX (image acquisition), TensorFlow Lite (inference with GPU/NNAPI delegates), ForegroundService for continuous monitoring.  

---

## 3. Pose Estimation and Feature Extraction
- Candidate models: **MoveNet, MediaPipe BlazePose, YOLO-pose, RTMPose.**  
- Feature set:  
  - **Torso angle (neck–shoulder–hip)** for posture/orientation.  
  - **Hip/shoulder vertical displacement and velocity** for sudden falls.  
  - **Angular velocity of torso** for flips.  
  - **Stillness detection** for post-impact inactivity.  
- Temporal smoothing and confidence gating to reduce jitter and low-light errors.  

> **Optional Wear OS Fusion (Algorithm Sketch):**  
> 1) CV marks a **fall candidate (t₀)** if ≥2 of: torso flip ≥ ~70°, hip/shoulder rapid descent, stillness after motion.  
> 2) Query watch IMU window around t₀; verify **|a| spike (~>3 g)**, **|ω| rotation (300–500 °/s)**, then **stillness (1–3 s)**.  
> 3) Fuse signals → raise confidence; proceed to alert flow if high.  

---

## 4. Successes and Failures (Prior Work)
- **Successes:** Pose-based detection runs in real time and protects privacy (no cloud video).  
- **Failures:** Susceptible to **false positives** (fast sit-downs, bending) and **failures in occlusion/low light**.  
- **Mitigation:** Optional Wear OS fusion (impact + rotation + stillness) reduces false alarms.  

---

## 5. The Challenges
- **Technical:** Inference latency, robustness under variable lighting, noisy keypoints.  
- **Human factors:** Balance sensitivity vs. false alarms; unobtrusive “I’m OK?” prompts.  
- **System design:** Power-efficient ForegroundService and reliable background operation.  

---

## 6. The Future and Conclusions
- Enhancements: **Depth maps (ARCore or MiDaS)** for floor proximity; **personalized thresholds**; **temporal deep models** (MoViNet, TCN).  
- Extensions: **Posture monitoring** (slouch detection) and **mobility tracking** (gait).  
- Goal: a CV-first assistive toolkit for senior safety and wellness.  

---

## Sources

**[1] TensorFlow Hub – MoveNet**  
Citation: Google Research. *MoveNet: Ultra Fast and Accurate Pose Detection Model.* TensorFlow Hub. https://www.tensorflow.org/hub/tutorials/movenet  
- **Synopsis:** MoveNet is a family of lightweight pose estimation models (Lightning vs Thunder), optimized for mobile devices with 17 body keypoints at real-time FPS. It is widely used as a baseline in posture monitoring and fall detection pipelines.  
- **Reliability:** Developed and maintained by Google Research, published on TensorFlow Hub, and validated in multiple academic and industry projects. This is a highly reliable reference for mobile pose estimation.  

**[2] Zhang, J., & Ni, H. (2025). A Real-Time Fall Detection System Based on MoveNet and LSTM. *International Journal of Advanced Computer Science and Applications (IJACSA)*, 16(8), 113–121. https://thesai.org/Downloads/Volume16No8/Paper_11-A_New_Method_for_Real_Time_Fall_Detection.pdf**  
- **Synopsis:** This paper combines MoveNet pose estimation with an LSTM-based temporal classifier for fall detection. The system achieves ~91.7% accuracy with a latency of ~15 ms/frame on constrained devices, demonstrating both feasibility and robustness for real-time deployment.  
- **Reliability:** Peer-reviewed and published in *IJACSA*, a recognized computer science journal. Provides quantitative benchmarks and reproducible methodology, making it a credible technical source.  

---

## Visual Overview (Mermaid)
```mermaid
flowchart TD
  A[CameraX YUV frames] --> B[Pose Model (MoveNet/BlazePose)]
  B --> C[Features: torso angle, Δy, velocity, stillness]
  C --> D{≥2 cues?}
  D -- yes --> E[Fall candidate (t₀)]
  E --> F{Wear OS available?}
  F -- yes --> G[IMU window: |a| spike, |ω|, stillness]
  G --> H[Fuse → high confidence]
  F -- no --> H
  H --> I[10–15s 'I'm OK?' dialog]
  I -- cancel --> J[Resume monitoring]
  I -- no response --> K[SMS + GPS to contacts]

