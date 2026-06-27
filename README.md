# Dual-Layered Semantic Psycho-Linguistic Fake News Detection

## Overview

This repository contains the implementation of a **Dual-Layered Semantic Psycho-Linguistic Framework** for detecting fake financial news. The framework integrates semantic feature extraction, psycho-linguistic analysis, contextual topic modeling, optimization techniques, and deep learning to accurately classify financial news headlines as **Real** or **Fake**.

The proposed methodology consists of four major stages:

* **Dual-Layered Feature Extraction**

  * Macro-Level Semantic Analysis using TF-IDF
  * Micro-Level Psycho-Linguistic Analysis using TextBlob
* **Contextual Weight Assignment**

  * Latent Dirichlet Allocation (LDA)
  * Knowledge Graph Attention-based CNN (KGA-CNN)
* **G-Bay Hippopotamus Optimization Framework**

  * Genetic Algorithm (GA)
  * Bayesian Optimization (BO)
  * Hippopotamus Optimization (HO)
* **Classification**

  * KGA-CNN with optimized feature representation

The framework is specifically designed for **financial fake news detection** by combining textual semantics, linguistic characteristics, contextual credibility, and optimization-driven learning.

---

# Proposed Framework

```
Financial News Headlines
           │
           ▼
     Data Preprocessing
           │
           ▼
 ┌─────────────────────────────┐
 │ Dual-Layered Analysis       │
 ├─────────────────────────────┤
 │ Macro Semantic Analysis     │
 │ • TF-IDF                    │
 │                             │
 │ Micro Psycho-Linguistic     │
 │ • Sentence Complexity       │
 │ • Word Length               │
 │ • Polarity                  │
 │ • Subjectivity              │
 └─────────────────────────────┘
           │
           ▼
 Contextual Weight Assignment
           │
      LDA Topic Modeling
           │
      Knowledge Weighting
           │
           ▼
 G-Bay Hippopotamus Optimization
           │
 ┌─────────────────────────────┐
 │ Genetic Algorithm           │
 │ Bayesian Optimization       │
 │ Hippopotamus Optimization   │
 └─────────────────────────────┘
           │
           ▼
      KGA-CNN Classifier
           │
           ▼
     Real / Fake Prediction
```

---

# Features

* Text preprocessing using NLTK
* TF-IDF semantic representation
* Semi-supervised pseudo-label generation
* Psycho-linguistic feature extraction
* Latent Dirichlet Allocation (LDA)
* Genetic Algorithm based feature selection
* Bayesian hyperparameter optimization
* Hippopotamus Optimization
* KGA-CNN classifier
* Fake news prediction
* Visualization of model performance

---

# Dataset

The implementation uses a financial news headline dataset containing two columns:

| Column   | Description             |
| -------- | ----------------------- |
| headline | Financial news headline |
| label    | Fake or Real            |

Example

| headline                            | label |
| ----------------------------------- | ----- |
| Company declares quarterly dividend | Real  |
| Guaranteed stock profits tomorrow   | Fake  |

---

# Methodology

## 1. Data Preprocessing

* Remove punctuation
* Remove numbers
* Convert to lowercase
* Tokenization
* Stop-word removal
* Lemmatization

---

## 2. Dual-Layered Feature Extraction

### Macro-Level Semantic Analysis

* TF-IDF
* Keyword extraction
* Semantic weighting

### Micro-Level Psycho-Linguistic Analysis

TextBlob extracts

* Average sentence length
* Average word length
* Sentiment polarity
* Subjectivity score

---

## 3. Contextual Weight Assignment

Latent Dirichlet Allocation (LDA)

* Topic discovery
* Topic distribution
* Context modeling

Knowledge Graph Attention CNN

* Context-aware weighting
* Credibility-aware feature representation

---

## 4. Optimization Framework

### Genetic Algorithm

* Feature subset selection

### Bayesian Optimization

* Hyperparameter tuning

### Hippopotamus Optimization

* Global optimization
* Exploration
* Exploitation

---

## 5. Classification

Optimized features are passed into the proposed

**Knowledge Graph Attention Convolutional Neural Network (KGA-CNN)**

Output classes

* Fake
* Real

---

# Technologies Used

* Python
* TensorFlow/Keras
* Scikit-learn
* NLTK
* TextBlob
* DEAP
* Scikit-Optimize
* NumPy
* Pandas
* Matplotlib
* Seaborn
* WordCloud

---

# Installation

Clone the repository

```bash
git clone https://github.com/username/Dual-Layered-Semantic-PsychoLinguistic-FakeNews-Detection.git
```

Move into the project directory

```bash
cd Dual-Layered-Semantic-PsychoLinguistic-FakeNews-Detection
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# Run the Project

```bash
python main.py
```

---

# Output

The implementation generates

* Training Accuracy
* Validation Accuracy
* Loss Curve
* Precision
* Recall
* F1-score
* Topic Visualization
* Word Cloud
* Polarity vs Subjectivity Plot
* Confusion Matrix
* Topic Distribution Heatmap
* Fake/Real News Prediction

---

# Performance Metrics

The proposed framework evaluates

* Accuracy
* Precision
* Recall
* F1-score
* AUC-ROC
* False Positive Rate (FPR)
* False Negative Rate (FNR)
* Cross Entropy Loss
* Readability
* Newsworthiness

---

# Example Prediction

Input

```
Internet Explorer shutdown to cause Japan problems for months
```

Output

```
Predicted Label : Real
```

---

# Requirements

```
Python >= 3.10

tensorflow
numpy
pandas
scikit-learn
matplotlib
seaborn
textblob
nltk
deap
scikit-optimize
wordcloud
```

---

# Citation

If you use this repository in your research, please cite:

```
Dual-Layered Semantic Psycho-Linguistic Framework with Contextual Weight Assignment and G-Bay Hippopotamus Optimization for Financial Fake News Detection.
```

---

# License

This project is intended for academic and research purposes.

---

# Author

**Your Name**

Department of Computer Science and Engineering

Research Area:

* Artificial Intelligence
* Natural Language Processing
* Fake News Detection
* Deep Learning
* Financial Text Analytics
