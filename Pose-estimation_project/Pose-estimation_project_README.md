# 🧍 Pose Estimation Project

## 📖 Description

Detects **33 full-body pose landmarks** using MediaPipe Pose and overlays a connected skeleton on the live video feed. This project serves as the base for pose-aware applications like angle estimation and movement analysis.

Useful for **fitness apps**, **motion capture**, **rehabilitation monitoring**, and **sports analytics**.

---

## 📂 Files

| File | Description |
|------|-------------|
| `PoseStimation.ipynb` | Main Jupyter notebook — full pipeline |
| `PoseModule.py` *(shared)* | Reusable pose detection class (also used in Angle Estimation) |

---

## ⚙️ How It Works

1. Captures video from the webcam in real-time
2. Converts each frame to RGB and passes it to **MediaPipe Pose**
3. Receives 33 body landmarks with normalized `(x, y, z)` coordinates and visibility scores
4. Draws all landmark points and skeleton connections using `mp.solutions.drawing_utils`
5. Returns landmark list for downstream processing (e.g., angle calculation)

### Key Body Landmarks (MediaPipe Pose)

```
Nose: 0         Left Shoulder: 11    Right Shoulder: 12
Left Elbow: 13  Right Elbow: 14      Left Wrist: 15
Right Wrist: 16 Left Hip: 23         Right Hip: 24
Left Knee: 25   Right Knee: 26       Left Ankle: 27
Right Ankle: 28
```

---

## 🧩 How to Use as a Module

```python
import PoseModule as pm
import cv2

cap = cv2.VideoCapture(0)
detector = pm.poseDetector()

while True:
    success, img = cap.read()
    img = detector.findPose(img)
    lmList = detector.findPosition(img)
    if lmList:
        print(lmList[23])  # Left hip position
```

---

## 🛠️ Dependencies

```bash
pip install opencv-python mediapipe
```

---

## ▶️ How to Run

```bash
cd Pose-estimation_project
jupyter notebook PoseStimation.ipynb
```

---

## 📸 Sample Output

![Pose Estimated](../Pose_estimated.jpg)

---

## 🔗 Related Projects

- [📐 Angle Estimation](../Angle-estimation_Project) — Uses this module to compute joint angles
- [🖐️ Hand Tracking](../Handtracking_project) — Similar concept but focused on hands only
