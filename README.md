# Twitter Sentiment Analysis using Machine Learning  

This project focuses on performing sentiment analysis on Twitter data using machine learning techniques. It aims to classify tweets as either **positive** or **negative** sentiment based on their textual content.  

## Prerequisites  
Before running the code, ensure you have the following installed:  
- Python 3.x  
- Jupyter Notebook or any Python IDE  
- Required Python libraries:  
  - NumPy  
  - Pandas  
  - Seaborn  
  - Matplotlib  
  - NLTK  
  - Scikit-learn  
  - WordCloud  

## Dataset  
The dataset used in this project is: **`training.1600000.processed.noemoticon.csv`**.  
It contains the following columns:  
- `target`: Sentiment label (**0 = negative, 4 = positive**)  
- `ids`: Tweet ID  
- `date`: Date of the tweet  
- `flag`: Flag (not used)  
- `user`: User who posted the tweet  
- `text`: The tweet's text content  

## Data Preprocessing  
- Removed irrelevant columns.  
- Cleaned text (URLs, emojis, mentions replaced with placeholders).  
- Applied **lemmatization** and **stopword removal**.  
- Tokenized text for modeling.  

## Exploratory Data Analysis (EDA)  
- Visualized sentiment label distribution.  
- Generated **word clouds** for positive and negative tweets.  

## Model Building  
Trained and evaluated the following models:  
1. Logistic Regression  
2. Linear Support Vector Classifier (LinearSVC)  
3. Bernoulli Naive Bayes (BernoulliNB)  

## Model Evaluation  
- Metrics: **Precision, Recall, F1-score, Confusion Matrix**  
- **Logistic Regression** gave the best performance with ~82% accuracy.  

## Saving Models  
- Saved trained models using **pickle**:  
  - Vectorizer  
  - Logistic Regression  
  - BernoulliNB  

## Predicting Sentiments  
A prediction script is provided to classify user-input tweets using the trained Logistic Regression model.  

---
