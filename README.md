# Next Word Prediction using LSTM (TensorFlow & Keras)

This project implements a **Next Word Prediction model** using **Long Short-Term Memory (LSTM)** networks. The model is trained on **Shakespeare’s *Hamlet*** and learns to predict the most likely next word given a sequence of previous words.

The goal of this project is to demonstrate how deep learning models can understand sequential text patterns and generate language-based predictions.

---

## 📌 Project Overview

Natural Language Processing (NLP) models rely heavily on understanding word order and context. In this project:

- Text data is tokenized and converted into numerical sequences
- N-gram input sequences are generated
- A deep LSTM-based neural network is trained to predict the next word
- Early stopping is used to prevent overfitting and improve generalization

The trained model achieves **~75% training accuracy** on the dataset.

---

## 📚 Dataset

- **Source:** Shakespeare – *Hamlet*
- **Type:** Literary text corpus
- **Usage:** Model is trained on line-by-line text sequences extracted from the play

---

## 🧠 Model Architecture

- **Embedding Layer**
  - Converts word indices into dense vector representations
- **LSTM Layer (150 units)**
  - Captures long-term dependencies in word sequences
- **Dropout Layer (0.2)**
  - Reduces overfitting
- **LSTM Layer (100 units)**
  - Further refines sequence understanding
- **Dense Output Layer**
  - Softmax activation to predict the next word from the full vocabulary

---

## ⚙️ Training Details

- **Loss Function:** Categorical Crossentropy  
- **Optimizer:** Adam  
- **Metrics:** Accuracy  
- **Early Stopping:** Enabled (monitors validation loss)  
- **Final Accuracy:** ~75%  

---

## 🚀 Features

- Text tokenization using Keras `Tokenizer`
- N-gram sequence generation
- Padding for uniform sequence length
- One-hot encoding of target words
- Early stopping for efficient training
- Probabilistic next-word prediction

---

## 🛠 Tech Stack

- Python  
- TensorFlow / Keras  
- NumPy  

---

## 📈 Future Improvements

- Use larger Shakespeare corpus
- Implement beam search for better text generation
- Switch to `sparse_categorical_crossentropy` for memory efficiency
- Add inference script for interactive text generation

---

## 📜 Acknowledgements

- William Shakespeare for *Hamlet*
- TensorFlow & Keras documentation

---

⭐ If you found this project useful, feel free to star the repository!
