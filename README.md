# najeed
AI-powered drone system for rapid accident assessment and emergency response.⁠
<div align="center">

# 🚁 NAJEED (نَجِيد)
### AI-Powered. Life-Focused.
**An AI Drone System for Rapid Accident Assessment & Emergency Response**

*Tuwaiq Academy Capstone Project | Supported by Saudi Federation for Cybersecurity, Programming and Drones (SAFCSP)*

---

</div>

## 📌 Project Overview
**NAJEED** is an intelligent aerial assessment system designed to bridge the critical time gap between an accident occurrence and the physical arrival of emergency response teams. By deploying an AI-enabled drone to stream real-time footage of an emergency scene, NAJEED automatically detects casualties, analyzes body posture and movement, estimates responsiveness, and flags visible injuries before rescue workers enter the location.

> *"Technology that reaches them before help can."*

---

## 🚨 Problem Statement
In emergency response, every second counts. Traditional first-response workflows face three critical bottlenecks:
1. **Scene Visibility Delay:** First responders cannot assess scene severity, casualty count, or injury conditions until they physically arrive.
2. **Triage Bottlenecks:** On-ground casualty triage is conducted sequentially (one person at a time), delaying life-saving prioritization.
3. **Hazardous Environments:** Rescue crews enter unverified, unstable, or hazardous scenes without situational awareness, risking team safety.

---

## 💡 Solution & Core Features
NAJEED sends an autonomous/remotely piloted drone to inspect the site immediately. An AI engine running on a connected edge station analyzes the video stream to deliver instant actionable triage metrics:

* **Real-time Multi-Casualty Detection:** Detects and tracks multiple individuals in a single frame.
* **Pose & Keypoint Analysis:** Uses keypoint tracking across frames to quantify movement level (`HIGH`, `MEDIUM`, `LOW`, `NO MOVEMENT`).
* **Rule-Based Responsiveness Estimation:** Evaluates body movement to classify status (`CONSCIOUS`, `UNCONSCIOUS`, `UNCERTAIN`) for quick triage prioritization.
* **Wound & Injury Segmentation:** Instance segmentation model trained specifically to identify and delineate visible wound areas.

---

## ⚙️ How It Works (Pipeline Architecture)

```
[ Live Video Feed ] ──> [ YOLO11 Pose Model ] ──> [ Keypoint Tracking ] ──> [ Movement Engine ] ──> [ Triage Output ]
   (Drone Camera)         (Person Detection)        (Joint Coordinates)      (Rule-Based Logic)   (Conscious/Unconscious)
                                │
                                └───> [ YOLO Instance Segmentation ] ──> [ Wound Area Masking & Confidence ]
```

1. **Stream Intake:** Drone streams real-time video feed via Wi-Fi link to ground laptop/station.
2. **Human Pose Estimation:** Pre-trained **YOLO11 Pose** detects individuals and extracts 17 body keypoints per person.
3. **Movement Calculation:** Calculates keypoint displacement vector across consecutive frames.
4. **Responsiveness Engine:** Rule-based heuristics evaluate movement trends to output a non-diagnostic responsiveness estimate.
5. **Wound Detection Engine:** Parallel computer vision pipeline runs instance segmentation to highlight injuries on visible skin.

---

## 📊 Model Performance & Testing Results

The wound segmentation model was evaluated on a dedicated test set with the following metrics:

| Metric | Bounding Box | Segmentation Mask |
| :--- | :---: | :---: |
| **Precision** | **96.97%** | **96.97%** |
| **Recall** | **98.81%** | **98.81%** |
| **mAP@50** | **99.29%** | **99.29%** |
| **mAP@50-95** | **83.94%** | **82.65%** |

### Test Scenario Validation
* **Correctly Identified:** 83 out of 84 wound regions flagged correctly on held-out test data.
* **Multi-Person Tracking:** Successfully classified multiple casualties independently within the same camera frame during test flights.

---

## 🛠️ Hardware & Tech Stack

* **Drone Platform:** Tello / RoboMaster TT Quadcopter (Wi-Fi streaming)
* **Edge Workstation:** Laptop processing onboard live stream
* **Computer Vision Frameworks:** Ultralytics YOLO (YOLO11 Pose & YOLO Segmentation)
* **Languages & Tools:** Python, OpenCV, Roboflow

---

## 🚧 Challenges Encountered

* **Camera Resolution Constraints:** Stream resolution limitations on lightweight test drones.
* **Environmental Variance:** Ambient lighting changes and steep drone camera angles affecting keypoint detection.
* **Occlusion:** Partially visible bodies (e.g., trapped or covered casualties).
* **Intentional Stillness vs. Unconsciousness:** Discerning intentional posture freeze from true unresponsiveness.
* **Flight Duration:** Battery constraints restricting active scene observation windows.

---

## 🔮 Future Roadmap

* 📍 **GPS Casualty Mapping:** Automatic geo-tagging of casualty coordinates for rescue navigation.
* 🛰️ **Autonomous Navigation:** Pathfinding and obstacle avoidance in complex environments.
* 🌡️ **Thermal Imaging Support:** Integration of FLIR/Thermal sensors for night operation and body-heat detection.
* 🚑 **Automated Severity Level:** Standardized triage rating (`LOW` / `MEDIUM` / `HIGH`).
* 🎙️ **Two-Way Audio Comms:** Direct voice link between remote dispatcher and casualties on site.

---

## 👥 Team Members

* **Nuha Alrubayyi**
* **Shahad Algadah**
* **Mariam Alessi**
* **Faisal Alkhater**
* **Mary Mitham**

*Developed as part of Tuwaiq Academy Capstone Program.*
```

I have created a comprehensive `README.md` file that captures all details from your project slides, including the vision, problem statement, AI architecture, YOLO11 Pose & Segmentation models, performance metrics, challenges, and future roadmap.