# Data Sources

This document describes how to obtain the datasets used in this project.

## Pre-training Datasets

### 1. BDAPPV (Base de Données des Applications Photovoltaïques)

**Source**: Kasmi et al. (2023) - "A crowdsourced dataset of aerial images with annotated solar photovoltaic arrays and installation metadata"

| Property   | Value                                |
| ---------- | ------------------------------------ |
| Images     | ~46,000 (28,807 Google + 17,325 IGN) |
| Region     | France                               |
| Type       | Residential rooftop                  |
| Resolution | 0.1-0.5 m/px                         |
| Annotation | Polygon segmentation masks           |

**Download**:

```bash
# Zenodo DOI: 10.5281/zenodo.7358126
wget https://zenodo.org/records/7358126/files/bdappv.zip
```

**Citation**:

```bibtex
@article{kasmi2023bdappv,
  title={A crowdsourced dataset of aerial images with annotated solar photovoltaic arrays and installation metadata},
  author={Kasmi, Gabriel and Dubus, Laurent and Blanc, Philippe and Saint-Drenan, Yves-Marie},
  journal={Scientific Data},
  volume={10},
  pages={59},
  year={2023},
  doi={10.1038/s41597-023-01951-4}
}
```

---

### 2. Jiang et al. Multi-Resolution Dataset

**Source**: Jiang et al. (2021) - "Multi-resolution dataset for photovoltaic panel segmentation from satellite and aerial imagery"

| Property   | Value                                       |
| ---------- | ------------------------------------------- |
| Images     | 3,716                                       |
| Region     | Jiangsu Province, China                     |
| Type       | Mixed (utility, ground, rooftop)            |
| Resolution | 0.1m (UAV), 0.3m (aerial), 0.8m (satellite) |
| Annotation | Polygon segmentation masks                  |

**Download**:

```bash
# Zenodo DOI: 10.5281/zenodo.5171712
wget https://zenodo.org/records/5171712/files/PV_dataset.zip
```

**Citation**:

```bibtex
@article{jiang2021multiresolution,
  title={Multi-resolution dataset for photovoltaic panel segmentation from satellite and aerial imagery},
  author={Jiang, Hou and Yao, Ling and Lu, Ning and Qin, Jun and Liu, Tang and Liu, Yujun and Zhou, Chenghu},
  journal={Earth System Science Data},
  volume={13},
  pages={5389--5401},
  year={2021},
  doi={10.5194/essd-13-5389-2021}
}
```

---

### 3. Clark & Pacifici VHR Satellite Dataset

**Source**: Clark & Pacifici (2023) - "Very high resolution satellite imagery for solar PV detection"

| Property   | Value                            |
| ---------- | -------------------------------- |
| Images     | ~5,000                           |
| Region     | Global                           |
| Type       | Utility-scale                    |
| Resolution | 0.3-0.5 m/px (Maxar WorldView-3) |
| Annotation | Polygon segmentation masks       |

**Download**: Contact authors (not publicly available)

**Citation**:

```bibtex
@article{clark2023vhr,
  title={...},
  author={Clark, ... and Pacifici, ...},
  journal={Remote Sensing of Environment},
  year={2023},
  doi={10.1016/j.rse.2023.113799}
}
```

---

## Fine-tuning Dataset

### Powertrust I-REC Sites

| Property   | Value                                  |
| ---------- | -------------------------------------- |
| Sites      | 224                                    |
| Images     | 420                                    |
| Region     | India, Vietnam, Nigeria, Ghana         |
| Type       | Commercial/Industrial                  |
| Resolution | Adaptive (Google Maps zoom 18-21)      |
| Annotation | Manual polygon annotation via Roboflow |

**Note**: This dataset was created specifically for this thesis and is not publicly available due to commercial sensitivity.

---

## Evaluation Dataset

| Property       | Value          |
| -------------- | -------------- |
| Sites          | 375            |
| Countries      | 14             |
| Capacity Range | 30 - 2,000 kWp |
| Quality Sites  | 301 (80.3%)    |

**Note**: Evaluation data provided by Powertrust under confidentiality agreement.

---

## Auxiliary Data

### Global Solar Atlas - PV Power Potential

**Source**: SolarGIS / World Bank

| Property   | Value                          |
| ---------- | ------------------------------ |
| Coverage   | Global                         |
| Resolution | ~1 km grid                     |
| Data       | PVOUT (kWh/kWp/year), GHI, DNI |

**Download**:

```bash
# Download from Global Solar Atlas
# https://globalsolaratlas.info/download
# Select: "PVOUT - Photovoltaic power potential"
```

**Processing**: The raw PVOUT data is converted to power density (kWp/m²) using:

```
power_density = typical_efficiency × performance_ratio / PVOUT_factor
```

---

## Dataset Preparation

### Converting to YOLO Format

All datasets must be converted to YOLO segmentation format:

```
dataset/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
└── data.yaml
```

Label format (`.txt` files):

```
<class_id> <x1> <y1> <x2> <y2> ... <xn> <yn>
```

Where coordinates are normalized (0-1) polygon vertices.

### data.yaml Example

```yaml
path: /path/to/dataset
train: images/train
val: images/val
test: images/test

names:
  0: solar_panel
```

---

## Download Script

Use the provided script to download public datasets:

```bash
python scripts/download_datasets.py --dataset bdappv
python scripts/download_datasets.py --dataset jiang
python scripts/download_datasets.py --all
```

---

## Data Licenses

| Dataset            | License         |
| ------------------ | --------------- |
| BDAPPV             | CC BY 4.0       |
| Jiang et al.       | CC BY 4.0       |
| Clark & Pacifici   | Contact authors |
| Global Solar Atlas | CC BY 4.0       |
