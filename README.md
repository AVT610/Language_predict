# Language Detection and Translation

This project implements a language detection model using Machine Learning, with the additional capability to translate detected text to English.

## Features

- Language detection using Multinomial Naive Bayes classifier
- Confidence scores for language predictions
- Automatic translation to English
- Interactive command-line interface

## Requirements

- Python 3.x
- pandas
- numpy
- scikit-learn
- googletrans==3.1.0a0

## Dataset

The model uses a dataset (`language.csv`) containing text samples in various languages.

## Usage

1. Run the Jupyter notebook `language_detection.ipynb`
2. Enter text in any language when prompted
3. The model will:
   - Detect the language
   - Show confidence score
   - Provide English translation (if text is not in English)

## Model Performance

The model uses:
- CountVectorizer for text feature extraction
- Multinomial Naive Bayes classifier
- Train-test split of 67%-33%