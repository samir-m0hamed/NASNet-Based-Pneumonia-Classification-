# Pneumonia Detection via NASNet

A clinically-oriented deep learning pipeline for automated Pneumonia detection from chest X-ray imagery using NASNet architecture and progressive transfer learning optimization.

---

## 1️⃣ Executive Summary

This repository presents a binary classification system designed to distinguish:

- NORMAL
- PNEUMONIA

The approach leverages NASNet as a pretrained feature extractor, followed by controlled fine-tuning to enhance domain adaptation and diagnostic sensitivity.

---

## 2️⃣ Architecture Overview

- Backbone: NASNet (ImageNet pretrained)
- Input Resolution: 224 × 224
- Global Average Pooling
- Dense Classification Layer
- Sigmoid Activation (Binary Output)

Loss Function: Binary Cross-Entropy  
Evaluation Metrics: AUC, Accuracy, Precision, Recall, F1-score

---

# 📊 Performance Analysis

---

## 🔬 ROC Curve

![ROC Curve](Pneumonia%20Detection%20via%20NASNet/ROC.png)

| Metric | Value |
|--------|--------|
| AUC | **0.986** |

The ROC curve indicates strong discriminative capability with near-optimal class separability.

---

## 🧾 Confusion Matrix

![Confusion Matrix](Pneumonia%20Detection%20via%20NASNet/confusion%20matrix.png)

| Actual \ Predicted | NORMAL | PNEUMONIA |
|--------------------|--------|-----------|
| NORMAL             | 80     | 4         |
| PNEUMONIA          | 23     | 200       |

---

## 📌 Evaluation Metrics (Default Threshold = 0.5)

| Metric | Score |
|--------|--------|
| Accuracy | 0.912 |
| Precision | 0.980 |
| Recall | 0.897 |
| F1 Score | 0.936 |

Key Observation:
- Extremely low false positives
- Moderate false negatives
- Strong precision-oriented behavior

---

# 📈 Training Dynamics

---

## 🔹 Phase 1 — Feature Extraction

![Feature Extraction](Pneumonia%20Detection%20via%20NASNet/Feature%20Extraction%20results.png)

| Metric | Final Train | Final Validation |
|--------|------------|------------------|
| Loss | ~0.15 | ~0.24 |
| AUC | ~0.986 | ~0.975 |
| Accuracy | ~0.943 | ~0.895 |

Insights:
- Rapid convergence
- Stable validation AUC
- Minor variance fluctuations

---

## 🔹 Phase 2 — Fine-Tuning

![Fine Tuning](Pneumonia%20Detection%20via%20NASNet/Fine%20Tuning%20results.png)

| Metric | Final Train | Final Validation |
|--------|------------|------------------|
| Loss | ~0.16 | ~0.24 |
| AUC | ~0.985 | ~0.978 |
| Accuracy | ~0.937 | ~0.893 |

Insights:
- Improved feature adaptation
- Controlled generalization gap
- No severe overfitting detected

---

## 🔹 Threshold Optimization

![Threshold Tuning](Pneumonia%20Detection%20via%20NASNet/threashold%20tuning.png)

Threshold tuning highlights the precision-recall trade-off:

| Threshold | Recall Trend | Precision Trend | F1 Behavior |
|-----------|--------------|----------------|-------------|
| 0.3 | Very High | Slightly Reduced | Strong |
| 0.5 | Balanced | Very High | Optimal |
| 0.7 | Lower | Extremely High | Declines |

Recommended Operating Threshold: **0.2**

---

# 🧠 Model Behavior Interpretation

- The model prioritizes high precision (minimizing false positives).
- Recall can be further optimized for clinical screening scenarios.
- AUC ≈ 0.986 confirms robust feature learning.
- Suitable for research-level medical AI experimentation.

---

# 🛠️ Technical Stack

- Python
- Keras-Tensorflow
- NumPy
- Scikit-Learn
- Matplotlib
- Plotly

---

# 📂 Repository Layout

```
Pneumonia Detection via NASNet/
│
├── Pneumonia_Detection_via_NASNet.ipynb
│
├── ROC.png
├── confusion matrix.png
├── Feature Extraction results.png
├── Fine Tuning results.png
├── threashold tuning.png
│
└── README.md
```

---

# 👨‍💻 Author

**Samir Mohamed, AI & Computer Vision Engineer**
