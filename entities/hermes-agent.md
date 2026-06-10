---
title: Hermes Agent
created: 2026-06-10
updated: 2026-06-10
type: entity
tags: [company, technology, open-source]
sources: []
confidence: high
---

# Hermes Agent

An open-source AI agent framework by [[nous-research]] that runs in terminals, messaging platforms, and IDEs.

## Overview

Hermes belongs to the same category as Claude Code (Anthropic), Codex (OpenAI), and OpenClaw — autonomous coding and task-execution agents using tool calling. It works with any LLM provider and runs on Linux, macOS, and WSL.

## Key Differentiators

- **Self-improving through skills** — reusable procedures saved as skills that load into future sessions
- **Persistent memory** — remembers user preferences, environment details, lessons learned
- **Multi-platform gateway** — runs on Telegram, Discord, Slack, WhatsApp, Email, and 10+ platforms
- **Provider-agnostic** — swap models mid-workflow without changing anything else
- **Profiles** — multiple independent instances with isolated configs, skills, memory

## Tools Used by RAG Agent

| Tool | Role |
|------|------|
| `web_extract` | Convert URLs/PDFs to markdown |
| `read_file` / `search_files` | Retrieve and scan wiki pages |
| `write_file` / `patch` | Create and update wiki content |
| `delegate_task` | Parallel subagent research (max 3 concurrent) |
| `cronjob` | Scheduled ingestion and maintenance |
| `memory` | Remember preferences and recurring sources |
| `session_search` | Search past conversations |

## Related
- [[rag-knowledge-agent]]
- [[openai]]
- [[nous-research]]
