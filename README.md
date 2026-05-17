# CyberGuard NIDS
### Machine Learning-Based Network Intrusion Detection System

#### Video Demo:
<ADD_YOUR_VIDEO_LINK>

---

## Project Overview

CyberGuard NIDS is a Machine Learning-based Network Intrusion Detection System (NIDS) developed using Python and Streamlit. The system analyzes network traffic features and classifies traffic as either benign (safe) or malicious (potential cyber attack) using a Random Forest classification model.

The primary objective of this project is to demonstrate how Machine Learning can assist cybersecurity systems in identifying suspicious activity within network traffic patterns.

This project combines concepts from:

- Machine Learning
- Cybersecurity
- Data Analysis
- Visualization
- Classification Models
- Interactive Dashboards using Streamlit

---

## Features

✔ Detects malicious and benign network traffic

✔ Uses Random Forest Classification

✔ Interactive Streamlit dashboard

✔ Visualizes prediction performance

✔ Displays accuracy metrics

✔ Generates confusion matrices

✔ Simulates cybersecurity intrusion detection workflow

---

## Technologies Used

Programming Language:

- Python

Libraries:

- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Matplotlib
- Seaborn

Machine Learning Model:

- Random Forest Classifier

---

## Project Structure

### `AI_NIDS_Project.py`

Main application containing:

- Dataset generation/loading
- Feature preprocessing
- Model training
- Prediction generation
- Accuracy evaluation
- Visualization
- Streamlit dashboard

---

### `README.md`

Project documentation including:

- Overview
- Installation
- Design choices
- Features
- Usage instructions

---

## How It Works

The application:

1. Loads or generates network traffic data
2. Extracts traffic-related features
3. Splits data into training/testing sets
4. Trains Random Forest classifier
5. Predicts malicious vs benign traffic
6. Calculates performance metrics
7. Displays results through Streamlit dashboard

---

## Installation

Clone repository:

```bash
git clone <YOUR_REPOSITORY_URL>
```

Move into folder:

```bash
cd repository-name
```

Install dependencies:

```bash
pip install pandas numpy scikit-learn streamlit seaborn matplotlib
```

Run application:

```bash
streamlit run AI_NIDS_Project.py
```

---

## Sample Output

The dashboard displays:

- Traffic predictions
- Classification accuracy
- Confusion matrix
- Visual analytics

---

## Design Choices

### Why Random Forest?

Random Forest was selected because:

- High classification accuracy
- Handles complex datasets effectively
- Reduces overfitting
- Suitable for cybersecurity classification tasks

Compared with simpler models, Random Forest generally performs better for intrusion detection problems.

---

### Why Streamlit?

Streamlit allows:

- Interactive dashboards
- Faster visualization
- Real-time presentation of predictions
- Simple deployment

---

## Challenges Faced

Challenges included:

- Understanding ML workflow
- Feature engineering
- Model selection
- Visualization of cybersecurity data
- Integrating Streamlit with ML pipeline

---

## Future Improvements

Possible upgrades:

- Real network packet capture integration
- Deep learning models
- Live monitoring dashboard
- Deployment to cloud
- Multi-class attack detection
- Larger cybersecurity datasets

---

## Internship Context

This project was developed as part of learning and practical implementation during the:

### AICTE & ‘VOIS for Tech University Engagement Program’
### Virtual Internship on:
**Cybersecurity with Gen AI**

Implemented by:

**Edunet Foundation**

Internship Duration:

**09 December 2025 – 06 January 2026**

Certification:

> This is to certify that **Sabarna Barik** from **Contai Polytechnic** completed the AICTE and ‘VOIS for Tech University Engagement Program’ led Virtual Internship on **Cybersecurity with Gen AI**, implemented by **Edunet Foundation**.

Certified by:

**Deepender Kumar**  
Head, Vodafone Idea Foundation

**Nagesh Singh**  
Chairman, Edunet Foundation

---

## Disclaimer

This project was created for educational and research purposes to understand Machine Learning applications in cybersecurity and should not be considered a production-grade intrusion detection solution.

---

## Conclusion

CyberGuard NIDS demonstrates practical application of Machine Learning techniques in cybersecurity by building a simplified intrusion detection system capable of identifying malicious network behavior patterns.

The project strengthened understanding of:

- Cybersecurity concepts
- Machine Learning workflows
- Model evaluation
- Data visualization
- Interactive dashboard development
- Python ecosystem tools

---

Developed by:

**Sabarna Barik**  
Contai Polytechnic
