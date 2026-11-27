# D-PD: Depression Detection in Parkinson’s Disease via GASF-Encoded Eye Tracking

> Official code and supplementary materials repository for the paper **"GASF-Encoded Eye Tracking with Parallel Spatial-Channel Attention for Depression Detection in Parkinson’s Disease"**, submitted to *IEEE Transactions on Affective Computing*.

This repository contains the core implementation code, clinical scale documents, subject evaluation data, full peer-review supplementary materials, and raw eye-tracking experimental data of our study. The paper proposes a non-invasive depression detection framework for Parkinson’s disease (PD) patients using remote eye-tracking and deep learning.

---

## 📢 Update Notice
**[Latest Update: November 2026]**  
We have added **new eye-tracking experimental data** to this repository to support full experimental reproducibility and respond to peer review comments. The newly added content includes:
1.  Preprocessed 6-dimensional gaze time-series data for all 197 valid GASF samples
2.  Sample-level eye movement feature statistics corresponding to each emotional elicitation segment
3.  Raw eye-tracking indicator summaries grouped by depression/non-depression cohorts
4.  Patient-level aggregated eye-tracking feature data for supplementary validation

All newly added data are anonymized and fully consistent with the experimental results reported in the paper.

---

## Overview
Depression is a common comorbidity in PD patients, but accurate detection is challenging due to symptom overlap and limited accessibility of traditional diagnostic methods. In this work:
- We construct a PD eye-tracking dataset of 65 inpatients using remote OpenFace 2.0 recording.
- We design a Gramian Angular Summation Field (GASF) based time-series encoding scheme to convert 6-dimensional gaze signals into 2D image representations, preserving temporal correlation structures.
- We propose a Parallel Spatial and Channel Attention (PSCA) mechanism adapted from SRU/CRU modules, which adopts a parallel additive fusion strategy optimized for GASF-encoded data.
- Patient-level grouped 5-fold cross-validation shows our method achieves 71.8% image-level accuracy and 73.8% patient-level accuracy, outperforming traditional machine learning and baseline deep learning models.

---

## Repository Contents
| File Name | Description |
| :--- | :--- |
| `D-PD master.zip` | Compressed package of the full core implementation code (PyTorch) |
| `eye_tracking_data.zip` | **Newly added** Preprocessed eye-tracking experimental data (6-dimensional time-series segments) |
| `Depression evaluation.xlsx` | Anonymized depression evaluation summary data for all enrolled subjects |
| `HAMD-23.docx` | Standard 23-item Hamilton Depression Rating Scale document |
| `appendix.docx` | Full supplementary materials document responding to peer review comments |
| `data.png` | Visualization of dataset structure and naming format |
| `README.md` | Repository overview and usage instructions |

---

## Dataset
### Data Collection
- **Subjects**: 65 hospitalized PD patients (32 males, 33 females; age 56–78, mean = 66.4 ± 5.3) recruited from Qinhuangdao First Hospital
- **Group distribution**: 36 non-depressed patients, 29 depressed patients
- **Recording tool**: OpenFace 2.0 (remote camera-based, no wearable devices)
- **Task**: 4 expert-designed emotional elicitation questions
- **Data modality**: 6-dimensional gaze direction in world coordinates (3 for position, 3 for orientation)

### Newly Added Eye-Tracking Experimental Data Details
The newly added eye-tracking data corresponds to the full experimental dataset used in the paper:
- **Total valid segments**: 197 (90 non-depressed samples, 107 depressed samples)
- **Segment format**: Each segment contains 100 consecutive frames of 6-dimensional gaze features
- **Naming rule**: Consistent with the `p_x_d_y` format (patient ID, PD stage, depression score)
- **Data type**: Anonymized CSV files, which can be directly used for GASF encoding and model training
- **Quality control**: All segments have facial tracking confidence ≥ 90%, with no severe motion blur or occlusion

### Label Definition
- Depression status was determined using the **17-item Hamilton Depression Rating Scale (HDRS-17)** with a cutoff score of ≥ 14, consistent with standard clinical thresholds for PD populations.
- All assessments were independently administered by two board-certified neurologists with >8 years of experience in movement disorders and neuropsychiatry, supported by consensus clinical diagnosis.
- All HDRS evaluations were conducted within 72 hours of the eye-tracking recording.

### Data Naming Format
Data files follow the format `p_x_d_y`:
- `p`: Patient ID label
- `x`: Hoehn & Yahr stage of Parkinson’s disease
- `y`: Depression severity score, used as the classification and regression label in our work

### Ethics Statement
- The study was approved by the Ethics Committee of Northeastern University (Approval No. EC-2021B024).
- All participants provided written informed consent prior to data collection.
- All clinical data have been anonymized to protect patient privacy.
- The full raw video and eye-tracking dataset contains identifiable patient information and is not publicly released; it is available from the corresponding author upon reasonable request and appropriate ethical approval.

---

## Method Pipeline
### 1. Remote Eye-Tracking Data Collection
Non-contact camera-based eye tracking via OpenFace 2.0 minimizes patient burden and is less affected by PD motor symptoms compared with wearable devices.

### 2. GASF Time-Series Encoding
- Raw 1D gaze time series are segmented into 100-frame non-overlapping windows.
- Each channel is transformed into a 2D Gram matrix via Gramian Angular Summation Field encoding, which preserves temporal correlation structures.
- 6 single-channel GASF images are average-fused into one composite image for subsequent classification.

### 3. PSCA-Enhanced ResNet-50
- Backbone: ResNet-50 (trained from scratch)
- Core module: **Parallel Spatial and Channel Attention (PSCA)**
  - Spatial Reconstruction Unit (SRU): suppresses spatial feature redundancy
  - Channel Reconstruction Unit (CRU): reduces channel redundancy and computational cost
  - Parallel additive fusion: avoids cascaded information loss in sequential pipelines, specially adapted for GASF-encoded gaze data
  - Note: SRU and CRU modules are originally proposed in ScConv (Li et al., CVPR 2023); our innovation lies in the parallel fusion architecture optimized for this task.

---

## Main Results
All experiments use **patient-level grouped 5-fold cross-validation** to eliminate subject leakage, with nested hyperparameter tuning.

| Metric | Image-level (α=0.9) | Patient-level (majority voting) |
| :--- | :---: | :---: |
| Accuracy | 71.8% | 73.8% |
| Precision | 72.7% | 72.4% |
| Recall | 70.1% | 69.0% |
| Specificity | 73.5% | 77.8% |
| F1-score | 71.4% | 70.7% |
| ROC-AUC | 0.742 | 0.752 |

### Key Findings
1.  The proposed PSCA mechanism improves accuracy by 12.8 percentage points over vanilla ResNet-50, with a statistically significant improvement (paired *t*-test, *p* = 0.003 < 0.01).
2.  Patient-level accuracy is slightly higher than image-level accuracy, indicating that aggregating multiple segments per patient improves screening reliability.
3.  The method shows robustness to PD motor severity variations: consistent accuracy across Hoehn & Yahr stage II and III (independent *t*-test, *p* = 0.37), with no significant correlation between predictions and UPDRS Part III scores (*r* = 0.08, *p* = 0.52).
4.  The method outperforms all compared baselines, including traditional ML (best RF: 62.6%) and 1D deep learning models (best: 67.1%).

All results can be reproduced using the newly added eye-tracking data and the provided code.

---

## Supplementary Materials
The full supplementary materials responding to peer review comments are provided in `appendix.docx`, including:
1.  **Full demographic and clinical characteristics table**: age, sex, Hoehn & Yahr stage, UPDRS scores, HDRS scores, medication status, and extended clinical information
2.  **Complete sample generation pipeline**: step-by-step workflow from raw recordings to final GASF samples, quality control criteria, and sample size statistics
3.  **Statistical significance analysis**: full paired *t*-test results for all ablation comparisons
4.  **Patient-level evaluation details**: complete majority voting protocol and full performance metrics
5.  **Ethical statement**: full approval and informed consent description

---

## Usage
### Environment Requirements
- Python 3.8+
- PyTorch 1.13
- CUDA 11.6+
- NumPy, Pandas, Scikit-learn

### Quick Start
1.  Unzip `D-PD master.zip` for code and `eye_tracking_data.zip` for experimental data
2.  Organize the eye-tracking CSV files into the `./data` directory following the naming format
3.  Run training with default hyperparameters:
    ```bash
    python train.py --data_path ./data --epochs 100 --batch_size 10 --lr 0.001
    ```
4.  Run evaluation to get image-level and patient-level metrics:
    ```bash
    python evaluate.py --checkpoint ./weights/best.pth
    ```

---

## Citation
If you use this code, dataset or supplementary materials in your research, please cite our paper:
```bibtex
@article{li2024gasf,
  title     = {GASF-Encoded Eye Tracking with Parallel Spatial-Channel Attention for Depression Detection in Parkinson's Disease},
  author    = {Li, Jian and Liu, Yinghao and Shan, Peng and Zhang, Huawei and Lian, Chao and Wang, Yulin and Zhao, Yuliang},
  journal   = {IEEE Transactions on Affective Computing},
  year      = {2024},
}
```

---

## Disclaimer
This repository is for academic research purposes only. The proposed method is a proof-of-concept auxiliary screening tool and is not intended for clinical diagnosis. Clinical diagnosis of depression in PD patients must be conducted by qualified medical professionals.
