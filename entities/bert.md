---
title: BERT
created: 2026-06-10
updated: 2026-06-10
type: model
tags: [model, architecture, training]
sources: [raw/papers/attention-is-all-you-need.md]
confidence: high
---

# BERT

Bidirectional Encoder Representations from Transformers. A language representation model introduced by Google in 2018.

## Overview

BERT uses the encoder stack of the [[transformer-architecture]] in a bidirectional manner to pre-train deep representations from unlabeled text. It was one of the first models to demonstrate that bidirectional pre-training dramatically improves performance on sentence-level and token-level tasks.

## Architecture

- Uses only the encoder from the original Transformer
- Pre-trains on two tasks: masked language modeling (MLM) and next sentence prediction (NSP)

## Impact

BERT set new state-of-the-art on 11 NLP tasks and spawned many variants (RoBERTa, ALBERT, DistilBERT, DeBERTa).

## Related
- [[transformer-architecture]]
- [[bert-vs-gpt]]
- [[bert]]
