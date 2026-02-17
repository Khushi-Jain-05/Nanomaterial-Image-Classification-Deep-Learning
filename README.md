# 🧪 Nanomaterial Image Classification using Deep Learning

---

## 📌 Project Overview

This project presents an automated deep learning-based system for **nanomaterial image classification**. Two Convolutional Neural Network (CNN) architectures — **AlexNet** and **EfficientNet-B0** — are implemented and comparatively analyzed.

To enhance model transparency and interpretability, **Grad-CAM (Gradient-weighted Class Activation Mapping)** is integrated as an Explainable AI (XAI) technique.

The project aims to contribute to scientific image analysis by improving classification accuracy while maintaining interpretability.

---

## 🎯 Objectives

* Automate nanomaterial image classification
* Compare traditional and modern CNN architectures
* Evaluate performance using validation metrics
* Improve interpretability using Grad-CAM
* Provide experimental comparison and analysis

---

## 📊 Dataset

### 📁 Dataset Details

* **Total Images:** 20,876
* **Number of Classes:** 8

### 🧾 Classes

1. Biological
2. Fibers + Nanowires
3. Films Coated Surfaces + Porous Sponge
4. MEMS Devices and Electrodes
5. Particles
6. Patterned Surface
7. Powder
8. Tips

### 📂 Dataset Split

* **Training:** 70%
* **Validation:** 15%
* **Testing:** 15%

A smaller **sample dataset (10 images per class)** is included for quick testing and demonstration purposes.

---

## 🧠 Models Implemented

### 1️⃣ AlexNet

* Baseline CNN architecture
* Multiple convolutional layers followed by fully connected layers
* Used for comparative performance evaluation
* Serves as a traditional deep learning benchmark

---

### 2️⃣ EfficientNet-B0

* Compound scaling architecture
* Optimizes depth, width, and resolution
* Improved generalization capability
* Higher accuracy with lower validation loss

---

## 📈 Results

| Model           | Validation Accuracy | Validation Loss |
| --------------- | ------------------- | --------------- |
| AlexNet         | 94.18%              | 0.2886          |
| EfficientNet-B0 | 97.12%              | 0.1381          |

### 🔎 Performance Analysis

* EfficientNet-B0 outperforms AlexNet in both accuracy and loss.
* Lower validation loss indicates better generalization.
* EfficientNet demonstrates improved feature extraction efficiency.

---

## 🔍 Explainable AI – Grad-CAM

Grad-CAM (Gradient-weighted Class Activation Mapping) is applied to:

* Visualize important image regions influencing predictions
* Improve transparency of model decisions
* Increase trust in scientific and research-based applications

Heatmaps highlight the regions that contribute most to classification.

---

## 📂 Project Structure

```
Nanomaterial-Image-Classification-Deep-Learning/
│
├── notebooks/
│   ├── Alex_Net.ipynb
│   ├── Dataset split(Train, Test, Val).ipynb
│   ├── Efficient_Net_B0.ipynb
│   └── GradCam.ipynb
│
├── sample_dataset/
│   ├── Biological/
│   ├── Fibers + Nanowires/
│   ├── Films_coated_surfaces + Porous Sponge/
│   ├── MEMS_devices_and_electrodes/
│   ├── Particles/
│   ├── Patterned_surface/
│   ├── Powder/
│   └── Tips/
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Prerequisites

* Python 3.8 or higher
* pip
* Jupyter Notebook

---

### 2️⃣ Install Dependencies

Run the following command:

```bash
pip install -r requirements.txt
```

---

## 🚀 How to Run the Project

1. Open Jupyter Notebook

2. Navigate to the `notebooks/` folder

3. Run the notebooks in the following order:

   * `Dataset split(Train, Test, Val).ipynb`
   * `Alex_Net.ipynb`
   * `Efficient_Net_B0.ipynb`
   * `GradCam.ipynb`

4. Compare validation accuracy and loss results

5. Visualize Grad-CAM heatmaps

---

## 🛠 Technologies Used

* Python
* TensorFlow / PyTorch
* NumPy
* Matplotlib
* OpenCV
* Scikit-learn
* Jupyter Notebook

---

## 🔬 Research Contribution

This project:

* Focuses specifically on nanomaterial image datasets
* Compares traditional and modern CNN architectures
* Integrates Explainable AI (Grad-CAM)
* Provides experimental validation with performance comparison
* Enhances transparency in scientific image classification

---

## 🚀 Future Scope

* Expand dataset with additional nanomaterial categories
* Implement Vision Transformers (ViT)
* Deploy a real-time classification system
* Develop web or cloud-based deployment
* Integrate advanced Explainable AI methods

---

## 👩‍💻 Authors

**Khushi Jain**

**Harshitha B**

**Kailas Krsna S**

**Gaurav Amin**

**Baishali Garai**

School of Computer Science and Engineering

RV University

Bangalore, India

