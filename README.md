# Ammar Bassam Saleh

I build computer vision applications and Python APIs. I'm a final-year Computer Engineering student at Bartın University in Türkiye, open to junior computer vision and Python backend roles in Saudi Arabia and Qatar.

[Connect on LinkedIn](https://www.linkedin.com/in/ammarsaleh11)

## Selected projects

### [VisionOps AI](https://github.com/8b3l/VisionOps-AI)

I use YOLO11 and ByteTrack to track people in a live camera feed, count crossings in each direction, and log an alert when someone stays in a zone for three seconds.

To avoid counting a shaky bounding box as a crossing, I added a margin on both sides of the line. Tests cover jitter, tracking gaps, and two people crossing in opposite directions.

[Live tracking pipeline](https://github.com/8b3l/VisionOps-AI/blob/main/src/yolo_zones.py) · [Counting logic](https://github.com/8b3l/VisionOps-AI/blob/main/src/crossing.py) · [Crossing tests](https://github.com/8b3l/VisionOps-AI/blob/main/tests/test_crossing.py)

### [Deepfake Detection](https://github.com/8b3l/Deepfake-Detection)

I extended a desktop video analysis app with a FastAPI endpoint and packaged it with Docker. Both interfaces use the same TensorFlow inference pipeline. The model produces a preliminary score that still needs independent validation.

Regression tests cover empty videos and missing model files. They also check that renaming a video leaves its score unchanged.

[API implementation](https://github.com/8b3l/Deepfake-Detection/blob/main/api.py) · [Regression tests](https://github.com/8b3l/Deepfake-Detection/blob/main/tests/test_detector.py) · [Docker setup](https://github.com/8b3l/Deepfake-Detection#quick-start-with-docker)

## Tools I use

- **Computer vision and ML** — OpenCV, NumPy, YOLO11, ByteTrack, TensorFlow, Keras
- **Backend and testing** — Python, FastAPI, Docker, GitHub Actions, pytest, unittest
