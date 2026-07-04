# Neural Network from Scratch (NumPy Only)

A simple feedforward neural network built from scratch using NumPy — no TensorFlow or PyTorch.

## Architecture
Input(2) → Hidden Layer 1 (4, ReLU) → Hidden Layer 2 (4, ReLU) → Output (1, Sigmoid)

- Hidden layers use **ReLU**
- Output layer uses **Sigmoid** (binary classification)
- Loss: **Binary Cross-Entropy (BCE)** — pairs cleanly with sigmoid, giving a simple `(prediction - actual)` gradient

## Weight Initialization
Uses **He initialization** (`N(0, 2/n_in)`), suited for ReLU activations.

## Demo: XOR Problem
Trains on the classic XOR dataset — not linearly separable, so it needs the hidden layers to solve.

| Input | Output |
|-------|--------|
| 0,0 | 0 |
| 0,1 | 1 |
| 1,0 | 1 |
| 1,1 | 0 |

## Usage
```bash
Open and run all cells in `xor_nn.ipynb` (Jupyter Notebook or Google Colab).
```

## Requirements
```bash
pip install numpy
```
