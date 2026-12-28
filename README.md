# Sentiment-Analysis-with-RNN-LSTM-and-GRU

Sequence Modelling with RNN, LSTM and GRU

**Problem statement**. A business wants to (A) detect whether a customer review is positive or negative.

**Dataset**
sentiment_sentences.csv: 3,000 review sentences from Amazon, IMDb and Yelp. label 1 = positive, 0 = negative. Source: UCI Sentiment Labelled Sentences (Kotzias et al., 2015).

**Part A: Sentiment Analysis**

1. Clean the text, tokenise, build the vocabulary from training data only, and pad the sequences. Use an 80:20 stratified split.

2. Train a simple RNN, an LSTM and a GRU, each with an embedding layer. 

3. Compare accuracy, F1 and training time. Test five sentences of your own, including one with negation such as “not good”. 
