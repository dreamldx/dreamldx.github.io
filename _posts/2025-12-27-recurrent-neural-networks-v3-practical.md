---
layout: post
title: "Recurrent Neural Networks: A Hands-On Implementation Guide"
date: 2025-12-27
categories: [deep-learning, neural-networks, machine-learning, AI, tutorial]
tags: [rnn, lstm, gru, pytorch, tensorflow, keras, implementation, code, tutorial, practical]
---

# Recurrent Neural Networks: A Hands-On Implementation Guide

## Introduction

This guide takes a practical, code-first approach to understanding Recurrent Neural Networks (RNNs). Instead of diving deep into theory first, we'll build working models, see them in action, and understand the concepts through implementation.

By the end of this guide, you'll have implemented:
- Basic RNN from scratch
- LSTM and GRU models
- Text generation system
- Sentiment analyzer
- Time series predictor
- Sequence-to-sequence translator

Let's get our hands dirty with code!

## Setup: Getting Your Environment Ready

### Installation

```bash
# Create virtual environment
python -m venv rnn_env
source rnn_env/bin/activate  # On Windows: rnn_env\Scripts\activate

# Install PyTorch
pip install torch torchvision torchaudio

# Install TensorFlow (optional)
pip install tensorflow

# Install utilities
pip install numpy pandas matplotlib seaborn scikit-learn

# Install NLP tools
pip install nltk spacy

# Install Jupyter for interactive development
pip install jupyter notebook
```

### Verify Installation

```python
import torch
import tensorflow as tf
import numpy as np

print(f"PyTorch version: {torch.__version__}")
print(f"TensorFlow version: {tf.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
```

## Project 1: Basic RNN From Scratch

Let's build a character-level language model that learns to generate text.

### Step 1: Data Preparation

```python
import numpy as np
import torch
import torch.nn as nn

# Sample text (you can use any text file)
text = """
Deep learning is a subset of machine learning. Machine learning is about
creating algorithms that can learn from data. Deep learning uses neural
networks with multiple layers.
""".lower()

# Create character mappings
chars = sorted(list(set(text)))
char_to_idx = {ch: i for i, ch in enumerate(chars)}
idx_to_char = {i: ch for i, ch in enumerate(chars)}

vocab_size = len(chars)
print(f"Vocabulary size: {vocab_size}")
print(f"Characters: {chars}")

# Encode the text
encoded_text = [char_to_idx[ch] for ch in text]
print(f"Text length: {len(encoded_text)}")
```

### Step 2: Create Training Data

```python
def create_sequences(encoded_text, seq_length):
    """Create input-output pairs for training"""
    X, y = [], []

    for i in range(len(encoded_text) - seq_length):
        # Input: seq_length characters
        sequence = encoded_text[i:i + seq_length]
        # Output: next character
        label = encoded_text[i + seq_length]

        X.append(sequence)
        y.append(label)

    return np.array(X), np.array(y)

# Create sequences
seq_length = 30
X, y = create_sequences(encoded_text, seq_length)

print(f"Number of training sequences: {len(X)}")
print(f"Input shape: {X.shape}")
print(f"Output shape: {y.shape}")

# Example sequence
sample_idx = 0
print(f"\nInput: {''.join([idx_to_char[i] for i in X[sample_idx]])}")
print(f"Output: {idx_to_char[y[sample_idx]]}")
```

### Step 3: Build the RNN Model

```python
class CharRNN(nn.Module):
    def __init__(self, vocab_size, embedding_dim, hidden_dim, num_layers):
        super(CharRNN, self).__init__()

        self.hidden_dim = hidden_dim
        self.num_layers = num_layers

        # Embedding layer
        self.embedding = nn.Embedding(vocab_size, embedding_dim)

        # RNN layer
        self.rnn = nn.RNN(
            embedding_dim,
            hidden_dim,
            num_layers,
            batch_first=True
        )

        # Output layer
        self.fc = nn.Linear(hidden_dim, vocab_size)

    def forward(self, x, hidden=None):
        # x shape: (batch_size, seq_length)

        # Embed characters
        embedded = self.embedding(x)
        # embedded shape: (batch_size, seq_length, embedding_dim)

        # Pass through RNN
        if hidden is None:
            output, hidden = self.rnn(embedded)
        else:
            output, hidden = self.rnn(embedded, hidden)
        # output shape: (batch_size, seq_length, hidden_dim)

        # Take last output
        output = output[:, -1, :]
        # output shape: (batch_size, hidden_dim)

        # Project to vocabulary
        output = self.fc(output)
        # output shape: (batch_size, vocab_size)

        return output, hidden

    def init_hidden(self, batch_size):
        return torch.zeros(self.num_layers, batch_size, self.hidden_dim)

# Create model
model = CharRNN(
    vocab_size=vocab_size,
    embedding_dim=32,
    hidden_dim=128,
    num_layers=2
)

print(model)
print(f"\nTotal parameters: {sum(p.numel() for p in model.parameters())}")
```

### Step 4: Training Loop

```python
import torch.optim as optim

# Convert data to PyTorch tensors
X_tensor = torch.LongTensor(X)
y_tensor = torch.LongTensor(y)

# Create data loader
from torch.utils.data import TensorDataset, DataLoader

dataset = TensorDataset(X_tensor, y_tensor)
batch_size = 32
dataloader = DataLoader(dataset, batch_size=batch_size, shuffle=True)

# Loss and optimizer
criterion = nn.CrossEntropyLoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# Training function
def train_epoch(model, dataloader, criterion, optimizer):
    model.train()
    total_loss = 0

    for batch_X, batch_y in dataloader:
        # Forward pass
        optimizer.zero_grad()
        output, _ = model(batch_X)

        # Calculate loss
        loss = criterion(output, batch_y)

        # Backward pass
        loss.backward()

        # Clip gradients to prevent exploding gradients
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=5.0)

        # Update weights
        optimizer.step()

        total_loss += loss.item()

    return total_loss / len(dataloader)

# Train the model
num_epochs = 50

for epoch in range(num_epochs):
    avg_loss = train_epoch(model, dataloader, criterion, optimizer)

    if (epoch + 1) % 10 == 0:
        print(f"Epoch [{epoch+1}/{num_epochs}], Loss: {avg_loss:.4f}")
```

### Step 5: Text Generation

```python
def generate_text(model, start_text, length=100, temperature=1.0):
    """Generate text using the trained model"""
    model.eval()

    # Encode start text
    current_seq = [char_to_idx[ch] for ch in start_text.lower()]
    generated_text = start_text

    with torch.no_grad():
        for _ in range(length):
            # Prepare input
            x = torch.LongTensor(current_seq[-seq_length:]).unsqueeze(0)

            # Get prediction
            output, _ = model(x)

            # Apply temperature
            output = output / temperature

            # Sample from distribution
            probs = torch.softmax(output, dim=-1)
            predicted_idx = torch.multinomial(probs, 1).item()

            # Add to generated text
            predicted_char = idx_to_char[predicted_idx]
            generated_text += predicted_char

            # Update current sequence
            current_seq.append(predicted_idx)

    return generated_text

# Generate text
start_text = "deep learning"
generated = generate_text(model, start_text, length=200, temperature=0.8)
print(f"\nGenerated text:\n{generated}")
```

## Project 2: LSTM for Sentiment Analysis

Let's build a sentiment classifier for movie reviews.

### Step 1: Load and Prepare Data

```python
from sklearn.model_selection import train_test_split
import re

# Sample dataset (in practice, use IMDB dataset)
reviews = [
    ("This movie was amazing and wonderful!", 1),
    ("Terrible film, waste of time", 0),
    ("Best movie I've ever seen", 1),
    ("Boring and predictable", 0),
    ("Absolutely loved it!", 1),
    ("Worst movie ever made", 0),
    # Add more reviews here
]

# Preprocessing function
def preprocess_text(text):
    """Clean and tokenize text"""
    text = text.lower()
    text = re.sub(r'[^a-zA-Z\s]', '', text)
    return text.split()

# Build vocabulary
def build_vocab(reviews, max_vocab_size=5000):
    """Build vocabulary from reviews"""
    word_freq = {}

    for text, _ in reviews:
        words = preprocess_text(text)
        for word in words:
            word_freq[word] = word_freq.get(word, 0) + 1

    # Sort by frequency
    sorted_words = sorted(word_freq.items(), key=lambda x: x[1], reverse=True)

    # Create mappings (reserve 0 for padding, 1 for unknown)
    word_to_idx = {"<PAD>": 0, "<UNK>": 1}
    for word, _ in sorted_words[:max_vocab_size-2]:
        word_to_idx[word] = len(word_to_idx)

    return word_to_idx

# Encode reviews
def encode_reviews(reviews, word_to_idx, max_length=50):
    """Convert reviews to sequences of integers"""
    encoded_reviews = []
    labels = []

    for text, label in reviews:
        words = preprocess_text(text)

        # Convert to indices
        encoded = [word_to_idx.get(word, word_to_idx["<UNK>"]) for word in words]

        # Pad or truncate
        if len(encoded) < max_length:
            encoded = encoded + [0] * (max_length - len(encoded))
        else:
            encoded = encoded[:max_length]

        encoded_reviews.append(encoded)
        labels.append(label)

    return np.array(encoded_reviews), np.array(labels)

# Prepare data
word_to_idx = build_vocab(reviews)
X, y = encode_reviews(reviews, word_to_idx)

print(f"Vocabulary size: {len(word_to_idx)}")
print(f"Number of reviews: {len(X)}")
```

### Step 2: Build LSTM Model

```python
class SentimentLSTM(nn.Module):
    def __init__(self, vocab_size, embedding_dim, hidden_dim, output_dim, n_layers, dropout):
        super(SentimentLSTM, self).__init__()

        # Embedding layer
        self.embedding = nn.Embedding(vocab_size, embedding_dim, padding_idx=0)

        # LSTM layer
        self.lstm = nn.LSTM(
            embedding_dim,
            hidden_dim,
            num_layers=n_layers,
            batch_first=True,
            dropout=dropout if n_layers > 1 else 0,
            bidirectional=True
        )

        # Dropout
        self.dropout = nn.Dropout(dropout)

        # Fully connected layer (note: hidden_dim * 2 for bidirectional)
        self.fc = nn.Linear(hidden_dim * 2, output_dim)

        # Activation
        self.sigmoid = nn.Sigmoid()

    def forward(self, text):
        # text shape: (batch_size, seq_length)

        # Embed
        embedded = self.embedding(text)
        # embedded shape: (batch_size, seq_length, embedding_dim)

        # LSTM
        lstm_out, (hidden, cell) = self.lstm(embedded)
        # lstm_out shape: (batch_size, seq_length, hidden_dim * 2)

        # Concatenate final forward and backward hidden states
        hidden = torch.cat((hidden[-2,:,:], hidden[-1,:,:]), dim=1)
        # hidden shape: (batch_size, hidden_dim * 2)

        # Dropout
        hidden = self.dropout(hidden)

        # Output
        output = self.fc(hidden)
        output = self.sigmoid(output)

        return output.squeeze()

# Create model
model = SentimentLSTM(
    vocab_size=len(word_to_idx),
    embedding_dim=100,
    hidden_dim=256,
    output_dim=1,
    n_layers=2,
    dropout=0.5
)

print(model)
```

### Step 3: Training

```python
# Prepare data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# Convert to tensors
X_train_tensor = torch.LongTensor(X_train)
y_train_tensor = torch.FloatTensor(y_train)
X_test_tensor = torch.LongTensor(X_test)
y_test_tensor = torch.FloatTensor(y_test)

# Create data loaders
train_dataset = TensorDataset(X_train_tensor, y_train_tensor)
test_dataset = TensorDataset(X_test_tensor, y_test_tensor)

train_loader = DataLoader(train_dataset, batch_size=32, shuffle=True)
test_loader = DataLoader(test_dataset, batch_size=32)

# Loss and optimizer
criterion = nn.BCELoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# Training function
def train(model, train_loader, criterion, optimizer):
    model.train()
    total_loss = 0
    correct = 0
    total = 0

    for texts, labels in train_loader:
        optimizer.zero_grad()

        # Forward pass
        predictions = model(texts)

        # Calculate loss
        loss = criterion(predictions, labels)

        # Backward pass
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 5.0)
        optimizer.step()

        # Calculate accuracy
        predicted_labels = (predictions > 0.5).float()
        correct += (predicted_labels == labels).sum().item()
        total += labels.size(0)
        total_loss += loss.item()

    return total_loss / len(train_loader), correct / total

# Evaluation function
def evaluate(model, test_loader, criterion):
    model.eval()
    total_loss = 0
    correct = 0
    total = 0

    with torch.no_grad():
        for texts, labels in test_loader:
            predictions = model(texts)
            loss = criterion(predictions, labels)

            predicted_labels = (predictions > 0.5).float()
            correct += (predicted_labels == labels).sum().item()
            total += labels.size(0)
            total_loss += loss.item()

    return total_loss / len(test_loader), correct / total

# Train the model
num_epochs = 20

for epoch in range(num_epochs):
    train_loss, train_acc = train(model, train_loader, criterion, optimizer)
    test_loss, test_acc = evaluate(model, test_loader, criterion)

    print(f"Epoch {epoch+1}/{num_epochs}")
    print(f"  Train Loss: {train_loss:.4f}, Train Acc: {train_acc:.4f}")
    print(f"  Test Loss: {test_loss:.4f}, Test Acc: {test_acc:.4f}")
```

### Step 4: Make Predictions

```python
def predict_sentiment(model, text, word_to_idx, max_length=50):
    """Predict sentiment of a single review"""
    model.eval()

    # Preprocess
    words = preprocess_text(text)
    encoded = [word_to_idx.get(word, word_to_idx["<UNK>"]) for word in words]

    # Pad
    if len(encoded) < max_length:
        encoded = encoded + [0] * (max_length - len(encoded))
    else:
        encoded = encoded[:max_length]

    # Convert to tensor
    encoded_tensor = torch.LongTensor(encoded).unsqueeze(0)

    # Predict
    with torch.no_grad():
        prediction = model(encoded_tensor)

    sentiment = "Positive" if prediction.item() > 0.5 else "Negative"
    confidence = prediction.item() if prediction.item() > 0.5 else 1 - prediction.item()

    return sentiment, confidence

# Test predictions
test_reviews = [
    "This movie is absolutely fantastic!",
    "Terrible waste of time and money",
    "One of the best films ever made"
]

for review in test_reviews:
    sentiment, confidence = predict_sentiment(model, review, word_to_idx)
    print(f"Review: {review}")
    print(f"Sentiment: {sentiment} (confidence: {confidence:.2%})\n")
```

## Project 3: Time Series Forecasting with GRU

Let's predict stock prices using GRU.

### Step 1: Generate Synthetic Data

```python
import pandas as pd
import matplotlib.pyplot as plt

# Generate synthetic stock data
def generate_stock_data(n_days=1000):
    """Generate synthetic stock price data"""
    np.random.seed(42)

    # Random walk with trend
    trend = np.linspace(100, 150, n_days)
    noise = np.random.normal(0, 5, n_days)
    seasonal = 10 * np.sin(np.linspace(0, 8*np.pi, n_days))

    price = trend + noise + seasonal

    dates = pd.date_range(start='2022-01-01', periods=n_days, freq='D')

    df = pd.DataFrame({
        'date': dates,
        'price': price
    })

    return df

df = generate_stock_data()

# Visualize
plt.figure(figsize=(12, 4))
plt.plot(df['date'], df['price'])
plt.title('Stock Price Over Time')
plt.xlabel('Date')
plt.ylabel('Price')
plt.grid(True)
plt.show()

print(df.head())
```

### Step 2: Prepare Data

```python
from sklearn.preprocessing import MinMaxScaler

def create_time_series_data(data, lookback=60, forecast_horizon=1):
    """Create sequences for time series prediction"""
    X, y = [], []

    for i in range(len(data) - lookback - forecast_horizon + 1):
        X.append(data[i:i+lookback])
        y.append(data[i+lookback:i+lookback+forecast_horizon])

    return np.array(X), np.array(y)

# Normalize data
scaler = MinMaxScaler()
prices = df['price'].values.reshape(-1, 1)
prices_normalized = scaler.fit_transform(prices)

# Create sequences
lookback = 60  # Use 60 days to predict next day
X, y = create_time_series_data(prices_normalized, lookback=lookback)

# Split data
train_size = int(0.8 * len(X))
X_train, X_test = X[:train_size], X[train_size:]
y_train, y_test = y[:train_size], y[train_size:]

print(f"Training samples: {len(X_train)}")
print(f"Test samples: {len(X_test)}")
print(f"X shape: {X_train.shape}")
print(f"y shape: {y_train.shape}")

# Convert to tensors
X_train_tensor = torch.FloatTensor(X_train)
y_train_tensor = torch.FloatTensor(y_train)
X_test_tensor = torch.FloatTensor(X_test)
y_test_tensor = torch.FloatTensor(y_test)
```

### Step 3: Build GRU Model

```python
class StockPredictorGRU(nn.Module):
    def __init__(self, input_dim, hidden_dim, num_layers, output_dim, dropout):
        super(StockPredictorGRU, self).__init__()

        self.hidden_dim = hidden_dim
        self.num_layers = num_layers

        # GRU layer
        self.gru = nn.GRU(
            input_dim,
            hidden_dim,
            num_layers,
            batch_first=True,
            dropout=dropout if num_layers > 1 else 0
        )

        # Dropout
        self.dropout = nn.Dropout(dropout)

        # Output layer
        self.fc = nn.Linear(hidden_dim, output_dim)

    def forward(self, x):
        # x shape: (batch_size, seq_length, input_dim)

        # GRU forward
        out, hidden = self.gru(x)
        # out shape: (batch_size, seq_length, hidden_dim)

        # Take last output
        out = out[:, -1, :]

        # Dropout
        out = self.dropout(out)

        # Output layer
        out = self.fc(out)

        return out

# Create model
model = StockPredictorGRU(
    input_dim=1,
    hidden_dim=64,
    num_layers=2,
    output_dim=1,
    dropout=0.2
)

print(model)
```

### Step 4: Training

```python
# Data loaders
train_dataset = TensorDataset(X_train_tensor, y_train_tensor)
test_dataset = TensorDataset(X_test_tensor, y_test_tensor)

train_loader = DataLoader(train_dataset, batch_size=32, shuffle=True)
test_loader = DataLoader(test_dataset, batch_size=32)

# Loss and optimizer
criterion = nn.MSELoss()
optimizer = optim.Adam(model.parameters(), lr=0.001)

# Training loop
num_epochs = 50
train_losses = []
test_losses = []

for epoch in range(num_epochs):
    # Training
    model.train()
    train_loss = 0
    for batch_X, batch_y in train_loader:
        optimizer.zero_grad()
        predictions = model(batch_X)
        loss = criterion(predictions, batch_y.squeeze())
        loss.backward()
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        optimizer.step()
        train_loss += loss.item()

    # Evaluation
    model.eval()
    test_loss = 0
    with torch.no_grad():
        for batch_X, batch_y in test_loader:
            predictions = model(batch_X)
            loss = criterion(predictions, batch_y.squeeze())
            test_loss += loss.item()

    train_loss /= len(train_loader)
    test_loss /= len(test_loader)

    train_losses.append(train_loss)
    test_losses.append(test_loss)

    if (epoch + 1) % 10 == 0:
        print(f"Epoch {epoch+1}/{num_epochs}, Train Loss: {train_loss:.6f}, Test Loss: {test_loss:.6f}")

# Plot losses
plt.figure(figsize=(10, 4))
plt.plot(train_losses, label='Train Loss')
plt.plot(test_losses, label='Test Loss')
plt.xlabel('Epoch')
plt.ylabel('Loss')
plt.legend()
plt.grid(True)
plt.show()
```

### Step 5: Make Predictions and Visualize

```python
# Make predictions
model.eval()
with torch.no_grad():
    train_predictions = model(X_train_tensor).numpy()
    test_predictions = model(X_test_tensor).numpy()

# Inverse transform
train_predictions = scaler.inverse_transform(train_predictions)
test_predictions = scaler.inverse_transform(test_predictions)
y_train_actual = scaler.inverse_transform(y_train)
y_test_actual = scaler.inverse_transform(y_test)

# Calculate metrics
from sklearn.metrics import mean_squared_error, mean_absolute_error

train_mse = mean_squared_error(y_train_actual, train_predictions)
test_mse = mean_squared_error(y_test_actual, test_predictions)
train_mae = mean_absolute_error(y_train_actual, train_predictions)
test_mae = mean_absolute_error(y_test_actual, test_predictions)

print(f"\nTrain MSE: {train_mse:.4f}, Train MAE: {train_mae:.4f}")
print(f"Test MSE: {test_mse:.4f}, Test MAE: {test_mae:.4f}")

# Visualize predictions
plt.figure(figsize=(14, 5))

plt.subplot(1, 2, 1)
plt.plot(y_train_actual, label='Actual', alpha=0.7)
plt.plot(train_predictions, label='Predicted', alpha=0.7)
plt.title('Training Data: Actual vs Predicted')
plt.xlabel('Time')
plt.ylabel('Price')
plt.legend()
plt.grid(True)

plt.subplot(1, 2, 2)
plt.plot(y_test_actual, label='Actual', alpha=0.7)
plt.plot(test_predictions, label='Predicted', alpha=0.7)
plt.title('Test Data: Actual vs Predicted')
plt.xlabel('Time')
plt.ylabel('Price')
plt.legend()
plt.grid(True)

plt.tight_layout()
plt.show()
```

## Project 4: Sequence-to-Sequence Translation

Build a simple translator from English to French (or any language pair).

### Step 1: Prepare Translation Data

```python
# Sample parallel corpus (in practice, use a larger dataset)
translation_pairs = [
    ("hello", "bonjour"),
    ("goodbye", "au revoir"),
    ("thank you", "merci"),
    ("good morning", "bonjour"),
    ("good night", "bonne nuit"),
    # Add more pairs
]

# Build vocabularies
def build_vocab_pair(pairs):
    """Build source and target vocabularies"""
    src_words = set()
    tgt_words = set()

    for src, tgt in pairs:
        src_words.update(src.split())
        tgt_words.update(tgt.split())

    src_vocab = {"<PAD>": 0, "<SOS>": 1, "<EOS>": 2, "<UNK>": 3}
    tgt_vocab = {"<PAD>": 0, "<SOS>": 1, "<EOS>": 2, "<UNK>": 3}

    for word in sorted(src_words):
        src_vocab[word] = len(src_vocab)

    for word in sorted(tgt_words):
        tgt_vocab[word] = len(tgt_vocab)

    return src_vocab, tgt_vocab

src_vocab, tgt_vocab = build_vocab_pair(translation_pairs)
idx_to_tgt = {v: k for k, v in tgt_vocab.items()}

print(f"Source vocabulary size: {len(src_vocab)}")
print(f"Target vocabulary size: {len(tgt_vocab)}")
```

### Step 2: Build Encoder-Decoder Model

```python
class Encoder(nn.Module):
    def __init__(self, input_dim, embedding_dim, hidden_dim, n_layers, dropout):
        super(Encoder, self).__init__()

        self.embedding = nn.Embedding(input_dim, embedding_dim)
        self.rnn = nn.LSTM(embedding_dim, hidden_dim, n_layers, dropout=dropout, batch_first=True)
        self.dropout = nn.Dropout(dropout)

    def forward(self, src):
        embedded = self.dropout(self.embedding(src))
        outputs, (hidden, cell) = self.rnn(embedded)
        return hidden, cell

class Decoder(nn.Module):
    def __init__(self, output_dim, embedding_dim, hidden_dim, n_layers, dropout):
        super(Decoder, self).__init__()

        self.output_dim = output_dim
        self.embedding = nn.Embedding(output_dim, embedding_dim)
        self.rnn = nn.LSTM(embedding_dim, hidden_dim, n_layers, dropout=dropout, batch_first=True)
        self.fc_out = nn.Linear(hidden_dim, output_dim)
        self.dropout = nn.Dropout(dropout)

    def forward(self, input, hidden, cell):
        # input shape: (batch_size, 1)
        input = input.unsqueeze(1)

        embedded = self.dropout(self.embedding(input))
        output, (hidden, cell) = self.rnn(embedded, (hidden, cell))
        prediction = self.fc_out(output.squeeze(1))

        return prediction, hidden, cell

class Seq2Seq(nn.Module):
    def __init__(self, encoder, decoder, device):
        super(Seq2Seq, self).__init__()

        self.encoder = encoder
        self.decoder = decoder
        self.device = device

    def forward(self, src, tgt, teacher_forcing_ratio=0.5):
        batch_size = src.shape[0]
        tgt_len = tgt.shape[1]
        tgt_vocab_size = self.decoder.output_dim

        outputs = torch.zeros(batch_size, tgt_len, tgt_vocab_size).to(self.device)

        hidden, cell = self.encoder(src)

        input = tgt[:, 0]

        for t in range(1, tgt_len):
            output, hidden, cell = self.decoder(input, hidden, cell)
            outputs[:, t] = output

            teacher_force = np.random.random() < teacher_forcing_ratio
            top1 = output.argmax(1)
            input = tgt[:, t] if teacher_force else top1

        return outputs

# Create model
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')

INPUT_DIM = len(src_vocab)
OUTPUT_DIM = len(tgt_vocab)
ENC_EMB_DIM = 256
DEC_EMB_DIM = 256
HID_DIM = 512
N_LAYERS = 2
ENC_DROPOUT = 0.5
DEC_DROPOUT = 0.5

encoder = Encoder(INPUT_DIM, ENC_EMB_DIM, HID_DIM, N_LAYERS, ENC_DROPOUT)
decoder = Decoder(OUTPUT_DIM, DEC_EMB_DIM, HID_DIM, N_LAYERS, DEC_DROPOUT)

model = Seq2Seq(encoder, decoder, device).to(device)
print(model)
```

## Optimization Tips and Best Practices

### 1. Gradient Clipping

```python
# Always clip gradients for RNNs
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
```

### 2. Learning Rate Scheduling

```python
from torch.optim.lr_scheduler import ReduceLROnPlateau

optimizer = optim.Adam(model.parameters(), lr=0.001)
scheduler = ReduceLROnPlateau(optimizer, mode='min', factor=0.5, patience=5, verbose=True)

# In training loop
for epoch in range(num_epochs):
    train_loss = train(...)
    val_loss = validate(...)
    scheduler.step(val_loss)  # Reduce LR if validation loss plateaus
```

### 3. Early Stopping

```python
class EarlyStopping:
    def __init__(self, patience=7, min_delta=0):
        self.patience = patience
        self.min_delta = min_delta
        self.counter = 0
        self.best_loss = None
        self.early_stop = False

    def __call__(self, val_loss):
        if self.best_loss is None:
            self.best_loss = val_loss
        elif val_loss > self.best_loss - self.min_delta:
            self.counter += 1
            if self.counter >= self.patience:
                self.early_stop = True
        else:
            self.best_loss = val_loss
            self.counter = 0

# Usage
early_stopping = EarlyStopping(patience=10)

for epoch in range(num_epochs):
    train_loss = train(...)
    val_loss = validate(...)

    early_stopping(val_loss)
    if early_stopping.early_stop:
        print("Early stopping triggered")
        break
```

### 4. Saving and Loading Models

```python
# Save model
torch.save({
    'epoch': epoch,
    'model_state_dict': model.state_dict(),
    'optimizer_state_dict': optimizer.state_dict(),
    'loss': loss,
}, 'checkpoint.pth')

# Load model
checkpoint = torch.load('checkpoint.pth')
model.load_state_dict(checkpoint['model_state_dict'])
optimizer.load_state_dict(checkpoint['optimizer_state_dict'])
epoch = checkpoint['epoch']
loss = checkpoint['loss']
```

### 5. Using Pre-trained Embeddings

```python
import torchtext

# Load GloVe embeddings
glove = torchtext.vocab.GloVe(name='6B', dim=100)

# Create embedding layer with pre-trained weights
def create_embedding_layer(word_to_idx, glove, embedding_dim):
    num_embeddings = len(word_to_idx)
    embedding_matrix = torch.zeros((num_embeddings, embedding_dim))

    for word, idx in word_to_idx.items():
        if word in glove.stoi:
            embedding_matrix[idx] = glove[word]

    embedding_layer = nn.Embedding.from_pretrained(embedding_matrix, freeze=False)
    return embedding_layer
```

## Common Pitfalls and Solutions

### Pitfall 1: Forgetting to Clip Gradients

```python
# BAD: No gradient clipping
loss.backward()
optimizer.step()

# GOOD: With gradient clipping
loss.backward()
torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=5.0)
optimizer.step()
```

### Pitfall 2: Not Using Batch First

```python
# Make sure to use batch_first=True for easier data handling
rnn = nn.LSTM(input_size, hidden_size, batch_first=True)  # ✓

# Input shape: (batch_size, seq_length, input_size)
# Output shape: (batch_size, seq_length, hidden_size)
```

### Pitfall 3: Forgetting to Set Model to Train/Eval Mode

```python
# Training
model.train()  # Enables dropout
train(...)

# Evaluation
model.eval()  # Disables dropout
with torch.no_grad():
    evaluate(...)
```

### Pitfall 4: Not Handling Variable Length Sequences

```python
from torch.nn.utils.rnn import pack_padded_sequence, pad_packed_sequence

# Pack sequences
lengths = [len(seq) for seq in sequences]
packed_input = pack_padded_sequence(padded_input, lengths, batch_first=True, enforce_sorted=False)

# Forward pass
packed_output, hidden = rnn(packed_input)

# Unpack
output, _ = pad_packed_sequence(packed_output, batch_first=True)
```

### Pitfall 5: Inappropriate Batch Size

```python
# Too small: Slow training, noisy gradients
batch_size = 1  # ❌

# Too large: May not fit in memory, poor generalization
batch_size = 10000  # ❌

# Just right: Balance between speed and stability
batch_size = 32  # ✓ Good starting point
batch_size = 64  # ✓ Also good
batch_size = 128  # ✓ If you have enough memory
```

## Performance Optimization

### Using GPU Effectively

```python
# Move model to GPU
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
model = model.to(device)

# Move data to GPU in training loop
for batch_X, batch_y in dataloader:
    batch_X = batch_X.to(device)
    batch_y = batch_y.to(device)

    # Training...
```

### Mixed Precision Training

```python
from torch.cuda.amp import autocast, GradScaler

scaler = GradScaler()

for epoch in range(num_epochs):
    for batch_X, batch_y in dataloader:
        optimizer.zero_grad()

        # Mixed precision forward pass
        with autocast():
            output = model(batch_X)
            loss = criterion(output, batch_y)

        # Scaled backward pass
        scaler.scale(loss).backward()
        scaler.unscale_(optimizer)
        torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
        scaler.step(optimizer)
        scaler.update()
```

## Conclusion

You now have practical, working implementations of:
- ✅ Basic RNN for character-level language modeling
- ✅ LSTM for sentiment analysis
- ✅ GRU for time series forecasting
- ✅ Encoder-Decoder for sequence-to-sequence tasks

**Key Takeaways**:

1. **Start simple**: Begin with basic RNN, upgrade to LSTM/GRU if needed
2. **Preprocess carefully**: Proper data preparation is crucial
3. **Clip gradients**: Always use gradient clipping for RNNs
4. **Monitor overfitting**: Use dropout, early stopping, validation set
5. **Experiment**: Try different architectures, hyperparameters
6. **Use pre-trained embeddings**: When available, they help significantly

**Next Steps**:

1. Apply these models to your own datasets
2. Experiment with different hyperparameters
3. Try attention mechanisms
4. Compare with Transformer models
5. Deploy your models to production

## Resources

**Code Repositories**:
- [PyTorch Tutorials](https://pytorch.org/tutorials/)
- [TensorFlow Tutorials](https://www.tensorflow.org/tutorials)
- [Hugging Face Transformers](https://github.com/huggingface/transformers)

**Datasets**:
- [IMDB Reviews](http://ai.stanford.edu/~amaas/data/sentiment/)
- [WMT Translation](http://www.statmt.org/wmt14/translation-task.html)
- [UCI Time Series](https://archive.ics.uci.edu/ml/datasets.php)

**Tools**:
- [Weights & Biases](https://wandb.ai/) - Experiment tracking
- [TensorBoard](https://www.tensorflow.org/tensorboard) - Visualization
- [Optuna](https://optuna.org/) - Hyperparameter optimization

---

*Happy coding! Remember: the best way to learn is by building. Take these examples, modify them, break them, fix them, and make them your own!*
