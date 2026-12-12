# Project Overview

## 1. Introduction

DESENT (Instagram Sentiment Analysis Platform) is a web-based application developed using Python to analyze public opinions expressed through Instagram comments.

The system applies Natural Language Processing (NLP) and Machine Learning techniques to identify the sentiment contained in textual comments.

DESENT is designed to transform unstructured comment data into structured information that can be used to understand audience responses and support data-driven decisions.

## 2. Background

Instagram is widely used as a platform for communication, marketing, promotion, and information sharing.

Comments posted by users contain valuable information about audience satisfaction, criticism, expectations, and opinions.

However, analyzing large volumes of comments manually can be time-consuming and inefficient.

DESENT addresses this challenge by providing automated sentiment classification and interactive data visualization.

## 3. Project Objectives

The main objectives are:

1. Automate sentiment classification of Instagram comments.
2. Identify positive, negative, and neutral opinions.
3. Analyze audience responses to individual posts.
4. Discover frequently discussed words and topics.
5. Present analytical results through interactive dashboards.
6. Support evaluation of machine learning models.
7. Provide downloadable reports for further analysis.

## 4. Main Features

### Sentiment Classification
Classifies comments into Positive, Negative, and Neutral.

### Data Import
Supports comment datasets in CSV and Excel formats.

### Text Processing
Performs text cleaning, normalization, stopword removal, and stemming.

### Model Training
Compares multiple machine learning algorithms.

### Post Analysis
Displays sentiment distribution and performance for individual posts.

### Keyword Analysis
Identifies frequently occurring words in comments.

### Model Evaluation
Displays performance metrics and classification results.

### Report Export
Allows analysis results to be exported for documentation and further processing.

## 5. Target Users

DESENT may support:

- Digital marketing analysts.
- Social media administrators.
- Business owners.
- Researchers and students.
- Content creators.
- Data analysts.

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | Web application framework |
| Pandas | Data processing |
| NumPy | Numerical operations |
| NLTK | Natural language processing utilities |
| Sastrawi | Indonesian stemming |
| Scikit-learn | Machine learning |
| Plotly | Interactive visualization |
| Openpyxl | Excel processing |
| Joblib | Model serialization |

## 7. Project Limitations

The current version has several limitations:

- Analysis depends on the quality of the imported dataset.
- Model performance depends on the quantity and quality of labeled training data.
- The initial sample dataset is intended for functional testing, not representative performance measurement.
- Sarcasm, slang, abbreviations, and contextual meanings may affect classification accuracy.
- Direct Instagram API integration is not yet part of the current dataset-import workflow.

## 8. Expected Benefits

DESENT is expected to help users:

- Understand audience sentiment.
- Identify negative feedback.
- Discover frequently discussed topics.
- Compare responses across posts.
- Support social media evaluation.
- Present data in a more understandable format.

---

**Project Name:** DESENT  
**Category:** Natural Language Processing / Machine Learning  
**Platform:** Web Application