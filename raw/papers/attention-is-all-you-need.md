---
source_url: https://arxiv.org/abs/1706.03762
ingested: 2026-06-10
sha256: 69e59cbae7e29207e65c9ea0ab2816fbb12bcba0ce26d0a4492ae6fd09886941
---


# Attention Is All You Need

The paper "Attention Is All You Need" introduced the Transformer architecture in 2017.
It was authored by Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, and Illia Polosukhin while at Google Brain and the University of Toronto.

## Abstract

The dominant sequence transduction models are based on complex recurrent or convolutional neural networks that include an encoder and a decoder. The best performing models also connect the encoder and decoder through an attention mechanism. We propose a new simple network architecture, the Transformer, based solely on attention mechanisms, dispensing with recurrence and convolutions entirely.

## Key Contributions

1. Introduced the Transformer architecture based entirely on self-attention (scaled dot-product attention and multi-head attention).
2. Achieved state-of-the-art translation quality while being more parallelizable and requiring less time to train.
3. Introduced positional encodings to inject order information.
4. Used layer normalization and residual connections.

## Architecture

The Transformer consists of an encoder and a decoder. Each encoder layer has two sub-layers: a multi-head self-attention mechanism and a position-wise fully connected feed-forward network. The decoder adds a third sub-layer performing multi-head attention over the encoder output.

## Impact

The Transformer became the foundation for modern NLP models including BERT (bidirectional encoder), GPT (decoder-only autoregressive), and T5 (encoder-decoder). It shifted the field from recurrent models to attention-based architectures.

## Authors

- Ashish Vaswani
- Noam Shazeer
- Niki Parmar
- Jakob Uszkoreit
- Llion Jones
- Aidan N. Gomez
- Lukasz Kaiser
- Illia Polosukhin