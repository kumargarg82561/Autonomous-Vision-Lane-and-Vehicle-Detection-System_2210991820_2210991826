# 🚗 Autonomous Vision: Lane and Vehicle Detection System

## 📌 Overview

This project presents a **real-time lane and vehicle detection system** designed for autonomous driving applications. It combines **classical computer vision techniques** with **machine learning and deep learning models** to achieve high accuracy and robust performance under varying road conditions.

---

## 🎯 Problem Statement

Autonomous vehicles require reliable perception systems to:

* Detect lane boundaries accurately
* Identify surrounding vehicles
* Perform efficiently in real-time environments

Traditional approaches often fail in:

* Low-light conditions
* Shadows and occlusions
* Complex traffic scenarios

This project proposes a **hybrid detection system** to overcome these challenges.

---

## 🧠 Methodology

### 🚧 Lane Detection

* Camera Calibration & Image Undistortion
* Gradient Thresholding (Sobel Operator)
* Color Thresholding (HLS / HSV)
* Perspective Transformation (Bird’s Eye View)
* Polynomial Curve Fitting

### 🚙 Vehicle Detection

* Feature Extraction (HOG, Color Histogram, Spatial Binning)
* Classification using Support Vector Machine (SVM)
* Sliding Window Technique
* Heatmap Filtering for False Positives

### 🤖 Deep Learning Integration

* YOLO (You Only Look Once)
* Faster R-CNN
* Semantic Segmentation (DeepLabV3+)

### 🔗 Sensor Fusion (Conceptual)

* LiDAR (Depth Detection)
* Radar (Velocity Detection)
* Kalman Filter for Data Fusion

---

## 🛠️ Technologies Used

* Python
* OpenCV
* Machine Learning (SVM)
* Deep Learning (YOLO, CNNs)
* Image Processing Techniques

---

## 📂 Project Structure

```
Autonomous-Vision-Lane-and-Vehicle-Detection-System/
│── src/                # Source code  
│── models/             # Trained models  
│── dataset/            # Dataset (if any)  
│── README.md  
│── Paper_Report.docx  
│── reserch paper.pdf  
│── Proof.pdf  
│── PPTRP.pptx  
```

---

## ▶️ How to Run

### 1️⃣ Clone the Repository

```
git clone https://github.com/kumargarg82561/Autonomous-Vision-Lane-and-Vehicle-Detection-System_2210991820_2210991826.git
```

### 2️⃣ Navigate to Project Folder

```
cd Autonomous-Vision-Lane-and-Vehicle-Detection-System_2210991820_2210991826
```

### 3️⃣ Install Dependencies

```
pip install -r requirements.txt
```

### 4️⃣ Run the Project

```
python main.py
```

---

## 📊 Results & Performance

* Lane Detection Accuracy: ~95% (daytime)
* Lane Detection Accuracy: ~88% (challenging conditions)
* Vehicle Detection Precision: ~92%

### ⚡ Performance

* Lane Detection: ~45 FPS
* Vehicle Detection: ~30 FPS

---

## 📈 Evaluation Metrics

* Precision
* Recall
* F1-Score
* Intersection over Union (IoU)
* Frames Per Second (FPS)

---

## 🚀 Future Scope

* GPU optimization for real-time performance
* Lightweight models (MobileNet, EfficientNet)
* Improved low-light detection
* Transformer-based vision models
* Advanced multi-sensor fusion

---

## 📄 Research Work

This repository includes:

* Problem formulation
* Methodology
* Experimental results
* Comparative analysis

---

## 👨‍💻 Authors

* **Kumar Garg**
* **Kunal Sharma**
  B.E. Computer Science Engineering
  Chitkara University

---

## 📬 Acknowledgment

We sincerely thank our faculty mentors and **Chitkara University** for their guidance and support in completing this project.
