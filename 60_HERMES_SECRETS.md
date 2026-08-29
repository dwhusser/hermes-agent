---
type: agent-framework-secrets-manifest
agent: hermes
created_at: 2026-08-29
updated_at: 2026-08-29
security_classification: confidential-secrets
tags:
  - secrets
  - node-hermes
  - JohnnyDecimal/00_Meta
---

# 🔐 60_HERMES_SECRETS.md — Hermes Agent Framework Manifest

> **Literate Programming Specification**: This document is the human-readable node and agent manifest for **Hermes** (Male / Swift Messenger Agent). It follows the **Who / What / Why / How / Where** protocol using **Johnny Decimal** structure.

---

## 00_OVERVIEW & PURPOSE

### 👤 Who
* **Framework**: Hermes Agent ☤ (Nous Research)
* **Gender / Mnemonic**: Male / Swift Messenger Agent & Autonomous Task Runner.
* **Consuming Nodes**: All fleet nodes (Prometheus, Atlantis, Atlas, Athena, Artemis, Clio).

### 🎯 What
An open-source, self-improving AI agent runner with closed learning loops, subagent delegation, MCP tool integrations, cross-session memory recall, and multi-backend execution (Local, SSH mesh, Docker).

### 💡 Why
Executes complex autonomous tasks across your terminal, Obsidian vault, and GitHub repos. Connects directly to the **Obsidian Local REST API / MCP** and **GitHub MCP Server**.

---

## 10_CONFIG & SECRETS REGISTRY

```yaml
cli_command: "hermes"
config_path: "~/.hermes/config.yaml"
plugins_dir: "~/.hermes/plugins/"
mcp_config: "~/.gemini/config/mcp_config.json"
```

* **Purpose (What & Why)**: Stores model provider keys (Nous Portal, OpenRouter, Local Ollama/vLLM on Atlas) and active MCP tool server definitions.
* **Where Used in UI/App**:
  * **CLI**: `hermes model` and `hermes config`.
  * **Config File**: `~/.hermes/config.yaml`.
* **How to Regenerate / Recover**:
  ```bash
  hermes setup
  ```

---

## 90_ENCRYPTION & RECOVERY

Indexed by master manifest `/home/prometheus/PROMETHEUS_SECRETS.md`.
