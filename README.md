Autonomous Vision: Lane and Vehicle Detection System 🚗👁️
📌 Abstract
This project presents a real-time lane and vehicle detection system for autonomous driving applications. The system combines classical computer vision techniques with machine learning and deep learning models to achieve accurate perception in diverse driving conditions.

Lane detection is performed using gradient and color thresholding, perspective transformation, and polynomial curve fitting. Vehicle detection is implemented using Histogram of Oriented Gradients (HOG) features and Support Vector Machine (SVM) classification, along with deep learning models such as YOLO and Faster R-CNN.

The system demonstrates high accuracy and real-time performance across multiple real-world datasets.

🎯 Problem Statement
Autonomous vehicles require robust perception systems to:

Detect lane boundaries accurately
Identify surrounding vehicles
Operate efficiently in real-time environments
Traditional methods fail in complex conditions like shadows, occlusions, and poor lighting. This project aims to build a hybrid detection system that improves robustness and accuracy.

🧠 Methodology
1. Lane Detection
Camera Calibration & Image Undistortion
Gradient Thresholding (Sobel Operator)
Color Thresholding (HLS / HSV)
Perspective Transformation (Bird’s Eye View)
Polynomial Curve Fitting
2. Vehicle Detection
Feature Extraction (HOG, Color Histogram, Spatial Binning)
Classification using Support Vector Machine (SVM)
Sliding Window Search
Heatmap Filtering for False Positive Reduction
3. Deep Learning Integration
YOLO (You Only Look Once)
Faster R-CNN
Semantic Segmentation (DeepLabV3+)
4. Sensor Fusion
LiDAR (Depth Detection)
Radar (Velocity Detection)
Kalman Filter for Data Fusion
🛠️ Technologies Used
Python
OpenCV
Machine Learning (SVM)
Deep Learning (YOLO, CNNs)
Image Processing Techniques
📂 Project Structure
Autonomous-vision/
 ├── src/                     # Source code
 ├── models/                  # Trained models
 ├── dataset/                 # Dataset (if any)
 ├── README.md
 ├── Research_Paper.pdf
 ├── Report.docx
▶️ How to Run
Clone the repository git clone https://github.com/kumargarg82561/COOP.git

Navigate to project folder cd Autonomous-vision

Install dependencies pip install -r requirements.txt

Run the project python main.py

📊 Results & Performance
Lane Detection Accuracy: ~95% (daytime)

Lane Detection Accuracy: ~88% (challenging conditions)

Vehicle Detection Precision: ~92%

Real-time Performance:

Lane Detection: ~45 FPS
Vehicle Detection: ~30 FPS
📈 Evaluation Metrics
Precision
Recall
F1-Score
Intersection over Union (IoU)
Frames Per Second (FPS)
🚀 Future Scope
Improve real-time performance using GPU optimization
Implement lightweight models (MobileNet, EfficientNet)
Enhance detection in low-light and adverse weather
Apply transformer-based vision models
Improve multi-sensor fusion techniques
📄 Research Paper
The detailed research work is included in this repository:

Problem formulation
Methodology
Experimental results
Comparative analysis
👨‍💻 Authors
Kumar Garg
Kunal Sharma
B.E. Computer Science Engineering Chitkara University

📬 Acknowledgment
We would like to express our gratitude to our faculty mentors and Chitkara University for their guidance and support in completing this project.
