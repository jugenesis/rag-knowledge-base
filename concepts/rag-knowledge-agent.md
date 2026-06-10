---
title: RAG Knowledge Agent
created: 2026-06-10
updated: 2026-06-10
type: concept
tags: [architecture, model, training, technology]
sources: []
confidence: high
---

# RAG Knowledge Agent

A Retrieval-Augmented Generation knowledge system built on [[hermes-agent]] using the compounding wiki pattern.

## Overview

Unlike traditional stateless RAG (retrieve chunks + generate per query), this system compiles knowledge into a living wiki that grows smarter with every source. Each ingestion enriches existing pages rather than creating duplicates.

## Architecture

```
User Query
    |
    v
[Ingestion Controller]  -->  raw/ (immutable sources)
    |                              |
    v                              v
[Query Engine]  <--  Wiki Layer (entities/, concepts/, comparisons/)
    |                              |
    v                              v
[Lint System]  -->  SCHEMA.md + index.md + log.md
```

### Three Layers

| Layer | Contents | Mutability |
|-------|----------|------------|
| **Raw** | `raw/{articles,papers,transcripts}` | Immutable |
| **Wiki** | `entities/`, `concepts/`, `comparisons/`, `queries/` | Agent-managed |
| **Schema** | `SCHEMA.md`, `index.md`, `log.md` | Shared human/agent |

## Core Operations

### Ingest
1. Capture raw source with SHA-256 digest
2. Extract entities and concepts
3. Check existing pages for duplicates
4. Create or update wiki pages with cross-references
5. Add provenance markers (`^wikilink` format: `^source.md`)
6. Update `index.md` and `log.md`

### Query
1. Read `index.md` for relevant pages
2. Search wiki content for key terms
3. Read relevant pages
4. Synthesize answer with page-name citations using wikilink syntax
5. For complex queries, delegate to parallel subagents

### Lint
Runs 12 health checks grouped by severity:
- **Critical:** broken wikilinks
- **High:** orphan pages, missing index entries
- **Medium:** stale content, contradictions, source drift
- **Low:** page size, tag audit, log rotation

## Key Scripts

| Script | Path | Purpose |
|--------|------|---------|
| `ingest.py` | `scripts/ingest.py` | Raw capture with drift detection |
| `query.py` | `scripts/query.py` | Ranked page retrieval |
| `lint.py` | `scripts/lint.py` | 12-check health audit |
| `ingest_controller.py` | `scripts/ingest_controller.py` | Full pipeline orchestration |

## Automation

- **Weekly ingestion** cron job (Mondays 9am)
- **Monthly lint** cron job (1st of month 9am)

## Related
- [[transformer-architecture]]
- [[hermes-agent]]
- [[llm-wiki]]
