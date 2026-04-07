# ✋ Finger Counter Project

## 📖 Description

This project counts the **number of raised fingers** in real-time by analyzing hand landmark positions from the webcam feed. It displays the count as both a number and a reference image overlay.

Useful for **gesture recognition**, **sign language basics**, and **human-computer interaction** demos.

---

## 📂 Files

| File | Description |
|------|-------------|
| `fingercounter.ipynb` | Main Jupyter notebook |
| `HandTrackingModule.py` | Reusable hand detection and tracking class |
| `finger-number/1.jpg` | Reference image for 1 finger |
| `finger-number/2.jpg` | Reference image for 2 fingers |
| `finger-number/3.jpg` | Reference image for 3 fingers |
| `finger-number/4.jpg` | Reference image for 4 fingers |
| `finger-number/5.jpg` | Reference image for 5 fingers |
| `finger-number/6.jpeg` | Reference image for 6 / closed hand |

---

## ⚙️ How It Works

1. Captures webcam input in real-time
2. Detects **21 hand landmarks** using MediaPipe Hands
3. For each finger, compares the **fingertip y-position** vs the **knuckle y-position**:
   - If fingertip is **above** the knuckle → finger is **UP** ✅
   - If fingertip is **below** the knuckle → finger is **DOWN** ❌
4. Special case for the **thumb**: compares x-position (left/right) instead of y
5. Counts total raised fingers and overlays the matching reference image

---

## 🛠️ Dependencies

```bash
pip install opencv-python mediapipe
```

---

## ▶️ How to Run

```bash
cd Fingercounter_project
jupyter notebook fingercounter.ipynb
```

---

## 📸 Sample Output

![Fingers Counted](../fingers_counted.jpg)

---

## 🔗 Related Projects

- [🖐️ Hand Tracking](../Handtracking_project) — Core hand landmark detection module
- [📏 Distance Estimation](../Distance-estmation_project) — Measures distance between hand landmarks
