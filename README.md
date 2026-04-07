# NLP Text Classification Project

## Overview

This project focuses on basic Natural Language Processing (NLP) tasks including data preprocessing and text classification. The goal was to clean and process textual data and apply machine learning techniques to classify news articles into different categories.

## Dataset

The dataset used in this project contains news articles along with their respective categories. It was provided in CSV format and includes text data that required preprocessing before applying any model.

## Steps Performed

### 1. Data Loading

* Loaded dataset using pandas
* Checked structure and columns

### 2. Data Preprocessing

* Removed unnecessary columns
* Cleaned text (lowercasing, removing special characters, etc.)
* Tokenization and basic text normalization

### 3. Feature Extraction

* Converted text data into numerical format using techniques like:

  * Count Vectorization / TF-IDF

### 4. Model Building

* Applied a classification model on processed data
* Trained the model on training dataset
* Evaluated performance on test dataset

### 5. Results

* Model was able to classify text into categories with reasonable accuracy
* Output predictions were compared with actual labels

## Files in Repository

* `218-nlp.ipynb` → Main notebook containing full implementation
* `train.csv` → Training dataset
* `test.csv` → Testing dataset

## How to Run

1. Open the notebook in Jupyter or VS Code
2. Install required libraries:

   ```
   pip install pandas scikit-learn
   ```
3. Run all cells step by step

## Conclusion

This project helped in understanding the complete pipeline of NLP tasks starting from raw text data to building a classification model.

## Author

Ashwini Arude
