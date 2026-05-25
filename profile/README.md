# SYNAPSE — Canonical IR for AI Interoperability

**SYNAPSE** is an open protocol that reduces the connector explosion in multi-model AI systems from **N×(N-1)/2 point-to-point integrations down to 2N adapter functions** using a shared canonical intermediate representation (IR).

---

## The Problem

Every AI model speaks a different dialect. Connecting N models requires N×(N-1)/2 custom connectors — that is 45 connectors for 10 models, 4,950 for 100. SYNAPSE eliminates this by defining a single canonical IR that every model translates to and from exactly once.

## Repositories

| Repo | Description |
|------|-------------|
| [**spec**](https://github.com/synapse-ir/spec) | Protocol specification — canonical IR format, adapter contracts |
| [**registry**](https://github.com/synapse-ir/registry) | Live model registry API (FastAPI + PostgreSQL on Railway) |
| [**adapter-sdk**](https://github.com/synapse-ir/adapter-sdk) | Python SDK + `synapse-validate` CLI |
| [**adapters**](https://github.com/synapse-ir/adapters) | Reference adapter implementations (GPT-4o, Claude 3, Gemini, Llama, and more) |

## Quick Start

```bash
pip install synapse-adapter-sdk
synapse-validate my-adapter.json --check-registry
```

## Links

- 🌐 [Landing page](https://synapse-ir.github.io/)
- 📡 [Live registry](https://registry-production-4b29.up.railway.app/v1/models)
- 📦 [PyPI](https://pypi.org/project/synapse-adapter-sdk/)
- 📖 [Docs](https://synapse-ir.github.io/adapter-sdk/)
