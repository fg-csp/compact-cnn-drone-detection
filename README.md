# Dataset for training compact CNNs for AI-based drone detection

This repository contains a dataset and supporting materials for training compact convolutional neural networks (CNNs) for FPV drone signal detection.

The goal is to distinguish between:
- **Signal** → FPV drone video transmitter (VTX)
- **Other** → background RF noise or non-drone signals

---

## Overview

The dataset was generated from real RF captures using GNU Radio, focusing on emissions from FPV drone video transmitters (VTX).

To improve model robustness, the dataset was augmented and expanded to ~40,000 samples.

---

##  Dataset (dataset_vtx_20260503)

### Source
- Captured using GNU Radio with sample rate 1MSps
- Contains RF-derived data representing:
  - FPV drone VTX signals
  - Non-drone/background signals

### Classes
- `signal` → FPV drone transmissions  
- `other` → noise / unrelated RF signals  

### Size
- ~40,000 samples total (after augmentation)

### Split
- **80%** → Training  
- **10%** → Validation  
- **10%** → Test  

### Format
Each sample represents a processed RF frame derived from the original signal stream rasterized in a 256x256 pixel format.

> ⚠️ Note: No further preprocessing steps needed.

---

##  Models (models)

### Trained models
Each folder contains a trained model (model.onnx).

### Additional files
- **benchmark_report.txt** → Benchmark report for the model. Additionally it contains the model architecture.
- **training_summery.txt** → Summery of the training process.

---

## Citation

If you use this dataset in your work, please reference it.

## License

Creative Commons Zero v1.0 Universal