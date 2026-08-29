# AGENT SYSTEM INSTRUCTIONS & VAULT INTERFACING PROTOCOL

## Overview
This vault is a self-describing, human-readable shared memory context for AI nodes (**Antigravity**, **Hermes**, and autonomous MCP agents).

---

## 1. Vault Topography & Folder Routing
All notes and captured knowledge MUST be stored in their designated channels:

* `00-Meta/` — System indexes, schema definitions, and recovery manifests.
* `01-SharedMemory/DirectClips/` — Notes captured manually via Chrome/Firefox Official Web Clippers.
* `01-SharedMemory/BackgroundArchive/` — Notes ingested passively from mobile/background bookmarking (Hoarder / Karakeep).
* `01-SharedMemory/Transformed/` — Notes synthesized or processed by AI transformation tools (Fabric `fabric-cli`).
* `02-Repos/` — Tracked private GitHub repositories and codebases.
* `03-Architecture/` — Mermaid diagrams, UI workflow maps, and selector definitions.
* `04-Templates/` — Templater templates for web clips, code, and notes.

---

## 2. Ingestion Frontmatter Schema
Every web capture or learned website note MUST conform to this exact YAML frontmatter contract:

```yaml
---
type: learned-website
url: "https://example.com/target-page"
domain: "example.com"
captured_at: YYYY-MM-DD
tags:
  - shared-memory
  - web-knowledge
  - ui-workflow
---
```

---

## 3. Human-Readable Recovery Contract
* **Source of Truth**: Plain text UTF-8 Markdown files in this vault are the primary recovery and rebuild layer.
* **Vector & Index Recovery**: If local LLM vector caches, MCP indexes, or SQLite databases corrupt, re-parse and re-index all Markdown files using `url` frontmatter keys.
* **Write Locks**: Never overwrite raw capture files while sync or ingestion processes are running. Write AI-generated insights into `01-SharedMemory/Transformed/`.
