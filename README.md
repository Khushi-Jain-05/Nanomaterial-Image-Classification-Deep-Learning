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
Nanomaterial-Image-Classification-Deep-Learning/

│
├── notebooks/
│ ├── Alex_Net.ipynb
│ ├── Dataset split(Train, Test, Val).ipynb
│ ├── Efficient_Net_B0.ipynb
│ └── GradCam.ipynb
│
├── sample_dataset/
│ ├── Biological/
│ ├── Fibers + Nanowires/
│ ├── Films_coated_surfaces + Porous Sponge/
│ ├── MEMS_devices_and_electrodes/
│ ├── Particles/
│ ├── Patterned_surface/
│ ├── Powder/
│ └── Tips/
│
├── .gitignore
├── requirements.txt
└── README.md

---

## ⚙️ Installation

### 1️⃣ Prerequisites

- Python 3.8 or higher
- pip
- Jupyter Notebook

### 2️⃣ Install Dependencies

Install all required libraries using:

```bash
pip install -r requirements.txt

---

---

🚀 How to Run the Project

Open Jupyter Notebook.

Navigate to the notebooks/ folder.

Run notebooks in the following order:

Dataset split(Train, Test, Val).ipynb

Alex_Net.ipynb

Efficient_Net_B0.ipynb

GradCam.ipynb

Compare accuracy and validation results.

Visualize Grad-CAM heatmaps.

---

🛠 Technologies Used

Python

TensorFlow / PyTorch

NumPy

Matplotlib

OpenCV

Scikit-learn

Jupyter Notebook

---

🔬 Research Contribution

This work:

Focuses specifically on nanomaterial image datasets

Compares traditional and efficient CNN architectures

Integrates Explainable AI (Grad-CAM)

Provides experimental validation with performance comparison

---

🚀 Future Scope

Expand dataset with more nanomaterial categories

Apply Vision Transformers (ViT)

Deploy real-time classification system

Develop web/cloud-based interface

Integrate advanced XAI methods

---

👩‍💻 Authors

Khushi Jain
Harshitha B
Kailas Krsna S
Gaurav Amin
Baishali Garai

School of Computer Science and Engineering
RV University
Bangalore, India
