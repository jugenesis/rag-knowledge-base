---
title: Transformer Architecture
created: 2026-06-10
updated: 2026-06-10
type: concept
tags: [architecture, model, training]
sources: [raw/papers/attention-is-all-you-need.md]
confidence: high
---

# Transformer Architecture

A neural network architecture introduced in 2017 that relies entirely on attention mechanisms, eliminating recurrence and convolutions.

## Overview

The Transformer was proposed in "Attention Is All You Need" by Vaswani et al. at Google Brain.^[raw/papers/attention-is-all-you-need.md] It became the foundation for virtually all modern NLP models.

## Key Components

### Self-Attention (Scaled Dot-Product)
Allows the model to weigh the importance of different positions in the input sequence simultaneously.

### Multi-Head Attention
Runs multiple attention mechanisms in parallel, allowing the model to attend to information from different representation subspaces.

### Positional Encodings
Since the Transformer has no recurrence or convolution, positional encodings are added to inject information about token order.

### Encoder-Decoder Structure
- **Encoder:** Processes input sequence with self-attention + feed-forward layers
- **Decoder:** Generates output sequence with masked self-attention + encoder-decoder attention + feed-forward layers

## Impact

The Transformer architecture became the basis for:
- [[bert]] — bidirectional encoder representations
- [[gpt]] — generative pre-trained transformer (decoder-only)
- [[t5]] — text-to-text transfer transformer
- [[vision-transformer]] — application to computer vision

## Advantages
- Highly parallelizable (unlike RNNs)
- Better long-range dependency modeling
- Scalable to very large models (billions of parameters)

## Limitations
- Quadratic attention complexity O(n²) with sequence length
- High memory requirements for long sequences

## Related
- [[attention-mechanism]]
- [[bert]]
- [[gpt]]
