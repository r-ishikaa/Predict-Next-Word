# Next Word Prediction using NLP Deep learning

This project implements **next-word prediction** using deep learning models trained on **Shakespeare’s Hamlet** from NLTK’s Gutenberg corpus.

## 📂 Dataset
- Source: `nltk.corpus.gutenberg`
- Text used: *Shakespeare – Hamlet*

## 🧠 Models Implemented
- **LSTM (Long Short-Term Memory)**
- **GRU (Gated Recurrent Unit)**

Both architectures were trained and compared for performance.

## 📊 Results
- **LSTM Model Accuracy:** ~47%
- **GRU Model Accuracy:** ~64%

The GRU model outperformed the LSTM in this experiment.

## ⚡ Key Notes
- Models were trained for **50 epochs** only.
- Accuracy can be further improved by training for more epochs

## 🚀 Future Improvements
- Train for more epochs to increase accuracy
- Experiment with attention mechanisms
- Use larger or multiple text datasets
- Deploy as an interactive web app for predictions

## 🛠️ Tech Stack
- Python
- NLTK (for dataset)
- TensorFlow / Keras (for modeling)
  
