# IMDB-Movie-Reviews-Sentiment-Analysis

**Project Overview**

This project focuses on binary sentiment classification of movie reviews using the IMDB 50K Movie Reviews Dataset. The goal is to predict whether a given review expresses a positive or negative sentiment using Natural Language Processing (NLP) and machine learning models.

**Dataset Source and Description**

  •	Dataset Source - Kaggle
  
  •	Dataset Name - IMDB Dataset of 50K Movie Reviews
  
  •	Dataset link - https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews
  
  •	Total Reviews - 50,000
  
  •	Classes - Positive, Negative
  
Each review is labelled based on sentiment polarity, making the dataset suitable for supervised text classification.

**Objective**

To build and evaluate machine learning models that accurately classify movie reviews into positive or negative sentiments, and identify the most reliable model using performance metrics and cross-validation.

**Methodology**

**1. Data Preprocessing**
•	Removed special characters, and numbers
•	Converted text to lowercase
•	Tokenization and stopword removal
•	Lemmatization to normalize words
•	Label encoding of sentiment classes

**2. Feature Engineering**
•	TF-IDF Vectorization with unigrams, bigrams and n-grams
•	Limited feature size to reduce dimensionality
•	Prevented data leakage by fitting vectorizers only on training data

**3. Models Trained**
•	Logistic Regression
•	Linear SVM (LinearSVC)
•	Multinomial Naive Bayes
•	SGD Classifier
•	Passive Aggressive Classifier

**Final Model Selection**

Logistic Regression was selected as the final model due to:
  •	Highest test and cross-validation accuracy
  •	Low variance across folds
  •	Balanced precision and recall
  •	Strong suitability for high-dimensional TF-IDF features.

**Conclusion**

The project demonstrates that linear models combined with TF-IDF features are highly effective for sentiment analysis. Logistic Regression provided the most stable and accurate results, making it a reliable choice for large-scale text classification problems.

