# Tokenization & Embeddings: How Stories Change into Vectors

Visual & hands-on Python implementation from **Sirius AI Lab** — bridging the gap between raw text and self-attention by turning `"The cat chased shadows"` into a `4×4` embedding matrix from scratch in pure NumPy.

## Quick Start
```bash
pip install numpy
python starter_code.py
```

## What You'll Build
* **Deterministic Tokenizer:** Slice text into tokens, build a vocabulary ledger, and map words to integer IDs (`[0, 1, 2, 3]`).
* **Embedding Matrix Lookup (`W_E`):** Replace expensive one-hot vector multiplications with direct `O(1)` row indexing (`X = W_E[token_ids]`).
* **Cosine Similarity:** Measure semantic geometry between word vectors (`cat` vs. `shadows`).

## Companion Resources & Full Tutorial
* **Watch the Full Visual Video (YouTube):** [Tokenization & Embeddings: How Stories Change into Vectors](https://youtu.be/IaKjMHnnjsY?si=FpsgnVTfiqk3BIzY)
* **Free `$0+` 1-Page Visual Cheat Sheet (Gumroad):** [Download PDF Cheat Sheet](https://gumroad.com)
* **Complete `$7` Interactive Colab Notebook & Solution Pack (Gumroad):** [Get the Full Companion Pack](https://gumroad.com)
* **Full Written Tutorial + Diagrams (Dev.to):** [Read on Dev.to](https://dev.to)
* **Full Written Tutorial + Diagrams (Medium):** [Read on Medium](https://medium.com)
