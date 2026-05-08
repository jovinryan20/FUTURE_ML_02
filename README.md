# 🎟️ Support Ticket Classification & Prioritization System

**Automated ML system that classifies customer support tickets and assigns priority levels using NLP and Machine Learning.**

---

## 📋 Project Overview

This project builds an **intelligent ticket triage system** that automatically:
- Classifies tickets into **8 categories** (Hardware, Access, HR Support, etc.)
- Assigns **priority** (High / Medium / Low)
- Helps support teams respond faster and more efficiently

**Business Impact**:
- Reduce manual triage time
- Improve response time for critical issues
- Better resource allocation
- Scalable support operations

---

## 🗂️ Dataset

- **File**: `tickets_data.csv`
- **Size**: 47,837 tickets
- **Columns**: `Document` (raw text), `Topic_group` (label)

### Class Distribution

![Class Distribution](plots/class_distribution.png)

**Top Categories**:
- **Hardware** (~13.6k)
- **HR Support** (~10.9k)
- **Access** (~7.1k)
- **Miscellaneous** (~7.1k)

---

## 🛠️ Tech Stack

- **Python 3.9+**
- **NLP**: NLTK + spaCy
- **Vectorization**: TF-IDF
- **Models**: Logistic Regression, Random Forest, Linear SVC
- **Visualization**: Matplotlib, Seaborn, WordCloud

---

## 📊 Exploratory Data Analysis (EDA)

### 1. Text Length Distribution
![Text Length Distribution](plots/text_length.png)

### 2. WordClouds by Category

**Hardware**
![Hardware WordCloud](plots/wordcloud_hardware.png)

**HR Support**
![HR Support WordCloud](plots/wordcloud_hr.png)

**Access**
![Access WordCloud](plots/wordcloud_access.png)

---

## 🔄 Data Preprocessing

- Lowercasing
- Removed punctuation & numbers
- Stopword removal (NLTK)
- Lemmatization (spaCy + NLTK)
- TF-IDF Vectorization (`max_features=12000`, ngrams 1-2)

---

## 🧠 Models Trained

| Model                  | Accuracy | Notes                     |
|------------------------|----------|---------------------------|
| **Logistic Regression**| **~88-90%** | **Best performer**        |
| Random Forest          | ~85%     | Good but slower           |
| Linear SVC             | ~87%     | Fast & competitive        |

**Best Model**: `Logistic Regression` (selected automatically)

### Classification Report (Best Model)

```text
              precision    recall  f1-score   support
     Hardware       0.92      0.93      0.92      2723
   HR Support       0.89      0.91      0.90      2183
        Access       0.87      0.88      0.88      1425
```

## 📉 Confusion Matrix
<img src="plots/confusion_matrix.png" alt="Confusion Matrix">

## 🎯 Feature Importance (Top Words per Class)
**Hardware:** laptop, monitor, printer, cable, wireless, screen, keyboard...

**Access:** password, access, account, rights, confluence, badge...

**HR Support:** timecard, annual leave, leaver, starter, maternity...
(Full list available in the notebook)

### ⚡ Priority Assignment (Hybrid Rule-based)
Python 
def assign_priority(text):

    # High: urgent, asap, production down, outage...

    # Medium: error, failed, issue...

    # Low: others

### Priority Distribution:

High: ~18%
Medium: ~35%
Low: ~47%


## 🚀 How to Run the Project
#### 1. Setup Environment
```bash
git clone https://github.com/jovinryan20/FUTURE_ML_02.git
cd FUTURE_ML_02

```
#### 2. Create virtual environment
```bash
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate
pip install -r requirements.txt
```
#### 3. Run Jupyter Notebook
```bash
jupyter notebook Ticket_Classification_System.ipynb
```
#### 4. Quick Inference
``` Python
from predict import predict_ticket
result = predict_ticket("My laptop is broken and I have an urgent client call")
print(result)
```
**Output:** {'Category': 'Hardware', 'Priority': 'High'}

## 📁 Project Structure
```bash
textsupport-ticket-classifier/
├── data/
│   └── tickets_processed.csv
├── notebooks/
│   └── Ticket_Classification_System.ipynb
├── models/
│   ├── best_ticket_classifier.pkl
│   └── tfidf_vectorizer.pkl
├── plots/                  # All plots
├── requirements.txt
└── README.md

```

## 📈 Results Summary

- Best Accuracy: **89.2%**
- Macro F1-Score: **~0.88**
- Strong performance on dominant classes
- Excellent interpretability with Logistic Regression


## 🔮 Future Improvements

- Fine-tune BERT / RoBERTa

- Multi-label classification

- Automated ticket routing

- Streamlit / Gradio Web Dashboard

- Active Learning (human feedback loop)

<br />

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=60&section=footer" width="100%" />
</p>

<div align="center">

## Let's Connect! 🤝
If you have questions about this classifier or want to collaborate on ML projects:

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jovin-ryan-samuel/)
[![Email](https://img.shields.io/badge/-Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jovinryan20@gmail.com)
[![GitHub](https://img.shields.io/badge/-GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jovinryan20)

---
*Created by **Jovin Ryan Samuel***
</div>
