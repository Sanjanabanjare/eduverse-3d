# EduVerse 3D — OpenCV Vision Service

## Overview

The OpenCV Vision Service powers the EduVerse 3D Vision Lab through real-time computer vision and webcam-based interactions.

Built with Python, OpenCV, and MediaPipe, it supports fingertip tracking, hand gesture recognition, live sketch filters, color analysis, and face and gaze detection.

The service processes webcam frames locally for privacy-focused learning experiences.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Vision service backend |
| OpenCV | Image processing and object detection |
| MediaPipe | Hand landmark detection |
| HTTP API | Communication with EduVerse |
| JavaScript | Browser-based vision interactions |

---

## Key Features

- Real-time fingertip tracking
- Hand tracking with 21 landmarks
- Gesture recognition
- Webcam-based digital drawing
- Live sketch filters
- Color detection and analysis
- Face and gaze detection
- High-contrast board scanning
- Interactive gesture training

---

## Getting Started

### Prerequisites

- Python 3.12 for the MediaPipe environment
- OpenCV
- MediaPipe for advanced hand tracking
- Webcam

### Run the Vision Service

```bash
cd opencv-drawing
python3 server.py
```

The local service runs on port **4174** by default.

---

## MediaPipe Setup

Create an isolated Python environment for advanced hand tracking.

```bash
cd opencv-drawing

python3.12 -m venv .venv-mediapipe

.venv-mediapipe/bin/python -m pip install -r requirements-mediapipe.txt
```

### Setup Notes

- Install only `requirements-mediapipe.txt` in the MediaPipe environment.
- Avoid installing `requirements.txt` alongside it because the OpenCV packages can conflict.
- OpenCV contour tracking provides a fallback when MediaPipe is unavailable.
- Advanced handwriting features require MediaPipe hand landmarks.

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Service status and capabilities |
| GET | `/hands/status` | Hand tracker availability |
| POST | `/hands` | Hand landmarks and gesture detection |
| POST | `/track` | Contour-based fingertip tracking |
| POST | `/perceive` | Face, eye, and person detection |
| POST | `/stylize` | Live sketch filters |
| POST | `/analyze` | Color analysis |
| POST | `/scan` | High-contrast board processing |
| POST | `/learn` | Collect gesture training samples |
| POST | `/classify` | Classify gestures |
| POST | `/reset` | Reset gesture training data |

### Sketch Modes

The stylization endpoint supports

- `classic`
- `tutorial`

---

## Project Structure

```text
opencv-drawing/
├── server.py
├── hands.py
├── gestures.py
├── requirements.txt
├── requirements-mediapipe.txt
├── test_gestures.py
├── test_security.py
├── check-parity.py
└── README.md
```

---

## Testing

Run the gesture tests using

```bash
python3 test_gestures.py
```

Run the service security tests using

```bash
python3 test_security.py
```

---

## Privacy & Security

The vision service is designed for local processing.

- Webcam frames are processed by the local vision service.
- Localhost origins are restricted.
- Hand tracking operates without identity recognition.
- Camera access requires browser permission.

---

## EduVerse Integration

The Node.js backend can automatically start the local vision service when the MediaPipe environment is available.

The service supports educational experiences such as digital drawing, gesture-controlled interactions, and computer vision experiments.

---

## Third-Party Acknowledgements

Third-party code remains subject to its original license terms.

See the project's `LICENSES/` directory for applicable notices.

---

**EduVerse 3D — Learning Without Boundaries**
