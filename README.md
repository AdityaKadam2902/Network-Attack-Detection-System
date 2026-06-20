# ThreatPredict: Network Attack Detection System

![ThreatPredict Banner](https://img.shields.io/badge/ThreatPredict-v2.4.1-blue?style=for-the-badge)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

**Real-time Machine Learning-powered Network Intrusion Detection System**

A production-grade web application that leverages a Random Forest classifier to predict web-based network attacks from flow characteristics. Built with a modern, responsive dashboard interface for security analysts and researchers.

---

## ✨ Features

- **Real-time Attack Prediction**: Instant classification of network flows as benign or malicious
- **Production ML Model**: Trained Random Forest model with SMOTE-balanced dataset
- **Intuitive Dashboard**: Modern cyber security operations center (SOC) style interface
- **Feature Engineering Focus**: Uses key network flow metrics:
  - Flow Duration
  - Total Forward Packets
  - Total Backward Packets
  - Total Length of Forward Packets
- **Model Transparency**: Detailed prediction metadata and confidence scoring
- **Responsive Design**: Optimized for both desktop security workstations and tablets
- **Error Handling & Validation**: Robust input validation and user feedback

---

## 📊 Model Performance

| Metric              | Value     |
|---------------------|-----------|
| **Accuracy**        | 97.3%     |
| **Model**           | RandomForest v2.1 |
| **Last Trained**    | 2026-06-15 |
| **Features**        | 4 selected |
| **Training Data**   | Balanced web attacks dataset |

*Note: Performance metrics based on the provided training notebook evaluation.*

---

## 🖥️ Screenshots

**Main Dashboard & Prediction Interface**

*(Beautiful cyber-themed UI with live prediction panel, statistics cards, and clean form inputs)*

---

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/AdityaKadam2902/Network-Attack-Detection-System.git
cd ThreatPredict

# 2. Create and activate virtual environment
python -m venv venv
source venv/bin/activate    # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install flask numpy joblib scikit-learn imbalanced-learn pandas
Running the Application
Bashpython app.py
Navigate to http://127.0.0.1:5000/ in your browser.

📁 Project Structure
BashCYBER_PROJECT/
├── app.py                          # Flask web application
├── random_forest_model_4_features.joblib  # Trained ML model
├── web_attacks_balanced.csv        # Training dataset
├── Untitled.ipynb                  # Model training notebook
├── templates/
│   └── index.html                  # Modern responsive frontend
├── README.md
└── requirements.txt                # (Add this for production)

🔬 Model Training
The model was trained using the following process (see Untitled.ipynb):

Data Loading: web_attacks_balanced.csv
Feature Selection: 4 key network flow features
Class Imbalance Handling: SMOTE oversampling
Model: RandomForestClassifier(random_state=42)
Evaluation: Train-test split with comprehensive classification report

To retrain the model:
Python# Run in Jupyter or Python environment
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from imblearn.over_sampling import SMOTE
import joblib

# Load and train (full code available in notebook)

🛠️ Technologies Used

Backend: Flask (Python)
Machine Learning: scikit-learn, imbalanced-learn
Frontend: HTML5, CSS3, Tailwind-inspired design, Font Awesome
Model Persistence: joblib
Data Processing: NumPy, pandas


📋 Usage Guide

Access the Dashboard → Overview of system statistics
Navigate to "Predict Attack"
Input Flow Parameters:
Flow Duration (seconds)
Total Forward Packets
Total Backward Packets
Total Length of Forward Packets (bytes)

Click "Run Prediction"
Review Results with confidence score and metadata


🔒 Security Considerations

This is a demonstration/research project
Input validation implemented but production deployments should add:
Authentication & Authorization
Rate limiting
Input sanitization
HTTPS
Logging & monitoring



🗺️ Roadmap

 Multi-class attack type classification
 Integration with live packet capture (Scapy)
 Model explainability (SHAP values)
 REST API endpoints
 Docker containerization
 Cloud deployment (AWS/GCP)
 Alert system & SIEM integration
 More advanced models (XGBoost, Neural Networks)


📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
