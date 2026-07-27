Real-Time Object Detection System using YOLOv8
 Overview

The Real-Time Object Detection System is a Computer Vision project developed using YOLOv8, OpenCV, and Python. The system is capable of detecting and classifying 22 different object classes in real time through a webcam or image/video input.

A custom dataset containing 3,000+ annotated images was collected and labeled using Label Studio in YOLO format. The YOLOv8 Nano (YOLOv8n) model was fine-tuned on the dataset to achieve 96% validation accuracy, providing fast and accurate object detection with low latency.

This project demonstrates the complete deep learning workflow—from data collection and annotation to model training, evaluation, and deployment.

 Objectives
Develop a real-time object detection system using deep learning.
Detect and classify 22 custom object classes accurately.
Build a lightweight model suitable for real-time inference.
Improve detection accuracy through custom dataset training.
Deploy the trained model for live webcam-based detection.


 Features
Real-time object detection using webcam
Detection of 22 custom object classes
YOLOv8 Nano (YOLOv8n) architecture
Custom dataset with 3,000+ labeled images
High detection accuracy (96%)
Low-latency inference
Bounding box visualization
Confidence score display
Image, video, and webcam support
Easy-to-use Python implementation

 Technologies Used
Programming Language
Python 3.x
Deep Learning Framework
Ultralytics YOLOv8
Libraries
OpenCV
NumPy
Ultralytics
PyTorch
Matplotlib
Pandas
PyYAML
Annotation Tool
Label Studio

 Project Structure
Real-Time-Object-Detection-YOLOv8/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── data.yaml
│   ├── classes.txt
│   └── sample_images/
│
├── models/
│   └── best.pt
│
├── src/
│   ├── train.py
│   ├── detect.py
│   ├── webcam.py
│   ├── predict.py
│   └── utils.py
│
├── screenshots/
│   ├── output1.png
│   ├── output2.png
│   └── webcam_demo.png
│
└── videos/
    └── demo.mp4

 Dataset
Total Images: 3,000+
Annotation Tool: Label Studio
Annotation Format: YOLO Bounding Box Format
Number of Classes: 22

The dataset was manually collected, annotated, cleaned, and divided into training and validation sets to improve model performance.

 Model Information
Model: YOLOv8 Nano (YOLOv8n)
Framework: Ultralytics
Training Type: Transfer Learning
Detection Type: Real-Time Object Detection

 Workflow
Collect images for all object classes.
Annotate images using Label Studio.
Convert annotations into YOLO format.
Organize the dataset into training and validation folders.
Fine-tune the pre-trained YOLOv8n model.
Evaluate model performance using validation data.
Save the trained model.
Deploy the model for real-time webcam detection.

 Results
Metric	Value
Number of Classes	22
Dataset Size	3,000+ Images
Model	YOLOv8n
Validation Accuracy	96%
Detection Speed	Real-Time
Inference	Webcam, Images, Videos

The trained model successfully detects multiple objects simultaneously while maintaining high accuracy and low inference time.

 Installation
Clone the Repository
git clone [https://github.com/Ekta2420/Yolo-Object-Detection.git](https://github.com/Ekta2410/Yolo-Object-Detection.git)
Navigate to the Project Directory
cd Real-Time-Object-Detection-YOLOv8
Install Dependencies
pip install -r requirements.txt

 Usage
Train the Model
python train.py
Run Detection on an Image
python detect.py
Run Webcam Detection
python webcam.py

 Sample Output

The system detects objects by drawing:

Bounding boxes
Class labels
Confidence scores

Example:

Bottle (98%)
Laptop (96%)
Mouse (94%)
Person (99%)

 Applications
Smart Surveillance Systems
Retail Inventory Monitoring
Industrial Automation
Traffic Monitoring
Smart Cities
Robotics
Warehouse Management
Educational Computer Vision Projects
Assistive AI Systems

 Limitations
Detection performance may decrease under poor lighting conditions.
Small or heavily occluded objects can be difficult to detect.
Performance depends on camera quality and hardware specifications.
The current model is trained on only 22 object classes.

 Future Enhancements
Increase the number of detectable object classes.
Deploy the model on Android and iOS devices.
Integrate object tracking using ByteTrack or DeepSORT.
Improve detection accuracy using larger YOLOv8 models.
Optimize the model for edge devices such as Raspberry Pi and NVIDIA Jetson.
Develop a web-based interface for remote object detection.
Add cloud deployment for scalable inference.
Support video analytics and event detection.

 Author

Ekta Kansara

MCA (Data Science)

Ajeenkya DY Patil University, Pune

 License

This project is intended for academic, research, and educational purposes. It may be freely used for learning and non-commercial applications with appropriate acknowledgment.
