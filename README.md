# 🧠 A Hybrid Autoencoder - CNN Framework for Semiconductor Wafer Defect Detection and Classification in VLSI Manufacturing

This repository contains the **evaluation notebooks** and summary of experiments for a hybrid deep learning approach that integrates an **Autoencoder (AE)** with **Convolutional Neural Networks (CNNs)** to detect and classify semiconductor wafer defects. The project is based on the **WM-811K wafer map dataset**, aiming to improve robustness, automation and performance in semiconductor manufacturing defect inspection.

---

## 📌 Introduction

Traditional wafer inspection using classical rule-based or traditional ML approaches suffers from limitations such as:
- Severe **class imbalance**
- **Overlapping and ambiguous** defect patterns
- Sensitivity to noise
- Poor generalization ability

To overcome these issues, this work evaluates **two hybrid AE-CNN pipelines**, leveraging:
- **Unsupervised anomaly detection** using an Autoencoder
- **Supervised defect classification** using CNN architectures (EfficientNetB0)

The notebooks in this repository focus on **evaluation and visualization** of results, while training was done separately.

---

## 📁 Evaluation Notebooks

| Notebook | Description |
|----------|-------------|
| **WaferDefect_AE_8Class_Model_Evaluation.ipynb** | Implements a **single-stage hybrid model**: Autoencoder for anomaly detection + CNN classifier for **8-class defect recognition** *(7 defect types + non-defective)* |
| **WaferDefect_AE_Binary_7Class_Model_Evaluation.ipynb** | **Two-stage hybrid model**: Autoencoder → Binary classifier (defective vs non-defective) → **7-class CNN** for defect type classification |

---

## 📂 Dataset – WM-811K Wafer Maps

Public semiconductor wafer inspection dataset widely used in VLSI manufacturing research.

- ~811,000 wafer maps
- 9 standard categories: Center, Donut, Edge-Loc, Edge-Ring, Local, Random, Scratch, Near-Full, None
- **~85% dataset is non-defective** (high class imbalance)

### Preprocessing Pipeline
- Min-max normalization → [0, 1]
- Resize to 128 × 128 resolution
- Data augmentation (flip, rotate, scale)

Dataset Source:  
🔗 https://www.kaggle.com/datasets/qingyi/wm811k-wafer-map

---

## 🧩 Model Architecture Summary

### 🔹 Autoencoder
- Learns typical wafer patterns via reconstruction
- Detects anomalies using **MSE-based reconstruction error**
- Used for pre-filtering difficult/noisy samples

### 🔹 CNN Classifiers (EfficientNetB0)
- 8-Class classifier for hybrid single-stage model
- Binary CNN → defective vs non-defective
- 7-Class classifier for secondary classification
- Loss: Categorical Cross-Entropy
- Optimizer: Adam (lr=0.001)
- Regularization: Dropout + Early stopping

---

## 🔧 Hybrid Model Pipelines

### **Pipeline A – AE + 8-Class CNN**
1. AE detects anomaly patterns
2. CNN classifies into 8 classes  
 *(7 defect types + non-defective)*

📓 Notebook: `WaferDefect_AE_8Class_Model_Evaluation.ipynb`

---

### **Pipeline B – AE + Binary CNN + 7-Class CNN**
1. AE identifies anomalies
2. Binary CNN detects defective vs non-defective
3. 7-Class CNN determines defect category

📓 Notebook: `WaferDefect_AE_Binary_7Class_Model_Evaluation.ipynb`

---

## 📈 Performance Metrics

Both notebooks include:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Loss / Accuracy curves

---

## 🏆 Results Summary (from research)

| Model | Accuracy | F1-Score | Summary |
|--------|-----------|-----------|-----------|
| Autoencoder (Anomaly Detection) | 0.99 | 0.99 | Excellent anomaly separation |
| AE + 8-Class CNN | 91.78% | 0.9173 | Strong performance for multiclass classification |
| AE + Binary + 7-Class CNN | 91.29% | 0.913 | Robust performance for staged classification |

Both hybrid approaches provide improved reliability, reduced false classifications and enhanced inspection confidence for semiconductor manufacturing.

---

## 📘 Research Deliverables

- Wafer defect classification analysis using AE-CNN hybrid pipelines
- Evaluation notebooks with performance visualizations

> 🔍 *Training notebooks are not included; this repository focuses on evaluation & comparison.*

---

## 📄 License & Academic Use

This repository is intended for **research demonstration**, **academic reference** and **portfolio presentation** purposes.
