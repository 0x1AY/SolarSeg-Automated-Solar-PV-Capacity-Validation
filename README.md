# SolarSeg: Automated Solar PV Capacity Validation

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Open In Colab](https://colab.research.google.com/assets/colab-open-badge.svg)](https://colab.research.google.com/github/0x1AY/SolarSeg-Automated-Solar-PV-Capacity-Validation/blob/main/notebooks/train_yolov11_seg.ipynb)

A geospatial validation system for solar PV installations using deep learning segmentation. Estimates site capacity from satellite imagery for I-REC (International Renewable Energy Certificate) pre-certification checks.

![Pipeline Overview](docs/assets/pipeline_overview.png)

## 🎯 Key Results

| Metric                                | Value                                 |
| ------------------------------------- | ------------------------------------- |
| Mean Absolute Percentage Error (MAPE) | **9.50%**                             |
| Coefficient of Determination (R²)     | **0.963**                             |
| Mean Intersection over Union (IoU)    | **0.814**                             |
| Acceptance Rate (within ±20% error)   | **80.3%**                             |
| Sites Evaluated                       | 301 quality sites across 14 countries |

## ✨ Features

- **Automated Panel Detection**: YOLOv11-seg model fine-tuned on ~55,000 images
- **Accurate Capacity Estimation**: 9.5% average error across diverse installations
- **Global Coverage**: Validated on sites in India, Vietnam, Nigeria, Ghana, and more
- **Adaptive Resolution**: Automatic zoom level selection (18-21) based on site size
- **Location-Aware Efficiency**: Power density interpolation from Global Solar Atlas
- **Confidence Scoring**: 4-factor model for prediction reliability assessment
- **Web Demo**: Interactive Streamlit application for single-site validation

## 🚀 Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/0x1AY/SolarSeg-Automated-Solar-PV-Capacity-Validation.git
cd SolarSeg-Automated-Solar-PV-Capacity-Validation

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -e .
```

### Download Model Weights

```bash
# Option 1: Using the download script
python scripts/download_model.py

# Option 2: Manual download from Hugging Face
# Download from: https://huggingface.co/0x1AY/solarseg/resolve/main/best.pt
# Place in: models/best.pt
```

### Set Up API Key

```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your Google Maps Static API key
# GOOGLE_MAPS_API_KEY=your_api_key_here
```

### Run Validation

```bash
# Validate a single site
python -m src.cli validate-site --lat 12.9716 --lon 77.5946 --capacity 150

# Run the Streamlit demo
cd streamlit_demo
streamlit run app.py
```

## 📁 Project Structure

```
solarseg/
├── src/                      # Core pipeline
│   ├── detection/            # YOLOv11 wrapper
│   ├── geo/                  # Geospatial calculations
│   ├── data/                 # Satellite image fetching
│   ├── efficiency/           # Power density interpolation
│   └── validation/           # Quality assessment
├── notebooks/                # Training & evaluation notebooks
├── streamlit_demo/           # Web application
├── configs/                  # Configuration files
├── docs/                     # Documentation
└── scripts/                  # Helper scripts
```

## 🔧 Pipeline Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  Site Input     │───▶│  Image Fetch     │───▶│  YOLO Detection │
│  (lat, lon, kWp)│    │  (Google Maps)   │    │  (Segmentation) │
└─────────────────┘    └──────────────────┘    └────────┬────────┘
                                                        │
┌─────────────────┐    ┌──────────────────┐    ┌────────▼────────┐
│  Validation     │◀───│  Capacity Est.   │◀───│  Area Calc.     │
│  (Accept/Reject)│    │  (Area × Density)│    │  (UTM Projection)│
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## 📊 Training Data

The model was pre-trained on ~55,000 images from public datasets:

| Dataset          | Images  | Region | Source                                             |
| ---------------- | ------- | ------ | -------------------------------------------------- |
| BDAPPV           | ~46,000 | France | [Zenodo](https://doi.org/10.5281/zenodo.7358126)   |
| Jiang et al.     | 3,716   | China  | [Zenodo](https://doi.org/10.5281/zenodo.5171712)   |
| Clark & Pacifici | ~5,000  | Global | [Paper](https://doi.org/10.1016/j.rse.2023.113799) |

Fine-tuned on 420 images from 224 sites in target deployment regions.

## 🌍 Evaluation Dataset

- **375 sites** with ground truth capacity
- **14 countries**: India, Vietnam, Nigeria, Ghana, Indonesia, Guatemala, Brazil, Nepal, Cambodia, Malaysia, Philippines, Thailand, Uganda, Algeria
- **Capacity range**: 30 kWp to 2,000 kWp
- **Installation types**: Rooftop, ground-mounted, industrial

## 📈 Performance by Category

| Size Category         | Sites | MAPE  | IoU   |
| --------------------- | ----- | ----- | ----- |
| Micro (<100 kWp)      | 30    | 13.7% | 0.709 |
| Small (100-500 kWp)   | 212   | 8.9%  | 0.837 |
| Medium (500-1000 kWp) | 49    | 8.7%  | 0.802 |
| Large (1-2 MW)        | 10    | 12.9% | 0.701 |

## 🔬 Methodology

1. **Image Acquisition**: Fetch satellite tiles from Google Maps Static API at adaptive zoom levels
2. **Panel Detection**: YOLOv11m-seg instance segmentation (22M parameters)
3. **Area Calculation**: Convert mask to polygon, project to UTM, compute area in m²
4. **Power Density**: Interpolate from Global Solar Atlas grid (location-specific kWp/m²)
5. **Capacity Estimation**: `Capacity (kWp) = Area (m²) × Power Density (kWp/m²)`
6. **Validation**: Compare estimated vs. reported capacity

## 🖥️ Web Demo

Launch the interactive Streamlit demo:

```bash
cd streamlit_demo
streamlit run app.py
```

Features:

- Single-site validation with map visualization
- Segmentation mask overlay
- Confidence score breakdown
- Accept/Reject recommendation

## 📓 Notebooks

| Notebook                  | Description             | Colab                                                                                                                                                                                                                         |
| ------------------------- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `train_yolov11_seg.ipynb` | Model training pipeline | [![Open In Colab](https://colab.research.google.com/assets/colab-open-badge.svg)](https://colab.research.google.com/github/0x1AY/SolarSeg-Automated-Solar-PV-Capacity-Validation/blob/main/notebooks/train_yolov11_seg.ipynb) |
| `evaluation.ipynb`        | Performance evaluation  | [![Open In Colab](https://colab.research.google.com/assets/colab-open-badge.svg)](https://colab.research.google.com/github/0x1AY/SolarSeg-Automated-Solar-PV-Capacity-Validation/blob/main/notebooks/evaluation.ipynb)        |

## 🛠️ Configuration

Edit `configs/demo.yaml`:

```yaml
model:
  weights: models/best.pt
  confidence: 0.37
  device: cuda # or cpu, mps

imagery:
  provider: google
  zoom_range: [18, 21]
  tile_size: 640

validation:
  acceptance_threshold: 0.20 # ±20%
  density_range: [0.12, 0.22] # kWp/m²
```

## 📚 Citation

If you use this code in your research, please cite:

```bibtex
@mastersthesis{yourname2026solarseg,
  title={Automated Solar PV Capacity Validation Using Deep Learning Segmentation},
  author={Your Name},
  school={Your University},
  year={2026}
}
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Powertrust** for providing the I-REC site dataset
- **Global Solar Atlas** for power density data
- **Ultralytics** for the YOLOv11 implementation
- BDAPPV, Jiang et al., and Clark & Pacifici for public training datasets

## 📧 Contact

- **Author**: Your Name
- **Email**: your.email@university.edu
- **Thesis Supervisor**: Supervisor Name

---

_This project was developed as part of an MSc thesis at [Your University], 2026._
