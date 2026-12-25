
# 🌱 CROPIQ – Deep Learning-Based Multi-Crop Disease Detection & Precision Spraying

An AI-powered agricultural rover that detects crop diseases, estimates infection severity using deep learning, and enables targeted pesticide spraying.

## 🚀 Overview

CROPIQ is an AI and IoT-based precision agriculture system that integrates deep learning, image segmentation, embedded systems, and robotics.

It uses computer vision to identify crop diseases, segments infected regions to estimate disease severity, calculates the required pesticide dosage, and enables controlled spraying through an automated rover.

**Supported Crops:** Guava and Pomegranate

## ✨ Key Features

- **Disease Classification:** Identifies healthy and diseased crops using EfficientNetB0.
- **Disease Segmentation:** Localizes infected regions using U-Net++.
- **Severity Estimation:** Calculates infection percentage from segmented regions.
- **Smart Dosage Calculation:** Determines pesticide quantity based on disease and infection severity.
- **Automated Spraying:** Controls pesticide application using a DC pump and flow sensor.
- **Rover Control:** ESP32-based mobile rover for crop monitoring.
- **Web Dashboard:** Displays disease predictions, infection levels, dosage, and spraying status.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming | Python, C/C++ |
| Deep Learning | TensorFlow, Keras |
| Classification | EfficientNetB0 |
| Image Segmentation | U-Net++, MobileNetV2 |
| Image Processing | OpenCV |
| Backend / API | FastAPI |
| Dashboard | Streamlit |
| Frontend | HTML, CSS, JavaScript |
| Embedded Systems | ESP32, Raspberry Pi 3B+ |
| Hardware Control | Arduino IDE, Relay, DC Pump |
| Sensors | YF-S201 Flow Sensor |
| Model Training | Google Colab, Kaggle |
| Version Control | Git, GitHub |

## ⚙️ System Workflow

1. **Image Acquisition:** USB camera captures crop images through Raspberry Pi.
2. **Disease Classification:** EfficientNetB0 identifies the crop condition and disease.
3. **Image Segmentation:** U-Net++ identifies infected regions.
4. **Severity Estimation:** Calculates the percentage of infected crop area.
5. **Dosage Calculation:** Determines the required pesticide quantity.
6. **Precision Spraying:** Pump and flow sensor enable controlled pesticide application.
7. **Monitoring:** Dashboard displays analysis results and system status.

## 📊 Model Performance

| Model | Task | Reported Performance |
|---|---|---|
| EfficientNetB0 | Disease Classification | 99.67% Test Accuracy |
| U-Net++ | Disease Segmentation | Infection-region localization |

**Classification Dataset:**
- 7 disease and healthy categories.
- 5,105 training images.
- 1,281 validation images.
- 912 testing images.

## 🖼️ Project Screenshots

### AI Disease Detection
![Disease Detection](assets/images/disease-detection.png)

### Image Segmentation
![Image Segmentation](assets/images/segmentation.png)

### Web Dashboard
![Dashboard](assets/images/dashboard.png)

### Hardware Prototype
![CROPIQ Rover](assets/images/cropiq-rover.jpg)

## 🎥 Project Demonstration

Watch the CROPIQ working prototype and AI-based disease detection demonstration.

[▶ Watch Project Demo](YOUR_VIDEO_LINK_HERE)

## 🔧 Hardware Components

- Raspberry Pi 3 Model B+
- ESP32 Microcontroller
- USB Camera
- Rover Chassis and DC Motors
- Relay Module
- DC Pump and Spray Nozzles
- YF-S201 Flow Sensor
- Battery and Buck Converter

## 👥 Project Team

- **Arpita Wadekar**
- Akash Dukare
- Aditya Jahagirdar
- Nitin Patil

**Institution:** Jain College of Engineering, Belagavi

---

⭐ If you find this project interesting, consider giving this repository a star!
