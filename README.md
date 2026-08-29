# IMDB Sentiment Analysis

NLP pipeline that classifies movie reviews as positive or negative.
Text is cleaned, tokenized, stop-words removed (negation kept),
lemmatized, converted with TF-IDF, then classified.

## Dataset

[IMDB 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)

Download the CSV and save it as `data/reviews.csv` (the data file is gitignored).

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/sentiment_analysis.ipynb
```

The first run will download NLTK data (`punkt`, `stopwords`, `wordnet`).

## Approach

1. EDA (50k reviews, balanced labels, HTML tags in text)
2. Clean HTML, lowercase
3. Tokenize, remove stop words but keep `not` / `no` / `nor`
4. Lemmatize
5. Train/test split (stratified), then TF-IDF (`max_features=5000`, fit on train only)
6. Multinomial Naive Bayes and Linear SVM
7. Predict on new review strings with the same preprocessing

## Results (test set, 10,000 reviews)

| Model | Accuracy | Precision (positive) | Recall (positive) |
|---|---|---|---|
| Naive Bayes | 0.855 | 0.849 | 0.865 |
| Linear SVM | 0.883 | 0.877 | 0.891 |

Linear SVM is the better model. Accuracy is valid here because the classes are balanced.
