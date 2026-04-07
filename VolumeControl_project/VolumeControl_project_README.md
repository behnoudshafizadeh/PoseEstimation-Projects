# 🔊 Volume Control Project

## 📖 Description

Controls the **Windows system audio volume** using hand gestures in real-time. The distance between the **thumb tip** and **index finger tip** is mapped to a volume range (0–100%). As you bring your fingers closer together, the volume decreases; as you spread them apart, it increases.

A practical example of **touchless gesture-based control** using computer vision.

---

## 📂 Files

| File | Description |
|------|-------------|
| `volume-control.ipynb` | Main Jupyter notebook |
| `HandTrackingModule.py` | Reusable hand detection and tracking class |

---

## ⚙️ How It Works

1. Captures webcam input in real-time
2. Detects hand landmarks using **MediaPipe Hands**
3. Gets the coordinates of:
   - Landmark **4** → Thumb tip
   - Landmark **8** → Index finger tip
4. Calculates the **Euclidean distance** between them
5. Maps the distance range (e.g., 20px–200px) to volume range (0%–100%) using `numpy.interp`
6. Sets the system volume using **pycaw** (Python Core Audio Windows library)
7. Displays a visual volume bar and percentage on screen

---

## 🛠️ Dependencies

```bash
pip install opencv-python mediapipe
pip install pycaw comtypes
```

> ⚠️ **Windows only** — `pycaw` uses the Windows Core Audio API and does not work on Linux or macOS.

---

## ▶️ How to Run

```bash
cd VolumeControl_project
jupyter notebook volume-control.ipynb
```

---

## 📸 Sample Output

![Volume Calculated](../Volume_calculated.png)

---

## 🔗 Related Projects

- [🖐️ Hand Tracking](../Handtracking_project) — Core hand detection module
- [📏 Distance Estimation](../Distance-estmation_project) — Same distance calculation technique
- [✋ Finger Counter](../Fingercounter_project) — Another gesture-based control project
