---
title: Vision Transformer
created: 2026-06-10
updated: 2026-06-10
type: model
tags: [model, architecture, training]
sources: []
confidence: high
---

# Vision Transformer

An adaptation of the [[transformer-architecture]] to image classification, introduced by Google in 2020.

## Overview

Vision Transformer (ViT) splits images into fixed-size patches, linearly embeds them, and processes the resulting sequence with a standard Transformer encoder — achieving competitive results with far fewer architectural modifications than CNN-based approaches.

## Impact

ViT demonstrated that pure attention mechanisms can match or exceed convolutional networks on image classification when pre-trained on large datasets (ImageNet-21k, JFT-300M).

## Related
- [[transformer-architecture]]
- [[bert]]
