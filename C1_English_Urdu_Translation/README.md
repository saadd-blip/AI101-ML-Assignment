# C1 — English-to-Urdu Neural Machine Translation

**Course:** AI-101 Machine Learning Assignment (University of Lahore)  
**Task:** Pool C — C1 English-to-Urdu Neural Machine Translation  
**Environment Recommendation:** Google Colab (T4 / V100 GPU) due to local 8 GB RAM constraints

---

## Project Overview

This project implements an end-to-end English-to-Urdu Neural Machine Translation (NMT) system, comparing a custom sequence-to-sequence model built from scratch against a state-of-the-art pretrained transformer model.

```
                           +---------------------------+
                           |  OPUS-100 (en-ur) Corpus   |
                           +---------------------------+
                                         |
                       +-----------------+-----------------+
                       | 5-Stage Cleaning & Quality Filter |
                       +-----------------+-----------------+
                                         |
                       +-----------------+-----------------+
                       | Tokenization (BPE / Word-Level)   |
                       +-----------------+-----------------+
                                         |
                  +----------------------+----------------------+
                  |                                             |
                  v                                             v
       +-----------------------+                    +-----------------------+
       |   Model 1: Custom     |                    |   Model 2: Pretrained |
       |   Seq2Seq + Attention |                    |   MarianMT (en-ur)    |
       |   (Encoder-Decoder)   |                    |   (Helsinki-NLP)      |
       +-----------+-----------+                    +-----------+-----------+
                   |                                             |
         +---------+---------+                                   |
         |                   |                                   |
         v                   v                                   v
   +-----------+       +-----------+                       +-----------+
   |  Greedy   |       |Beam Search|                       | Beam (k=4)|
   | Decoding  |       |  (k = 4)  |                       | Decoding  |
   +-----+-----+       +-----+-----+                       +-----+-----+
         |                   |                                   |
         +-------------------+-----------------+-----------------+
                                               |
                                               v
                                 +---------------------------+
                                 | Quantitative Evaluation:  |
                                 | - sacreBLEU & chrF        |
                                 | - Length-Bucket Analysis  |
                                 | - Attention Alignment Map |
                                 | - 10 Qualitative Examples |
                                 +---------------------------+
```

---

## Key Components

### 1. Dataset & Quality Filtering (OPUS-100 `en-ur`)
- Source: Hugging Face `Helsinki-NLP/opus-100` (`en-ur`)
- Training: Cleaned 50,000–100,000 sentence pairs
- Validation: 2,000 sentence pairs
- Test: 2,000 sentence pairs
- Rigorous 5-stage cleaning pipeline:
  1. Empty pair removal
  2. Exact duplicate removal
  3. Source-to-target length ratio $\le 3.0$
  4. Sentence length cap ($\le 30$ tokens)
  5. Urdu script verification (`[\u0600-\u06FF\u0750-\u077F\uFB50-\uFDFF\uFE70-\uFEFF]`)

### 2. Model 1: Custom Seq2Seq with Bahdanau Attention (From Scratch)
- **Encoder:** Bidirectional or unidirectional GRU / LSTM mapping variable-length English sentences to hidden representations.
- **Attention:** Additive (Bahdanau) attention computing dynamic alignment weights over encoder steps:
  $$\alpha_{ij} = \frac{\exp(e_{ij})}{\sum_k \exp(e_{ik})}, \quad e_{ij} = v_a^T \tanh(W_a s_{i-1} + U_a h_j)$$
  with padding masks so padded tokens receive zero attention.
- **Decoder:** GRU/LSTM decoding target Urdu tokens step-by-step using context vectors and previous token embeddings.
- **Training Details:** CrossEntropyLoss with `ignore_index=PAD_IDX`, scheduled teacher forcing, Adam optimizer, and early stopping on validation loss.
- **Inference Modes:**
  - Greedy decoding ($\arg\max_{w} P(w_t | y_{<t}, x)$)
  - Beam search decoding ($k = 4$ beams with length-penalty normalization)

### 3. Model 2: Pretrained MarianMT (`Helsinki-NLP/opus-mt-en-ur`)
- Pretrained Transformer encoder-decoder trained on multilingual OPUS parallel corpora.
- Zero-shot / out-of-the-box evaluation on the exact same test split as Model 1.

### 4. Evaluation Protocol
- **Primary Metrics:** `sacreBLEU` (corpus-level BLEU with standardized tokenization) and `chrF` (character n-gram F-score, particularly suited for morphologically rich and script-complex languages like Urdu).
- **Fine-Grained Analysis:** BLEU score broken down by source sentence length buckets ($\le 10$, $11-20$, $21-30$ tokens).
- **Interpretability:** Attention heatmaps showing token-to-token alignments for custom Model 1.
- **Qualitative Comparison:** 10 curated test sentences comparing English source, Urdu reference, Model 1 (greedy), Model 1 (beam), and Model 2 (MarianMT).

---

## Google Colab GPU Setup

Because full neural machine translation training requires GPU acceleration and exceeds typical local 8 GB RAM limits, [C1_notebook.ipynb](C1_notebook.ipynb) is optimized for Google Colab:

1. Open Google Colab: [colab.research.google.com](https://colab.research.google.com).
2. Upload `C1_notebook.ipynb` (or clone the repository).
3. Set runtime to GPU: `Runtime > Change runtime type > T4 GPU`.
4. Run all cells sequentially.
