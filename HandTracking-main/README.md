
# Hand Gesture Volume Control

## Project Overview

Hand Gesture Volume Control is a Python-based computer vision project that allows users to control their Windows system volume using hand gestures.

The project uses a webcam to detect hand movements and track finger positions. By measuring the distance between the thumb and index finger, the system adjusts the actual Windows system volume in real time.

## Features

- Real-time hand detection using a webcam.
- Hand landmark detection and tracking.
- Tracks thumb and index finger positions.
- Calculates the distance between two fingers.
- Controls actual Windows system volume using hand gestures.
- Displays the volume level and FPS on the screen.

## Technologies Used

- Python
- OpenCV
- MediaPipe
- NumPy
- Pycaw

## How It Works

1. The webcam captures live video.
2. OpenCV processes the video frames.
3. MediaPipe detects the hand and identifies its landmarks.
4. The positions of the thumb and index finger are tracked.
5. The distance between the two fingers is calculated.
6. The distance is mapped to a volume range.
7. Pycaw adjusts the actual Windows system volume based on the finger distance.

## Screenshots

### 1. Hand Detection and Tracking

![Hand Detection](screenshots/hand-detection.png)

### 2. Volume Control at 100%

![Volume at 100%](screenshots/volume-100.png)

### 3. Volume Control at 0%

![Volume at 0%](screenshots/volume-0.png)

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Shravya330/hand-gesture-volume-control.git
```

### 2. Navigate to the Project Folder

```bash
cd hand-gesture-volume-control
```

### 3. Install Required Libraries

```bash
pip install opencv-python mediapipe numpy pycaw
```

### 4. Run the Project

```bash
python main.py
```


## Credits

This project was developed as a learning project with reference to tutorials by [Murtaza's Workshop – Robotics and AI](https://www.youtube.com/@murtazasworkshop).
