---
title: GPT
created: 2026-06-10
updated: 2026-06-10
type: model
tags: [model, architecture, training]
sources: [raw/papers/attention-is-all-you-need.md]
confidence: high
---

# GPT

Generative Pre-trained Transformer. A family of large language models developed by OpenAI, starting with GPT-1 in 2018.

## Overview

GPT uses the decoder stack of the [[transformer-architecture]] in an autoregressive (left-to-right) manner. It demonstrated that generative pre-training followed by discriminative fine-tuning achieves strong performance across diverse NLP tasks.

## Architecture

- Decoder-only (unidirectional) Transformer
- Autoregressive language modeling objective

## Impact

GPT-3 (2020) showed that scaling to 175 billion parameters with few-shot prompting eliminates the need for task-specific fine-tuning on many tasks. GPT-4 (2023) extended this to multimodal capabilities.

## Related
- [[transformer-architecture]]
- [[bert-vs-gpt]]
- [[gpt]]
- [[openai]]
