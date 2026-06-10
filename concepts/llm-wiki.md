---
title: LLM Wiki Pattern
created: 2026-06-10
updated: 2026-06-10
type: concept
tags: [architecture, technology]
sources: []
confidence: high
---

# LLM Wiki Pattern

A compounding knowledge base pattern inspired by Andrej Karpathy's LLM Wiki, adapted for the [[rag-knowledge-agent]].

## Core Principle

Unlike traditional RAG which rediscovers knowledge from scratch per query, the wiki compiles knowledge once and keeps it current. Cross-references are already there. Contradictions have already been flagged. Synthesis reflects everything ingested.

## When to Use

- Building a persistent research literature base
- Tracking industry news and company developments
- Compiling troubleshooting knowledge from logs and docs
- Maintaining a living comparison of models or techniques

## When NOT to Use

- One-off questions (overhead not worth it)
- Highly volatile data (stock prices, real-time metrics)
- Data that fits in a single document

## Related
- [[rag-knowledge-agent]]
- [[transformer-architecture]]
