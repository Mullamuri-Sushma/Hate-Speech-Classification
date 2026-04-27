# Hate-Speech-Classification
A Deep Learning project that performs Hate Speech Detection on Tweets using a Simple Recurrent Neural Network (RNN). The pipeline includes text preprocessing, tokenization, vocabulary creation, sequence padding, and model training without using pre-trained embeddings. The model classifies tweets into hate speech or non-hate speech.

## Problem Statement
The rapid growth of social media platforms has increased the spread of hate speech and offensive content. Manually identifying such content is difficult due to the large volume of data.

This project aims to build a binary classification model that detects whether a tweet contains hate speech or not using a Simple Recurrent Neural Network (RNN). The model processes textual data and learns patterns to classify tweets as hate speech or non-hate speech.

## Data Preprocessing Steps

The raw tweet data is cleaned and prepared using the following steps:

* Convert text to lowercase
* Remove @mentions
* Remove URLs
* Remove special characters and numbers
* Remove extra spaces
* Tokenize text into words
* Convert words into numerical sequences
* Pad sequences to fixed length

## Vocabulary Creation Approach

* Tokenized all tweets into words
* Counted word frequency using Counter
* Selected top 5000 most frequent words
* Created mapping:
  <PAD> = 0
  <OOV> = 1
* Converted each tweet into integer sequences using this vocabulary
  
## Model Architecture

The model is built using a Simple RNN as per constraints:

* Embedding Layer :-
Converts words into dense vectors
* Simple RNN Layer :- 
Captures sequential patterns in text
* Dense Output Layer :-
Uses sigmoid activation for binary classification

## Training Details 
* Loss Function: Binary Crossentropy
* Optimizer: Adam
* Epochs: 10
* Batch Size: 32
* Train-Test Split: 80/20 (Stratified)
* Class imbalance handled using class weights

  ## Final Results

  Accuracy: 93.18%  
  F1 Score: 0.5775  

Confusion Matrix:

[[5659  286]
 [ 150  298]]
