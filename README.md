<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Courier+New&weight=700&size=28&duration=3000&pause=1000&color=00FF9C&background=05070D00&center=true&vCenter=true&width=700&lines=🎣+Phishing+Detection+System;ML-Powered+URL+Classifier;Python+%7C+scikit-learn+%7C+Flask" alt="Phishing Detection System"/>

[![Python](https://img.shields.io/badge/Python-3.8%2B-00E5FF?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-00FF9C?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Flask](https://img.shields.io/badge/Flask-Web%20App-7C3AED?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com)
[![Jupyter](https://img.shields.io/badge/Jupyter-Research-orange?style=flat-square&logo=jupyter&logoColor=white)](https://jupyter.org)
[![Status](https://img.shields.io/badge/Status-Completed-blue?style=flat-square)]()

</div>

---

## 📌 Overview

**Phishing Detection System** is a machine learning-powered security tool that classifies URLs as **phishing** or **legitimate**. It demonstrates practical application of NLP-based feature extraction and supervised ML classification in a cybersecurity context.

The project includes:
- 📊 Full Jupyter Notebook research and analysis pipeline
- 🤖 Trained ML models (serialized `.pkl` format)
- 🌐 Flask web interface for real-time URL checking

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🤖 **ML Classification** | Naive Bayes classifier trained on real phishing URL data |
| 📊 **Real-World Dataset** | 31MB+ CSV dataset of phishing and legitimate URLs |
| 🔬 **Research Notebook** | Jupyter Notebook covering EDA, preprocessing, model training |
| 💾 **Serialized Models** | Pre-trained `.pkl` models for instant inference |
| 🌐 **Web Interface** | Flask app for submitting URLs and viewing predictions |
| ⚡ **Fast Inference** | Vectorized text features for rapid classification |

---

## 🏗️ Technology Stack

| Layer | Technology |
|-------|------------|
| **ML / Research** | Python, scikit-learn, pandas, numpy |
| **Text Features** | TF-IDF Vectorizer |
| **Model** | Multinomial Naive Bayes (primary) |
| **Web App** | Flask |
| **Notebook** | Jupyter Notebook |
| **Data** | phishing_site_urls.csv (31MB real-world dataset) |

---

## 📂 Project Structure

```
Building_an_Phishing_Detection_System/
│
├── Phishing website detection system.ipynb  # Research & training notebook
├── app.py                                   # Flask web application
├── phishing.pkl                             # Serialized primary ML model
├── phishing_mnb.pkl                         # Serialized Naive Bayes model
├── vectorizer.pkl                           # Serialized TF-IDF vectorizer
├── phishing_site_urls.csv                   # Training dataset (31MB)
│
├── templates/                               # Flask HTML templates
│   └── index.html                           # Web interface
│
├── env/                                     # Python virtual environment
└── .ipynb_checkpoints/                      # Jupyter checkpoints
```

---

## 🔬 Methodology

```
Raw URL Data (phishing_site_urls.csv)
         │
         ▼
Exploratory Data Analysis (EDA)
         │
         ▼
Text Preprocessing & Feature Extraction
  - URL tokenization
  - TF-IDF vectorization
         │
         ▼
Model Training
  - Multinomial Naive Bayes
  - Train/test split evaluation
         │
         ▼
Model Serialization (.pkl)
         │
         ▼
Flask Web Interface → Real-time URL classification
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Khushi200292/Building_an_Phishing_Detection_System.git
cd Building_an_Phishing_Detection_System
```

### 2. Install dependencies

```bash
pip install flask scikit-learn pandas numpy joblib
```

### 3. Run the web application

```bash
python app.py
```

Open [http://localhost:5000](http://localhost:5000) and enter a URL to classify it.

### 4. Explore the research notebook

```bash
jupyter notebook "Phishing website detection system.ipynb"
```

---

## 📊 Results

- ✅ Successfully trained ML classifier on real-world phishing URL dataset
- ✅ Vectorizer + model pipeline for URL text classification
- ✅ Working Flask web interface for live URL checking

---

## 🔮 Future Improvements

- [ ] Feature engineering: URL length, special characters, HTTPS presence
- [ ] Add Random Forest / XGBoost comparison
- [ ] WHOIS domain age checking
- [ ] Browser extension integration
- [ ] Dataset expansion with recent phishing URLs

---

## ⚠️ Responsible Use

This tool is for **educational purposes** and learning about phishing detection techniques. Do not use to enable phishing attacks.

---

<div align="center">

Made with 🛡️ by [Khushi Singla](https://github.com/Khushi200292)

[![Back to Profile](https://img.shields.io/badge/←%20Back%20to%20Profile-00E5FF?style=flat-square&logo=github&logoColor=black)](https://github.com/Khushi200292)

</div>
