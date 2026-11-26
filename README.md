# Restaurant Review Sentiment Classification using Naive Bayes

## Project Overview

This project focuses on building a Machine Learning model to classify restaurant reviews as **Positive or Negative** using Natural Language Processing (NLP) and the Naive Bayes classification algorithm.

The main objective is to understand customer sentiment from textual reviews and automatically predict whether a review expresses a positive or negative opinion.

## Problem Statement

Manually analyzing a large number of customer reviews can be time-consuming. This project uses NLP and Machine Learning techniques to automate sentiment classification and help understand customer feedback.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK (if used in preprocessing)
- Scikit-learn
- CountVectorizer
- TfidfVectorizer
- Multinomial Naive Bayes
- Pickle
- Gradio

## Project Workflow

1. **Data Loading:** Loaded the restaurant review dataset containing review text and sentiment labels.
2. **Exploratory Data Analysis:** Examined the dataset, checked missing values, duplicates, and class distribution.
3. **Text Preprocessing:** Cleaned the review text to prepare it for model training.
4. **Train-Test Split:** Divided the dataset into training and testing sets.
5. **Text Vectorization:** Converted textual reviews into numerical features using:
   - CountVectorizer (Bag of Words)
   - TfidfVectorizer (TF-IDF)
6. **Model Building:** Trained Multinomial Naïve Bayes classifiers using both vectorization techniques.
7. **Model Evaluation:** Evaluated model performance using classification metrics and confusion matrices.
8. **Cross-Validation:** Used Cross-Validation to assess model performance across multiple data folds.
9. **Model Comparison:** Compared CountVectorizer and TF-IDF approaches.
10. **Deployment:** Prepared the trained model for sentiment prediction through a Gradio interface.

## Algorithms and Techniques

### 1. CountVectorizer

Converts text into numerical features based on word frequency.

### 2. TF-IDF Vectorizer

Converts text into numerical features based on the importance of words in the dataset.

### 3. Multinomial Naive Bayes

A probabilistic classification algorithm based on Bayes' Theorem, commonly used for text classification.

## Evaluation Metrics

- Accuracy
- Precision
- Confusion Matrix
- Cross-Validation Score

## Key Learnings

- Understanding NLP and text preprocessing.
- Converting text data into numerical features.
- Understanding the difference between CountVectorizer and TF-IDF.
- Implementing Multinomial Naïve Bayes.
- Evaluating classification models using different metrics.
- Applying Cross-Validation.
- Building a sentiment prediction application.

## Future Improvements

- Experiment with additional classification algorithms.
- Improve text preprocessing.
- Explore advanced NLP techniques.
- Enhance the user interface and deployment.

## Conclusion

This project provided practical experience in Natural Language Processing and Machine Learning. It helped me understand how textual data can be converted into numerical features and used to build a sentiment classification model using Naïve Bayes.
