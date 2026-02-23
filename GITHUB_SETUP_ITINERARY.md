# GitHub Repository Setup Itinerary

## Repository Name Suggestion

`solarseg` or `solar-pv-validation`

---

## Step-by-Step Checklist

### Phase 1: Repository Structure ✅ (Ready Now)

- [ ] Create new GitHub repository
- [ ] Initialize with this README
- [ ] Set up .gitignore (already exists)
- [ ] Add LICENSE file (MIT recommended)

### Phase 2: Core Code (Need to Prepare)

#### 2.1 Pipeline Code (`core/src/`)

- [x] `detection/yolo.py` - YOLO model wrapper
- [x] `geo/metrics.py` - Geospatial calculations
- [x] `data/imagery.py` - Google Maps API integration
- [x] `efficiency/` - Power density interpolation
- [x] `validation/` - Quality assessment logic
- [x] `cli.py` - Command-line interface

**Action needed:** Review and clean up any hardcoded paths or API keys

#### 2.2 Streamlit Demo (`streamlit_demo/`)

- [x] `app.py` - Main web application
- [ ] Remove any sensitive credentials
- [ ] Add `.env.example` file

#### 2.3 Training Notebooks

- [ ] `train_yolov11_seg.ipynb` - Clean version for Colab
- [ ] `train_curriculum.ipynb` - If relevant
- [ ] Remove output cells / large outputs
- [ ] Add markdown documentation cells

### Phase 3: Data & Models (What to Include/Exclude)

#### Include:

- [ ] `data/solar_data.csv` - Site metadata (if not sensitive)
- [ ] `configs/` - Configuration YAML files
- [ ] Sample images (5-10 examples only)

#### Exclude (add to .gitignore):

- [ ] `data/images/` - Full training images (420 images, too large)
- [ ] `data/labels/` - Training labels
- [ ] `models/best.pt` - Trained model weights (host separately)
- [ ] `.env`, `.api_key` - Credentials
- [ ] `efficiency_model/*.npz` - Large grid files

#### Host Separately:

- [ ] **Model weights** → Hugging Face Hub or Google Drive (provide download link)
- [ ] **Training dataset** → Zenodo or Google Drive
- [ ] **Efficiency grid** → Google Drive (with download script)

### Phase 4: Documentation

#### 4.1 README.md Sections

- [x] Project overview
- [x] Features
- [x] Installation
- [x] Quick start
- [x] Architecture diagram
- [ ] Results summary
- [ ] Citation

#### 4.2 Additional Docs

- [ ] `docs/DATA_SOURCES.md` - Where to get external datasets
- [ ] `docs/TRAINING.md` - How to train the model
- [ ] `docs/API_SETUP.md` - Google Maps API configuration
- [ ] `CONTRIBUTING.md` - (optional)

### Phase 5: External Data Sources Documentation

Create `docs/DATA_SOURCES.md` with:

| Dataset            | Source   | URL                                    | Size         | Notes            |
| ------------------ | -------- | -------------------------------------- | ------------ | ---------------- |
| BDAPPV             | Zenodo   | https://doi.org/10.5281/zenodo.7358126 | ~46K images  | France, rooftop  |
| Jiang et al.       | Zenodo   | https://doi.org/10.5281/zenodo.5171712 | 3,716 images | China, multi-res |
| Clark & Pacifici   | Paper    | Contact authors                        | ~5K images   | Maxar VHR        |
| Global Solar Atlas | SolarGIS | https://globalsolaratlas.info          | Grid data    | Power density    |

### Phase 6: Reproducibility Scripts

Create helper scripts:

- [ ] `scripts/download_datasets.py` - Automate dataset downloads
- [ ] `scripts/download_model.py` - Download trained weights
- [ ] `scripts/setup_env.sh` - Environment setup

### Phase 7: Google Colab Integration

- [ ] Add "Open in Colab" badges to notebooks
- [ ] Create `notebooks/` folder with clean versions
- [ ] Include Colab-specific setup cells (mount Drive, install deps)

---

## Files to Create/Clean Before Publishing

### Must Create:

1. `LICENSE` (MIT)
2. `.env.example` (template without secrets)
3. `docs/DATA_SOURCES.md`
4. `docs/TRAINING.md`
5. `docs/API_SETUP.md`

### Must Clean:

1. Remove API keys from all files
2. Remove hardcoded local paths
3. Clear notebook outputs
4. Remove personal email addresses

### Must Decide:

1. Make repo public or private?
2. Include thesis PDF?
3. Release model weights publicly?

---

## Recommended Folder Structure for GitHub

```
solarseg/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── pyproject.toml
├── requirements.txt
│
├── src/                      # Core pipeline
│   ├── __init__.py
│   ├── cli.py
│   ├── detection/
│   ├── geo/
│   ├── data/
│   ├── efficiency/
│   └── validation/
│
├── notebooks/                # Colab notebooks
│   ├── train_yolov11_seg.ipynb
│   ├── inference_demo.ipynb
│   └── evaluation.ipynb
│
├── streamlit_demo/           # Web app
│   ├── app.py
│   └── requirements.txt
│
├── configs/                  # Configuration files
│   └── demo.yaml
│
├── docs/                     # Documentation
│   ├── DATA_SOURCES.md
│   ├── TRAINING.md
│   └── API_SETUP.md
│
├── scripts/                  # Helper scripts
│   ├── download_datasets.py
│   └── download_model.py
│
├── examples/                 # Sample data
│   └── sample_sites.csv
│
└── tests/                    # Unit tests
    └── test_pipeline.py
```

---

## Quick Actions for Today

1. **Create GitHub repo** (empty, with README)
2. **Review sensitive files** - search for API keys, passwords
3. **Clean one notebook** - remove outputs, add docs
4. **Draft DATA_SOURCES.md** - document where you got data

---

## Model & Data Hosting Options

### Model Weights (~100MB):

- **Hugging Face Hub** (recommended, free, versioned)
- Google Drive (simple but manual)
- GitHub Releases (if <100MB)

### Training Dataset (~2GB):

- **Zenodo** (recommended for academic, DOI, free)
- Google Drive
- Figshare

### Efficiency Grid (~50MB):

- Include in repo OR
- Google Drive with download script
