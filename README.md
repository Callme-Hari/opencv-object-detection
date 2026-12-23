# OpenCV Object Detection & Measurement

Real-time object detection with YOLOv8 + OpenCV, with bounding-box size estimation and structured logging to CSV.

> Based on my final-year project work (YOLOv8, ~90% accuracy, ~30 FPS on test setup). This repo contains a clean, runnable sample implementation — no company data, bring your own images/video/model weights.

## Features
- Detect objects in image, video, or webcam stream
- Draw labelled bounding boxes with confidence scores
- Estimate object width/height in pixels (calibrate with a reference object for cm)
- Log every detection to `detections.csv` for later analysis

## Quick start
```bash
pip install -r requirements.txt
python detect.py --source sample.jpg
python detect.py --source 0          # webcam
python detect.py --source video.mp4 --conf 0.5
```
Weights (`yolov8n.pt`) download automatically via Ultralytics on first run.

## Structure
```
detect.py          # CLI entry point
measure.py         # pixel -> real-world size helper
requirements.txt
```

## Skills demonstrated
Python, OpenCV, YOLOv8, computer vision, structured logging, data retrieval.

## Author
Harish Kumar S — [LinkedIn](https://www.linkedin.com/in/hari5h-kumar-s) · [Portfolio](https://hari5h.neocities.org/PORTFOLIO/)
