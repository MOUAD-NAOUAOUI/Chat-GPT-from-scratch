# GPT from Scratch

A character-level Generative Pre-trained Transformer (GPT) language model implemented from scratch in PyTorch.

## Overview

This repository contains a full decoder-only Transformer implementation trained on the tiny Shakespeare dataset to generate text autoregressively.

### Architecture Features
- Token & Positional Embeddings
- Multi-Head Causal Self-Attention (Masked Attention)
- Feed-Forward Neural Network with Dropout
- Transformer Residual Blocks with Pre-Layer Normalization
- Autoregressive Text Generation Sampling

## Project Structure

```
├── shakespeare.txt   # Training dataset
├── train.py          # Complete model architecture and training loop
└── README.md         # Documentation
```

## Requirements

- Python 3.8+
- PyTorch

Install PyTorch:

```bash
pip install torch
```

## Usage

To train the model and generate text:

```bash
python train.py
```

The script will:
1. Load and tokenize `shakespeare.txt` at the character level.
2. Train the Transformer model with AdamW optimizer.
3. Periodically evaluate and log train/validation loss.
4. Generate a sample of text from the trained model.
