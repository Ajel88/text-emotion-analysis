# Emotion Analysis with RNN, LSTM and GRU

A comparison of three recurrent architectures — Simple RNN, LSTM and GRU — for binary sentiment classification on the Sentiment140 Twitter dataset with pre-trained GloVe embeddings.

Course project for *Machine Learning* (Autumn 2025), Yunnan University, School of Software and Artificial Intelligence.

## Method

- Data: Sentiment140, 1.6 million labelled tweets (the standard 1.6M CSV), split into training and test sets.
- Text processing: lower-casing, stop-word removal, Snowball stemming, Keras tokenisation and padding.
- Embeddings: 300-dimensional GloVe vectors (`glove.6B.300d`).
- Models: Simple RNN, LSTM and GRU in TensorFlow/Keras, trained in Google Colab.

## Results

From the report (test set):

| Model | Test accuracy | F1 | Trainable parameters |
|---|---|---|---|
| Simple RNN | 79.6% | 0.773 | ~115,000 |
| LSTM | 78.2% | 0.783 | ~260,000 |
| GRU | 78.1% | 0.785 | ~215,000 |

The report also compares training speed (Simple RNN about 86–90 s per epoch, GRU about 290 s, LSTM about 340 s) and discusses the trade-off between parameter count and handling of long-range dependencies.

## Files

- `text_emotion_rnn_lstm_gru.ipynb` — training and evaluation notebook (developed in Colab; adjust the dataset and GloVe paths for local runs).
- `report/` — final report (DOCX) and presentation (PPTX).
- `requirements.txt`

## How to run

```
pip install -r requirements.txt
jupyter notebook text_emotion_rnn_lstm_gru.ipynb
```

The 1.6M-tweet dataset and the GloVe vectors are large and are not committed.

Author: Mugdho Ananda Rabidas