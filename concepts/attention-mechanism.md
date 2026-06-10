---
title: Attention Mechanism
created: 2026-06-10
updated: 2026-06-10
type: concept
tags: [architecture, model, training]
sources: []
confidence: high
---

# Attention Mechanism

A mechanism in neural networks that allows the model to dynamically focus on different parts of the input when producing output.

## Overview

Attention was originally introduced for sequence-to-sequence models to address the bottleneck of fixed-size context vectors. The [[transformer-architecture]] later showed that attention alone is sufficient, eliminating recurrence entirely.

## Types

- **Soft/Global Attention:** attends to all input positions with weighted average
- **Hard Attention:** attends to a subset (non-differentiable)
- **Self-Attention:** input attends to itself (used in Transformers)

## Related
- [[transformer-architecture]]
- [[bert]]
