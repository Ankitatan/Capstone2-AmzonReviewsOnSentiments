# Amazon Reviews Sentiment Analysis using LSTM

## 📌 Project Overview

Customer reviews contain valuable insights into how users perceive products and services. However, analyzing thousands of unstructured reviews manually is time-consuming and difficult to scale.

This project applies **Natural Language Processing (NLP)** and **Deep Learning** techniques to perform sentiment analysis on Amazon customer reviews. The objective is to build a predictive model capable of classifying review sentiment from textual data while exploring challenges such as **text preprocessing, class imbalance, feature representation, and model performance**.

The project uses an **LSTM (Long Short-Term Memory) neural network**, a type of recurrent neural network designed to capture sequential dependencies in text.

---

## 🎯 Objectives

* Perform exploratory analysis of Amazon customer reviews.
* Clean and preprocess unstructured review text.
* Convert textual data into numerical representations suitable for machine learning.
* Analyze the distribution of sentiment classes.
* Address **class imbalance** in the dataset.
* Build an **LSTM-based sentiment classification model**.
* Evaluate model performance using appropriate classification metrics.
* Analyze important patterns and features influencing sentiment predictions.

---

## 🧠 Problem Statement

Given the text of an Amazon customer review, predict the sentiment associated with the review.

The project focuses on transforming raw customer feedback into actionable sentiment information that can help businesses understand customer satisfaction and identify areas requiring improvement.

### Business Applications

Sentiment analysis can help e-commerce businesses:

* Monitor customer satisfaction.
* Identify frequently reported product issues.
* Detect negative customer experiences.
* Understand positive product attributes.
* Track changes in customer perception.
* Support product and customer-service decisions.

---

## 🗂️ Project Workflow

```text
Amazon Reviews Dataset
        ↓
Data Loading
        ↓
Exploratory Data Analysis
        ↓
Text Cleaning & Preprocessing
        ↓
Tokenization
        ↓
Sequence Generation
        ↓
Padding
        ↓
Train / Test Split
        ↓
Class Imbalance Handling
        ↓
LSTM Model
        ↓
Model Training
        ↓
Evaluation
        ↓
Sentiment Prediction
```

---

## 🔍 Methodology

### 1. Exploratory Data Analysis

The dataset is examined to understand:

* Review distribution
* Sentiment distribution
* Text characteristics
* Class imbalance
* Frequently occurring terms
* Relationship between review characteristics and sentiment

### 2. Text Preprocessing

The review text is processed before being supplied to the neural network.

Typical NLP preprocessing includes:

* Handling missing values
* Cleaning unnecessary characters
* Normalizing text
* Tokenization
* Converting text into sequences
* Padding sequences to a consistent length

### 3. Handling Class Imbalance

Sentiment datasets can contain significantly different numbers of observations across classes.

The project therefore investigates techniques for dealing with **imbalanced sentiment classes** so that the model does not become overly biased toward the majority class.

### 4. LSTM Model

An **LSTM neural network** is used for sentiment classification.

LSTM networks are particularly useful for sequential data because they can retain relevant information across a sequence while reducing some of the limitations associated with traditional recurrent neural networks.

The model architecture includes an NLP sequence-processing pipeline followed by neural-network layers for sentiment prediction.

### 5. Model Evaluation

The trained model is evaluated using classification metrics such as:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

These metrics provide a more complete view of model performance, particularly when the dataset contains class imbalance.

---

## 🛠️ Technologies Used

| Category          | Tools / Technologies      |
| ----------------- | ------------------------- |
| Programming       | Python                    |
| Data Manipulation | Pandas, NumPy             |
| Visualization     | Matplotlib, Seaborn       |
| NLP               | NLTK / Text Preprocessing |
| Machine Learning  | Scikit-learn              |
| Deep Learning     | TensorFlow / Keras        |
| Model             | LSTM                      |
| Development       | Jupyter Notebook          |
| Version Control   | Git / GitHub              |

---

## 📁 Repository Structure

```text
Capstone2-AmzonReviewsOnSentiments/
│
├── Capstone_LSTM_Sentiment_Analysis.ipynb
├── password - ecommerceamazon.pdf
├── LICENSE
└── README.md
```

---

## 📊 Key Learning Outcomes

Through this project, I developed practical experience in:

* Natural Language Processing
* Text preprocessing and tokenization
* Sequence modelling
* LSTM-based deep learning
* Sentiment classification
* Handling imbalanced datasets
* Model evaluation
* Feature analysis
* Translating unstructured customer feedback into analytical insights

---

## 💡 Why LSTM?

Traditional machine-learning approaches often rely on manually engineered or aggregated text features.

LSTM models can process text as a sequence and learn contextual relationships between words. This makes them useful for sentiment-analysis tasks where the order and context of words can influence the meaning of a review.

---

## 🚀 Future Improvements

Potential extensions to this project include:

* Compare LSTM with GRU and Bidirectional LSTM.
* Implement pretrained transformer models such as BERT.
* Perform hyperparameter optimization.
* Use word embeddings such as Word2Vec or GloVe.
* Build an interactive Streamlit sentiment-analysis application.
* Add explainability techniques to identify words influencing predictions.
* Deploy the final model as an API or web application.
* Monitor sentiment trends across products and time.

---

## 📄 Project Documentation

The repository also contains the project documentation/report:

`password - ecommerceamazon.pdf`

---

## 👩‍💻 Author

**Ankita Taneja**

Data Analyst | Data Science Professional

* GitHub: https://github.com/Ankitatan
* LinkedIn: https://www.linkedin.com/in/ankita-taneja-390613396/

---

## 📜 License

This project is licensed under the **MIT License**.

Copyright © 2025 Ankita Taneja.
