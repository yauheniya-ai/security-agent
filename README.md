# Real-Time Drone Detection and Tracking

Automated drone monitoring system using YOLOv8 and custom datasets to detect and track drones in real-time with intelligent alerts for security applications.

<div align="center">
  <img src="videos_grid_5s.gif" alt="Real-time drone detection and tracking across multiple camera feeds" />
  <br>
  <em>Multi-camera drone detection and tracking visualization</em>
</div>

## Features

- Real-time drone detection using YOLOv8
- Custom dataset training with 4,950 labeled drone images
- Multi-drone tracking capabilities
- Video grid visualization for security monitoring
- GPU acceleration support (CUDA/MPS)
- Automated alert system integration

## Requirements

```bash
pip install opencv-python numpy pandas matplotlib imageio ultralytics
```

## Dataset

Uses [Roboflow drone detection dataset](https://universe.roboflow.com/uav-i6z6x/uav-detection-zlcin/) with 4,950 images:
- 3,958 training images
- Normalized bounding box annotations
- Multi-drone scenarios included
- YOLOv8 format export

## Quick Start

1. Download dataset from Roboflow in YOLOv8 format
2. Place `data.yaml` in project root
3. Train the model:

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
results = model.train(
    data="data.yaml",
    epochs=80,
    imgsz=120,
    batch=16,
    device="mps"  # or "cuda" or "cpu"
)
```

4. Run detection on videos:

```python
model = YOLO("runs/detect/train/weights/best.pt")
results = model.predict(source="video.mp4", save=True)
```

## Performance

- Precision: 0.87
- Recall: 0.81
- mAP@0.5: 0.86
- Training time: ~5.2 hours (MacBook M1)

<div align="center">
  <img src="training_metrics.png" alt="Training metrics" />
  <br>
  <em>Training metrics</em>
</div>

## Applications

- Security perimeter monitoring
- Restricted airspace surveillance
- Automated threat detection
- Real-time alert systems

## License

Dataset: CC BY 4.0