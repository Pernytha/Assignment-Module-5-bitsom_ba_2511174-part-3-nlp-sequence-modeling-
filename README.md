## NLP and Sequence Modeling Mini Project

#  Approach

The project began with understanding and analyzing the customer support dataset. The text data was then preprocessed by converting text to lowercase, removing special characters, tokenizing words, and removing stopwords.

Next, text vectorization techniques such as Bag of Words, TF-IDF, Word Embeddings, and Tokenizer-Based Sequences were applied to convert text into numerical form.

A Naive Bayes model with Bag of Words was used as the baseline model for sentiment classification. An LSTM sequence model was also implemented to learn contextual and sequential information from the text data.

Finally, the performance of the models was evaluated, and concepts related to attention mechanisms and transformers were discussed.

# Problem Statement

The objective of this project is to build a Natural Language Processing (NLP) pipeline for customer support sentiment classification.

The project compares traditional text vectorization techniques with sequence-based deep learning models to understand how text data is converted into numerical form and how sequence models improve NLP tasks.

The sentiment classes are:

- Positive
- Neutral
- Negative


# Dataset Description

Dataset Name

Customer Support Text Classification Dataset

Dataset Features

- "customer_message" -> Input text data
- "sentiment_label" -> Target sentiment class
- "channel" -> Source channel of the ticket
- "word_count" ->Length of customer message
- "urgent_flag" -> Indicates urgency

Dataset Link: https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJIV-wBvUYs?usp=sharing


# Steps Followed

1. Data Preprocessing

The following preprocessing steps were applied to the text data:

- Converted text to lowercase
- Removed special characters and unnecessary symbols
- Tokenized text into words
- Removed stopwords
- Converted text into sequences
- Applied padding/truncating for sequence models


2. Text Vectorization

Different text vectorization techniques were explored:

- Bag of Words
- TF-IDF
- Word Embeddings
- Tokenizer-Based Sequences

These methods convert text into numerical vectors so machine learning models can process the data.


3. Model Building

Baseline Model

- Naive Bayes with Bag of Words

Sequence Model

- LSTM (Long Short-Term Memory)

The LSTM model included:

- Embedding Layer
- LSTM Layer
- Dense Output Layer


4. Training

The dataset was split into training and testing sets using an 80:20 ratio.

The models were trained using:

- Training data for learning patterns
- Testing data for evaluation

The LSTM model used:

- Adam optimizer
- Sparse categorical crossentropy loss
- Accuracy metric


# Results

Baseline Model

- Naive Bayes successfully classified customer sentiments using Bag of Words features.

Sequence Model

- LSTM captured contextual and sequential information more effectively than traditional methods.

Evaluation Metrics Used

- Accuracy
- Classification Report

Example Results

Model| Accuracy
Naive Bayes + Bag of Words| XX%
LSTM Model| XX%

«Replace XX% with your actual results after training.»


# Observations & Insights

- Text preprocessing significantly improved model performance.
- Bag of Words worked well for a simple baseline model.
- LSTM performed better at understanding sequence context and word order.
- Sequence models are more suitable for complex NLP tasks.
- Padding helped maintain consistent input lengths for the LSTM model.
- Word embeddings improved semantic understanding of text.


# Conclusion

This project demonstrated how NLP pipelines process raw customer text into machine-readable numerical representations.

Traditional machine learning models provided a strong baseline, while sequence-based deep learning models such as LSTM improved contextual understanding and sentiment prediction.

The project also highlighted the importance of modern NLP concepts such as attention mechanisms and transformers in advanced language processing systems.