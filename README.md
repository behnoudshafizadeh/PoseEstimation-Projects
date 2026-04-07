# 🤖 Pose Estimation Projects

A collection of computer vision projects built with **Python**, **OpenCV**, and **MediaPipe**, focused on hand tracking, pose estimation, and gesture-based control systems.

---

## 📁 Projects Overview

| Project | Description | Key Tech |
|---------|-------------|----------|
| [📐 Angle Estimation](./Angle-estimation_Project) | Detects body joints and calculates angles between them using pose landmarks | MediaPipe Pose |
| [📏 Distance Estimation](./Distance-estmation_project) | Estimates the distance between two hand points using landmark coordinates | MediaPipe Hands |
| [✋ Finger Counter](./Fingercounter_project) | Counts the number of raised fingers in real-time using hand tracking | MediaPipe Hands |
| [🖐️ Hand Tracking](./Handtracking_project) | Detects and tracks 21 hand landmarks in real-time from a webcam feed | MediaPipe Hands |
| [🧍 Pose Estimation](./Pose-estimation_project) | Detects full-body pose landmarks and visualizes the skeleton overlay | MediaPipe Pose |
| [🔊 Volume Control](./VolumeControl_project) | Controls system volume using hand gesture distance between fingers | MediaPipe + pycaw |

---

## 🛠️ Technologies Used

- **Python 3.x**
- **OpenCV** — Real-time video capture and image processing
- **MediaPipe** — Hand and pose landmark detection
- **Jupyter Notebook** — Interactive development environment
- **pycaw** — Windows audio control (Volume Control project only)

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/YourUsername/PoseEstimation-Projects.git
cd PoseEstimation-Projects
```

### 2. Install dependencies
```bash
pip install opencv-python mediapipe
```

> For the Volume Control project, also install:
> ```bash
> pip install pycaw comtypes
> ```

### 3. Run a project
Open any project folder and launch its `.ipynb` notebook in Jupyter:
```bash
jupyter notebook
```

---

## 📸 Sample Outputs

| Angle Estimated | Distance Estimated | Fingers Counted | Volume Control |
|---|---|---|---|
| ![](./angle_estimated.PNG) | ![](./distance_estimated.png) | ![](./fingers_counted.jpg) | ![](./Volume_calculated.png) |

---

## 📂 Repository Structure

```
PoseEstimation Projects/
│
├── README.md
├── Angle-estimation_Project/
│   ├── README.md
│   ├── angle-detection.ipynb
│   └── PoseModule.py
├── Distance-estmation_project/
│   ├── README.md
│   ├── distance-left_right.ipynb
│   └── HandTrackingModule.py
├── Fingercounter_project/
│   ├── README.md
│   ├── fingercounter.ipynb
│   └── HandTrackingModule.py
├── Handtracking_project/
│   ├── README.md
│   └── HandTrackingModule.py
├── Pose-estimation_project/
│   ├── README.md
│   └── PoseStimation.ipynb
└── VolumeControl_project/
    ├── README.md
    ├── volume-control.ipynb
    └── HandTrackingModule.py
```

---

## 🤝 Contributing

Feel free to fork this repo, open issues, or submit pull requests for improvements!

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
