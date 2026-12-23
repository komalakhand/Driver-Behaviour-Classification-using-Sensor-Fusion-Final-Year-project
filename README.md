# 🚗 Driver Behaviour Classification Using Sensor Fusion

<p align="center">
  <strong>A Deep Learning Approach for Intelligent Driver Behaviour Analysis</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12-blue?logo=python" />
  <img src="https://img.shields.io/badge/Deep%20Learning-LSTM-orange" />
  <img src="https://img.shields.io/badge/Framework-PyTorch-red?logo=pytorch" />
  <img src="https://img.shields.io/badge/Interface-Gradio-purple" />
  <img src="https://img.shields.io/badge/Project-Group%20Project-success" />
</p>

## 🚀 Live Demo

👉 [Launch Driver Behaviour Classification](https://deeebd5708939e3c54.gradio.live)

*Note: This is a temporary Gradio share link. It may expire after up to one week and requires the application to remain running on the host computer.*

## 🎥 Project Demo Video

▶️ [**Watch Project Demo Video**](https://drive.google.com/file/d/1KMTKcSE927Nzse9Y-8uTltPXKUZUQth6/view?usp=drivesdk)

*Google Drive access should be set to Anyone with the link – Viewer.*

---

## 📌 Project Overview

Driver Behaviour Classification Using Sensor Fusion is a deep learning-based project designed to identify driving patterns using multiple vehicle sensor signals.

The system analyzes vehicle telemetry and sensor data, including speed, steering angle, wheel speeds, accelerometer, gyroscope, magnetometer, and orientation measurements.

An LSTM (Long Short-Term Memory) network processes sequential sensor data to classify driving behaviour into three categories:

- **Aggressive / Rare Driving**
- **Moderate Driving**
- **Normal / Safe Driving**

## 🎯 Project Objectives

- Analyze multiple vehicle sensor signals to identify driving patterns.
- Apply sensor fusion techniques to combine different sensor measurements.
- Perform data preprocessing and feature engineering.
- Develop and evaluate deep learning models for sequential data classification.
- Use LSTM to capture temporal patterns in driving behaviour.
- Build an interactive interface for driver behaviour prediction.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Deep Learning | PyTorch, LSTM |
| Visualization | Matplotlib |
| Interface | Gradio |
| Development Tools | Jupyter Notebook, VS Code, Google Colab |

## 📊 Dataset Description

The project uses a labelled Comma2k19-derived driving dataset.

| Dataset Information | Details |
|---|---:|
| Total Records | 2,986 |
| Total Columns | 27 |
| Driving Segments | 22 |
| Engineered Model Features | 24 |
| Behaviour Classes | 3 |

### Sensor Features

- Vehicle Speed
- Steering Angle
- Wheel Speeds (Front Left, Front Right, Rear Left, Rear Right)
- Accelerometer (X, Y, Z)
- Gyroscope (X, Y, Z)
- Magnetometer (X, Y, Z)
- Vehicle Orientation (Roll, Pitch, Yaw)

Additional engineered features include acceleration magnitude, gyroscope magnitude, magnetometer magnitude, and wheel speed statistics.

## 🧠 Model Development

Multiple deep learning architectures were evaluated:

- Multi-Layer Perceptron (MLP)
- 1D Convolutional Neural Network (CNN)
- Long Short-Term Memory (LSTM)
- Gated Recurrent Unit (GRU)
- Bidirectional LSTM (BiLSTM)
- CNN-LSTM

### Final Model: LSTM

| Parameter | Value |
|---|---|
| Architecture | LSTM |
| Sequence Window | 15 Frames |
| Hidden Size | 96 |
| LSTM Layers | 1 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | Weighted Cross Entropy |

## 📈 Model Performance

The final LSTM model achieved the following reported held-out test results:

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 89.18% |
| Macro F1-Score | 84.38% |
| Weighted F1-Score | 89.44% |

### Class-wise F1-Score

| Behaviour Class | F1-Score |
|---|---:|
| Rare / Aggressive | 75.00% |
| Moderate | 80.40% |
| Normal / Safe | 97.70% |

*These are the reported evaluation results from the project notebook.*

## ✨ Application Features

- Select a driving segment from the available dataset.
- Choose a starting frame index.
- Process consecutive sensor frames.
- Generate driver behaviour predictions using the trained LSTM model.
- Compare predicted behaviour with the ground-truth label.
- View prediction confidence scores for all three classes.

## 📂 Project Structure

```text
Driver-Behaviour-Classification/
│
├── app.py
├── comma2k19 dataset with label.csv
├── Driver_Behaviour_Classification.ipynb.ipynb
├── final_config.pkl
├── final_lstm_model.pt
├── final_scaler.pkl
├── requirements.txt
├── README.md
└── screenshots/
    ├── dashboard_img_1.jpeg
    ├── dashboard_img_2.jpeg
    ├── dashboard_img_3.jpeg
    ├── dashboard_img_4.jpeg
    ├── sensors.jpeg
    ├── feature_distribution.jpeg
    ├── feature_correlation_heatmap.jpeg
    ├── model_comparision.jpeg
    ├── micro_f1.jpeg
    ├── models_heatmap.jpeg
    ├── training_loss_curve.jpeg
    └── pcb.jpeg
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/komalakhand/Driver-Behaviour-Classification-using-Sensor-Fusion-Final-Year-project.git
```

### 2. Navigate to the Project Directory

```bash
cd Driver-Behaviour-Classification-using-Sensor-Fusion-Final-Year-project
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python app.py
```

### 5. Open the Application

Open the local Gradio URL displayed in your terminal, usually:

```text
http://127.0.0.1:7861
```

## 📸 Project Screenshots

The following screenshots show the application dashboard, sensor analysis, model evaluation, and project setup.

### 1. Application Dashboard

![Dashboard 1](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/dashboard_img_1.jpeg)

![Dashboard 2](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/dashboard_img_2.jpeg)

![Dashboard 3](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/dashboard_img_3.jpeg)

![Dashboard 4](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/dashboard_img_4.jpeg)

### 2. Sensor Analysis

![Sensors](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/sensors.jpeg)

![Feature Distribution](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/feature_distribution.jpeg)

![Feature Correlation Heatmap](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/feature_correlation_heatmap.jpeg)

### 3. Model Performance

![Model Comparison](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/model_comparision.jpeg)

![Micro F1 Score](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/micro_f1.jpeg)

![Models Heatmap](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/models_heatmap.jpeg)

![Training Loss Curve](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/training_loss_curve.jpeg)

### 4. Hardware / Project Setup

![Project Setup](https://raw.githubusercontent.com/nandinikarambe/Driver-Behaviour-Classification-using-Sensor-Fusion/main/screenshots/pcb.jpeg)

## 🔮 Future Enhancements

- Integrate additional vehicle sensor datasets.
- Improve classification of aggressive and moderate driving patterns.
- Develop real-time sensor data integration.
- Add visual analytics for driving behaviour trends.
- Explore model optimization for edge devices.
- Extend the system with driver safety alerts.

## 👩‍💻 Project Information & My Contribution

**Project Type:** Group Project

**My Role:** Data Preprocessing & Machine Learning

### My Contribution

- Worked on sensor data preprocessing and cleaning.
- Contributed to feature engineering and sensor data preparation.
- Worked on machine learning and deep learning model development.
- Contributed to model evaluation and performance analysis.

**Technologies Worked With:** Python, Pandas, NumPy, Scikit-learn, PyTorch and LSTM.

**Repository Maintainer:** Komal Akhand

**GitHub:** [komalakhand](https://github.com/komalakhand)

## 📄 License & Usage

This is an academic group project. Reuse or redistribution of the project code and dataset is subject to the applicable permissions, licenses, and terms of their respective contributors and sources.

---

<p align="center">
  <strong>Driver Behaviour Classification Using Sensor Fusion</strong>
  <br/>
  Deep Learning | LSTM | Sensor Fusion | Python
</p>
