# 🖐️ Hand Tracking Project

## 📖 Description

The **core hand tracking module** used as the foundation for all other hand-based projects in this collection. It detects and tracks **21 hand landmarks** in real-time from a webcam feed using MediaPipe Hands, and exposes a clean reusable class interface.

---

## 📂 Files

| File | Description |
|------|-------------|
| `HandTrackingModule.py` | Core reusable hand tracking class (imported by other projects) |

---

## ⚙️ How It Works

1. Initializes **MediaPipe Hands** with configurable parameters (max hands, detection confidence, tracking confidence)
2. Reads each webcam frame and converts it from BGR to RGB for MediaPipe processing
3. Detects up to **2 hands** and their 21 landmarks per hand
4. Draws landmark points and skeleton connections on the frame
5. Returns landmark positions as a list of `(id, x, y)` tuples for use in downstream logic

### Hand Landmark Map (MediaPipe)

```
Wrist: 0
Thumb:  1(CMC) 2(MCP) 3(IP)  4(TIP)
Index:  5(MCP) 6(PIP) 7(DIP) 8(TIP)
Middle: 9(MCP) 10(PIP) 11(DIP) 12(TIP)
Ring:   13(MCP) 14(PIP) 15(DIP) 16(TIP)
Pinky:  17(MCP) 18(PIP) 19(DIP) 20(TIP)
```

---

## 🧩 How to Use as a Module

```python
import HandTrackingModule as htm
import cv2

cap = cv2.VideoCapture(0)
detector = htm.handDetector(detectionCon=0.75)

while True:
    success, img = cap.read()
    img = detector.findHands(img)
    lmList = detector.findPosition(img)
    if lmList:
        print(lmList[8])   # Index fingertip position
```

---

## 🛠️ Dependencies

```bash
pip install opencv-python mediapipe
```

---

## 📸 Sample Output

![Hand Tracked](../Hand_tracked.jpg)

---

## 🔗 Used In

This module is imported and reused in:

- [📏 Distance Estimation](../Distance-estmation_project)
- [✋ Finger Counter](../Fingercounter_project)
- [🔊 Volume Control](../VolumeControl_project)
