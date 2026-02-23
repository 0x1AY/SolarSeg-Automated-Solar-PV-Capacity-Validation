# Training Guide

This guide explains how to train the YOLOv11-seg model for solar panel segmentation.

## Prerequisites

- Python 3.10+
- NVIDIA GPU with CUDA support (recommended: A100, V100, or T4)
- ~50GB disk space for datasets
- Google Colab Pro (recommended) or local GPU

## Quick Start (Google Colab)

1. Open the training notebook in Colab:
   [![Open In Colab](https://colab.research.google.com/assets/colab-open-badge.svg)](https://colab.research.google.com/github/0x1AY/SolarSeg-Automated-Solar-PV-Capacity-Validation/blob/main/notebooks/train_yolov11_seg.ipynb)

2. Connect to a GPU runtime (T4 or A100)

3. Run all cells

## Training Pipeline Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    STAGE 1: PRE-TRAINING                    │
├─────────────────────────────────────────────────────────────┤
│  Dataset: ~55,000 images (BDAPPV + Jiang + Clark&Pacifici)  │
│  Epochs: 300                                                 │
│  Starting weights: COCO-pretrained yolo11m-seg.pt           │
│  Output: pretrained_solar.pt                                │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    STAGE 2: FINE-TUNING                     │
├─────────────────────────────────────────────────────────────┤
│  Dataset: 420 images from 224 target sites                  │
│  Epochs: 100                                                 │
│  Starting weights: pretrained_solar.pt                      │
│  Output: best.pt (final model)                              │
└─────────────────────────────────────────────────────────────┘
```

## Step-by-Step Instructions

### 1. Prepare the Pre-training Dataset

Download and organize the public datasets:

```bash
# Download datasets
python scripts/download_datasets.py --all

# Convert to YOLO format and consolidate
python scripts/prepare_pretraining_data.py \
    --bdappv data/bdappv \
    --jiang data/jiang \
    --clark data/clark \
    --output data/pretraining
```

Expected structure:

```
data/pretraining/
├── images/
│   ├── train/    # ~44,000 images
│   ├── val/      # ~5,500 images
│   └── test/     # ~5,500 images
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
└── data.yaml
```

### 2. Pre-training (Stage 1)

```python
from ultralytics import YOLO

# Load COCO-pretrained model
model = YOLO('yolo11m-seg.pt')

# Train on combined dataset
results = model.train(
    data='data/pretraining/data.yaml',
    epochs=300,
    imgsz=640,
    batch=16,
    device='cuda',

    # Optimizer settings
    optimizer='AdamW',
    lr0=0.001,
    lrf=0.0001,
    weight_decay=0.0005,
    warmup_epochs=3,

    # Augmentation
    mosaic=1.0,
    flipud=0.0,
    fliplr=0.5,
    hsv_h=0.015,
    hsv_s=0.7,
    hsv_v=0.4,
    scale=0.5,
    translate=0.1,

    # Early stopping
    patience=50,

    # Save settings
    project='runs/pretrain',
    name='solar_pretrain'
)
```

**Expected time**: ~24 hours on A100

### 3. Prepare Fine-tuning Dataset

```bash
# Your annotated sites (from Roboflow export)
# Should already be in YOLO format
data/finetuning/
├── images/
│   ├── train/    # ~336 images (80%)
│   ├── val/      # ~42 images (10%)
│   └── test/     # ~42 images (10%)
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
└── data.yaml
```

### 4. Fine-tuning (Stage 2)

```python
from ultralytics import YOLO

# Load pre-trained model
model = YOLO('runs/pretrain/solar_pretrain/weights/best.pt')

# Fine-tune on target sites
results = model.train(
    data='data/finetuning/data.yaml',
    epochs=100,
    imgsz=640,
    batch=16,
    device='cuda',

    # Lower learning rate for fine-tuning
    optimizer='AdamW',
    lr0=0.001,
    lrf=0.00001,
    weight_decay=0.0005,

    # Same augmentation
    mosaic=1.0,
    flipud=0.0,
    fliplr=0.5,
    hsv_h=0.015,
    hsv_s=0.7,
    hsv_v=0.4,
    scale=0.5,
    translate=0.1,

    # Early stopping
    patience=20,

    # Save settings
    project='runs/finetune',
    name='solar_finetune'
)
```

**Expected time**: ~2 hours on A100

### 5. Evaluate the Model

```python
from ultralytics import YOLO

# Load fine-tuned model
model = YOLO('runs/finetune/solar_finetune/weights/best.pt')

# Evaluate on test set
metrics = model.val(data='data/finetuning/data.yaml')

print(f"mAP@0.50: {metrics.seg.map50:.3f}")
print(f"mAP@0.50-0.95: {metrics.seg.map:.3f}")
print(f"Precision: {metrics.seg.p[0]:.3f}")
print(f"Recall: {metrics.seg.r[0]:.3f}")
```

**Expected results**:

- mAP@0.50: ~0.79
- Precision: ~0.85
- Recall: ~0.75

## Training Configuration Reference

### Hyperparameters

| Parameter    | Pre-training | Fine-tuning |
| ------------ | ------------ | ----------- |
| Epochs       | 300          | 100         |
| Batch size   | 16           | 16          |
| Image size   | 640×640      | 640×640     |
| Initial LR   | 0.001        | 0.001       |
| Final LR     | 0.0001       | 0.00001     |
| Weight decay | 0.0005       | 0.0005      |
| Optimizer    | AdamW        | AdamW       |
| Patience     | 50           | 20          |

### Data Augmentation

| Augmentation    | Value | Description                        |
| --------------- | ----- | ---------------------------------- |
| Mosaic          | 1.0   | 4-image composition                |
| Horizontal flip | 0.5   | 50% probability                    |
| Vertical flip   | 0.0   | Disabled (panels have orientation) |
| HSV hue         | 0.015 | ±1.5%                              |
| HSV saturation  | 0.7   | ±70%                               |
| HSV value       | 0.4   | ±40%                               |
| Scale           | 0.5   | 50-150%                            |
| Translation     | 0.1   | ±10%                               |

## Hardware Requirements

| Stage        | GPU  | VRAM | Time |
| ------------ | ---- | ---- | ---- |
| Pre-training | A100 | 40GB | ~24h |
| Pre-training | V100 | 32GB | ~36h |
| Pre-training | T4   | 16GB | ~72h |
| Fine-tuning  | A100 | 40GB | ~2h  |
| Fine-tuning  | T4   | 16GB | ~4h  |

## Google Colab Tips

### Mount Google Drive (for data persistence)

```python
from google.colab import drive
drive.mount('/content/drive')

# Copy dataset from Drive to local (faster training)
!cp -r /content/drive/MyDrive/solar_data /content/data
```

### Check GPU

```python
import torch
print(f"GPU: {torch.cuda.get_device_name(0)}")
print(f"VRAM: {torch.cuda.get_device_properties(0).total_memory / 1e9:.1f} GB")
```

### Save checkpoints to Drive

```python
# After training
!cp -r runs/finetune/solar_finetune /content/drive/MyDrive/solar_models/
```

## Troubleshooting

### Out of Memory

- Reduce batch size: `batch=8` or `batch=4`
- Use gradient accumulation: `accumulate=2`
- Enable mixed precision: `amp=True`

### Slow Training

- Ensure data is on local disk, not Drive
- Use larger batch size if VRAM allows
- Check that GPU is being used: `device='cuda'`

### Poor Results

- Ensure annotations are correct (visualize samples)
- Check class imbalance
- Try longer training with more patience
- Verify data augmentation is appropriate

## Model Export

Export for deployment:

```python
from ultralytics import YOLO

model = YOLO('runs/finetune/solar_finetune/weights/best.pt')

# Export to ONNX
model.export(format='onnx', imgsz=640)

# Export to TensorRT (for NVIDIA deployment)
model.export(format='engine', imgsz=640)
```
