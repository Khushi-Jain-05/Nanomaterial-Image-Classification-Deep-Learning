# Nanomaterial Image Classification using Deep Learning

## 📌 Project Overview

This project focuses on automated classification of nanomaterial images using deep learning techniques. Two Convolutional Neural Network (CNN) architectures — AlexNet and EfficientNet-B0 — are implemented and compared.

Grad-CAM based Explainable AI (XAI) is used to improve transparency and interpretability of model predictions.

---

## 🎯 Objectives

- Automate nanomaterial image classification
- Compare traditional and modern CNN architectures
- Improve model interpretability using Grad-CAM
- Analyze performance using accuracy and validation metrics

---

## 📊 Dataset

- Total Images: 20,876
- Number of Classes: 8
    - Biological
    - Fibers + Nanowires
    - Films Coated Surfaces + Porous Sponge
    - MEMS Devices and Electrodes
    - Particles
    - Patterned Surface
    - Powder
    - Tips

Dataset Split:
- Training: 70%
- Validation: 15%
- Testing: 15%

A smaller sample dataset (10 images per class) is included for quick testing.

---

## 🧠 Models Implemented

### 1️⃣ AlexNet
- Baseline CNN architecture
- Multiple convolution and fully connected layers
- Used for comparative analysis

### 2️⃣ EfficientNet-B0
- Compound scaling architecture
- Optimized depth, width, and resolution
- Better generalization and performance

---

## 📈 Results

| Model | Validation Accuracy | Validation Loss |
|--------|--------------------|-----------------|
| AlexNet | 94.18% | 0.2886 |
| EfficientNet-B0 | 97.12% | 0.1381 |

EfficientNet-B0 demonstrates superior performance and better generalization.

---

## 🔍 Explainable AI (Grad-CAM)

Grad-CAM is used to visualize important regions in input images that influence model predictions. This improves transparency and trust in scientific applications.

---

## 📂 Project Structure

