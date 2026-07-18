# Sentence Completion using RNN & LSTM

## Overview

This project implements a Sentence Completion (Next Word Prediction) system using Recurrent Neural Networks (RNN) and Long Short-Term Memory (LSTM) networks. The model learns word sequences from text data and predicts the most likely next word given an input sequence.

The project demonstrates how deep learning can be applied to Natural Language Processing (NLP) tasks such as text generation, autocomplete systems, and predictive typing.

---

## Features

* Text preprocessing and tokenization
* Vocabulary creation using Keras Tokenizer
* Sequence generation for training
* Padding of variable-length sequences
* Word embeddings using Embedding Layer
* LSTM-based sequence modeling
* Next-word prediction
* Model saving and loading using `.h5`

---

## Tech Stack

* Python
* TensorFlow / Keras
* NumPy
* Pandas
* Jupyter Notebook

---

## Project Workflow

1. Load text dataset
2. Clean and preprocess text
3. Convert text into sequences
4. Create input-output training pairs
5. Pad sequences to equal length
6. Encode target words
7. Build LSTM model
8. Train model
9. Save trained model
10. Predict next word from user input

---

## Model Architecture

```python
Embedding Layer
↓
LSTM Layer
↓
Dense Layer (Softmax)
```

The Embedding layer converts words into dense vectors, while the LSTM layer captures contextual information from previous words to predict the next word.

---

## Results

The model successfully learns sentence patterns and predicts contextually relevant next words from the training corpus.

Example:

Input:

```
deep learning is
```

Output:

```
powerful
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/sentence-completion-rnn.git
cd sentence-completion-rnn
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

---

## Repository Structure

```text
sentence-completion-rnn/
│
├── sentence_completion.ipynb
├── lstm_model.h5
├── README.md
├── requirements.txt
└── dataset/
```

---

## Future Improvements

* GRU implementation
* Transformer-based language model
* Streamlit web application
* Beam Search decoding
* Larger training datasets
* Deployment using FastAPI

---

## Author

Drupat Kumar

B.Tech Artificial Intelligence & Machine Learning

Machine Learning Engineering Intern

Passionate about Machine Learning, Deep Learning, NLP, and Generative AI.
