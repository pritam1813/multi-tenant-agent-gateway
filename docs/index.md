# Multi-Tenant AI Agent Gateway

**Status:** Active build (MVP in progress) — architecture spec & live roadmap preview.

- **Repo:** [github.com/pritam1813/multi-tenant-agent-gateway](https://github.com/pritam1813/multi-tenant-agent-gateway)
- **Planned Runtime:** FastAPI, MCP-style tool boundaries, PostgreSQL (`pgvector`), Redis workers, Cloud Run

## Core Guarantees
1. **Tenant isolation:** Scoped API keys, configs, credentials, and logs per client.
2. **Human-in-the-loop gates:** Read tools run automatically; write actions pause for approval.
3. **Idempotent async runs:** Deduplicated webhook triggers with retries and cost accounting.
