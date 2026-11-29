# Report Source Files — Task C1

This folder contains source materials and drafts for the final assignment report for **Task C1: English-to-Urdu Neural Machine Translation**.

## Required Report Sections:
1. **Introduction & Task Formulation:** Objective of English-to-Urdu translation, challenges of translating from a high-resource language (SVO syntax, Latin script) to a low-resource language (SOV syntax, Nastaliq/Perso-Arabic script, right-to-left).
2. **Dataset & Preprocessing Protocol:** OPUS-100 `en-ur` statistics, 5-stage cleaning pipeline table (before vs. after filter sample counts), EDA visualizations.
3. **Tokenization Strategy:** Justification of subword (SentencePiece/BPE) vs. capped word-level vocabulary.
4. **Model 1 Architecture (From Scratch):** Mathematical formulation of Encoder-Decoder with Bahdanau attention, teacher forcing, loss formulation, loss curves.
5. **Decoding Strategies Comparison:** Greedy decoding vs. Beam search ($k = 4$).
6. **Model 2 Pretrained MarianMT:** Architecture, pretraining dataset, zero-shot evaluation protocol.
7. **Quantitative Evaluation & Discussion:** sacreBLEU and chrF tables, BLEU breakdown by length buckets, attention heatmaps, and 10 qualitative sample translations.
8. **Conclusion & Future Directions:** Model trade-offs, resource constraints, and error patterns.
