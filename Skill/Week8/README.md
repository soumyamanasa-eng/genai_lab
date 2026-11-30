# Week 8 – Scaled Dot-Product Attention & Multi-Head Attention

## Objective
Implement Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch.

## Description
This practical demonstrates how attention mechanisms work in deep learning using PyTorch. It implements Scaled Dot-Product Attention to calculate attention scores and weights, and Multi-Head Attention to process input embeddings using multiple attention heads.

## Concepts Covered
- Query (Q), Key (K), and Value (V)
- Scaled Dot-Product Attention
- Attention scores and weights
- Causal masking
- Multi-Head Attention
- Linear transformations using PyTorch
- Splitting and combining attention heads

## Technologies Used
- Python
- PyTorch

## Project Structure
```text
Week8/
├── main.py
└── requirements.txt
```

## Installation

Install the required package:

```bash
pip install -r requirements.txt
```

## How to Run

Run the program using:

```bash
python main.py
```

## Output

The program displays:

- Query, Key, and Value tensor shapes
- Attention weights
- Scaled Dot-Product Attention output
- Multi-Head Attention input shape
- Number of attention heads
- Multi-Head Attention weights shape
- Multi-Head Attention output
- Final output shapes

## Result

Scaled Dot-Product Attention and Multi-Head Attention were successfully implemented using PyTorch. The program computes attention weights and outputs using randomly generated input tensors.
