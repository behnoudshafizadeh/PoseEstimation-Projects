# 📏 Distance Estimation Project

## 📖 Description

This project estimates the **pixel distance** between two hand landmarks — typically the left and right hand index fingertips — using coordinate geometry. It processes both static images and real-time webcam input.

Useful for **gesture-based interfaces**, **spatial interaction**, and **hand proximity detection**.

---

## 📂 Files

| File | Description |
|------|-------------|
| `distance-left_right.ipynb` | Main Jupyter notebook |
| `HandTrackingModule.py` | Reusable hand detection and tracking class |
| `input/input1.jpeg` | Sample input image 1 |
| `input/input2.jpeg` | Sample input image 2 |
| `input/input3.jpeg` | Sample input image 3 |
| `output/output1.jpg` | Processed output with distance overlay 1 |
| `output/output2.jpg` | Processed output with distance overlay 2 |
| `output/output3.jpg` | Processed output with distance overlay 3 |

---

## ⚙️ How It Works

1. Detects hand landmarks using **MediaPipe Hands** (up to 2 hands)
2. Identifies the target landmarks on each hand (e.g., index fingertip = landmark 8)
3. Calculates the **Euclidean distance** between the two points:
   ```
   distance = √((x2-x1)² + (y2-y1)²)
   ```
4. Draws a line between the two points and displays the distance value on screen

---

## 🛠️ Dependencies

```bash
pip install opencv-python mediapipe
```

---

## ▶️ How to Run

```bash
cd Distance-estmation_project
jupyter notebook distance-left_right.ipynb
```

---

## 📸 Sample Output

![Distance Estimated](output/output1.jpg)

---

## 🔗 Related Projects

- [🖐️ Hand Tracking](../Handtracking_project) — Core hand landmark detection module
- [🔊 Volume Control](../VolumeControl_project) — Uses distance mapping to control system volume
