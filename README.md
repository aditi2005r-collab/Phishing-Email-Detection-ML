# Phishing-Email-Detection-ML
Machine learning-based phishing email detection using Python, NLP, TF-IDF feature extraction and classification algorithms. Developed during the IICT Summer Internship 2026.
# Phishing Email Detection Using Machine Learning

## Project Overview

This project was developed during my Summer Internship at the Indian Institute of Computing and Technology (IICT), from June to July 2026.

The objective is to classify emails as phishing or legitimate using Machine Learning and Natural Language Processing (NLP) techniques.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn

## Dataset

- Source: Kaggle
- Original dataset: 82,797 email records
- After cleaning: 82,078 records
- Target labels:
  - 0: Legitimate Email
  - 1: Phishing Email
- TF-IDF features: 5,000
- Training and testing split: 80:20

## Project Workflow

1. Dataset collection
2. Missing value and duplicate removal
3. Text preprocessing
4. Stopword removal and stemming
5. TF-IDF feature extraction
6. Training and testing split
7. Machine learning model training
8. Performance evaluation
9. Sample email classification

## Machine Learning Models

- Logistic Regression
- Multinomial Naive Bayes
- Random Forest
- Multi-Layer Perceptron (MLP)

## Model Evaluation

The models were evaluated using accuracy, classification metrics and confusion matrices.

Random Forest achieved the highest recorded accuracy of approximately 98.69% in the original internship experiment.

## Key Features

- Text-based email classification
- Natural Language Processing
- Comparison of four classification algorithms
- Confusion matrix visualization
- Model performance comparison
- Prediction using sample emails

## Repository Contents

- phishing_email_detection.ipynb: Project implementation
- README.md: Project documentation
- .gitignore: Python file exclusions

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Obtain the phishing email dataset from Kaggle.
4. Place phishing_email.csv in the project directory.
5. Open the notebook using Jupyter Notebook.
6. Run the cells sequentially.

## Limitations and Future Improvements

The original internship implementation fits the TF-IDF vectorizer before splitting the dataset. Future improvements will fit the vectorizer only on training data to prevent data leakage and provide a more reliable evaluation.

The project is an educational prototype and is not intended as a production-ready email security system.

## Learning Outcomes

- Understanding the machine learning workflow
- Text preprocessing and feature extraction
- Supervised learning and classification
- Model training and performance evaluation
- Data visualization using Python

## Author

Aditi

B.Tech Electronics and Communication Engineering
Manipal Institute of Technology

Developed during the IICT Summer Internship 2026.
