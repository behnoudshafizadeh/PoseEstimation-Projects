# 📐 Angle Estimation Project

## 📖 Description

This project detects human body joints using **MediaPipe Pose** and calculates the angle between three landmarks (e.g., shoulder → elbow → wrist). It overlays the computed angle value directly on the video frame in real-time.

Useful applications include **fitness tracking**, **physiotherapy monitoring**, and **sports performance analysis**.

---

## 📂 Files

| File | Description |
|------|-------------|
| `angle-detection.ipynb` | Main Jupyter notebook — runs the full pipeline |
| `PoseModule.py` | Reusable class for pose detection and angle calculation |
| `angle_estimated.PNG` | Sample output showing angle overlay |
| `angle_estimated_2.jpg` | Second sample output |
| `point_detected.jpg` | Landmark detection visualization |
| `point_detected_2.jpg` | Second landmark detection sample |

---

## ⚙️ How It Works

1. Captures video from webcam in real-time
2. Passes each frame through **MediaPipe Pose** to detect 33 body landmarks
3. Selects 3 specific landmarks (e.g., hip, knee, ankle)
4. Calculates the angle using **vector mathematics**:
   - Computes two direction vectors from the middle point
   - Uses `math.atan2` to find the angle in degrees
5. Displays the angle value on screen at the joint location

---

## 🛠️ Dependencies

```bash
pip install opencv-python mediapipe
```

---

## ▶️ How to Run

```bash
cd Angle-estimation_Project
jupyter notebook angle-detection.ipynb
```

---

## 📸 Sample Output

![Angle Estimated](angle_estimated.PNG)

---

## 🔗 Related Projects

- [🧍 Pose Estimation](../Pose-estimation_project) — Base pose detection module
- [📏 Distance Estimation](../Distance-estmation_project) — Spatial measurement between landmarks
