# Sentiment Analysis Model

This project implements a Natural Language Processing (NLP) pipeline to classify sentiments of tweets as positive or negative using machine learning. The model leverages NLTK for preprocessing and Logistic Regression for classification, achieving high precision on real-world tweet data.

---

## Overview
The goal of this project is to analyze social media text (tweets) and automatically determine whether the sentiment is positive or negative.  
It demonstrates the full lifecycle of an NLP model — from data preprocessing to model evaluation — in a simple, reproducible setup.

---

## Tech Stack
- **Languages:** Python  
- **Libraries:** NLTK, NumPy, Pandas, Scikit-learn  
- **Techniques:** Tokenization, Stopword Removal, Stemming, Logistic Regression  
- **Dataset:** NLTK’s `twitter_samples` (5,000 positive + 5,000 negative tweets)

---

## Workflow
1. **Data Loading**  
   Load and split 10,000 tweets into training and test datasets.

2. **Preprocessing**  
   - Tokenize tweets  
   - Remove stopwords and special characters  
   - Apply stemming  
   - Build frequency dictionaries using custom helper functions  

3. **Feature Engineering**  
   Construct feature vectors representing word–label frequencies for supervised learning.

4. **Model Training**  
   Train a Logistic Regression classifier using Scikit-learn on preprocessed features.

5. **Evaluation**  
   Evaluate accuracy, precision, recall, and F1-score on unseen test data.

---

## Results
- **Accuracy:** ~97%  
- **Precision:** 97%  
- **Recall:** 95%  
- **F1 Score:** 96%  

These metrics confirm the model’s strong performance in classifying tweet sentiment effectively.


