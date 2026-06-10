# Wiki Log

> Chronological record of all wiki actions. Append-only.
> Format: `## [YYYY-MM-DD] action | subject`
> Actions: ingest, update, query, lint, create, archive, delete
> When this file exceeds 500 entries, rotate: rename to log-YYYY.md, start fresh.

## [2026-06-10] create | Wiki initialized
- Domain: general-purpose RAG knowledge base
- Structure created with SCHEMA.md, index.md, log.md
- Directories: raw/{articles,papers,transcripts,assets}, entities/, concepts/, comparisons/, queries/

## [2026-06-10] ingest | attention-is-all-you-need
- Raw: raw/papers/attention-is-all-you-need.md
- Created: concepts/transformer-architecture.md
- Created: entities/bert.md, entities/gpt.md, entities/t5.md, entities/openai.md
- Created: concepts/vision-transformer.md, concepts/attention-mechanism.md
- Total pages after ingest: 7 wiki + 1 raw

## [2026-06-10] create | Wiki documentation pages
- Created: concepts/rag-knowledge-agent.md — Full RAG system documentation
- Created: entities/hermes-agent.md — Hermes framework entity page
- Created: concepts/llm-wiki.md — Karpathy-inspired wiki pattern concept
- Created: entities/nous-research.md — Nous Research entity page
- Created: comparisons/bert-vs-gpt.md — BERT vs GPT comparison table
- Cross-references added, all orphan pages linked
- Lint check: 0 issues (critical broken wikilinks fixed)
- Total pages: 12 wiki + 1 raw

## [2026-06-10] lint | Full health check
- Result: 0 issues found (all 12 checks passed)
- No broken links, no orphans, all pages indexed
- Source drift: none (sha256 validated)
- Cron jobs created: weekly-rag-ingest (ff19b64879c7), monthly-rag-lint (714b17bd6b3d)
