# IMDB Sentiment Analysis

NLP pipeline that classifies movie reviews as positive or negative.

Text is cleaned, tokenized, stop-words removed (negation kept),

lemmatized, converted with TF-IDF, then classified.

## Dataset

[IMDB 50K Movie Reviews]([https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews))

Download the CSV, save it as `data/reviews.csv`.

## How to run

```bash

pip install -r requirements.txt

jupyter notebook notebooks/sentiment_analysis.ipynb