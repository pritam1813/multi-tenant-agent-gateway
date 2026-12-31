# Multi-Tenant AI Agent Gateway

A full-stack control plane and backend runtime for B2B AI agent agencies to host, isolate, govern, and observe AI agents across multiple clients.

> **Status:** Active build (MVP in progress). Core architecture, API contracts, and UI flows are documented here while the runtime and dashboard are being implemented.

## Why This Exists

Agencies and startups building AI agents for multiple clients usually hit the same operational walls before prompt quality even matters:

- **Tenant isolation:** Client A's instructions, documents, API keys, and tool calls must never leak into Client B's runs.
- **Safe side effects:** Read actions can run automatically, but write actions (CRM updates, bookings, outbound messages) need human approval.
- **Burst & failure resilience:** LLM calls are slow and third-party APIs rate-limit; webhook retries must be idempotent and backgrounded.
- **Cost & audit visibility:** Every run needs structured logs for latency, token usage, retries, and tool errors.

## Planned Architecture

```text
Client Webhooks / Dashboard UI
        │
        ▼
[ FastAPI Control Plane ]  ──► Per-tenant API keys, RBAC, Idempotency-Key
        │
        ├──► PostgreSQL (tenants, agent_configs, runs, approvals, audit_logs)
        ├──► Redis Queue (async jobs, rate limits, dead-letter tracking)
        │
        ▼
[ Agent Worker (Async) ]
        │
        ├──► Agent Loop (model routing + structured tool calls)
        ├──► MCP-Style Tool Boundary (scoped credentials, schema validation, retries)
        └──► Approval Gate (pauses write actions -> Approval Inbox)
```

## Full-Stack Scope (MVP)

| Layer | Planned Component | Key Responsibilities |
| :--- | :--- | :--- |
| **Control Plane API** | FastAPI | Tenant auth, idempotent `/v1/agents/{id}/runs`, webhook ingestion, SSE/callback status |
| **Queue & Workers** | Redis + Python Worker | Async execution, exponential backoff, tenant concurrency caps, dead-letter handling |
| **Persistence** | PostgreSQL (`pgvector`) | Isolated configs, run checkpoints, approval states, token/cost ledger |
| **Tool Layer** | MCP-style connectors | Read/write tool split, per-client secrets, sample clinic/lead-intake tools |
| **Dashboard UI** | Web Console (3 views) | Client/agent setup, Human-in-the-Loop approval inbox, run & cost inspector |

## Proposed Repo Structure

```text
multi-tenant-agent-gateway/
├── README.md
├── docker-compose.yml
├── docs/
│   └── architecture.md
├── backend/
│   ├── app/
│   │   ├── api/            # Auth, tenants, runs, webhooks, approvals
│   │   ├── core/           # Config, idempotency, rate limiting, cost tracking
│   │   ├── agents/         # Agent runner, state transitions, approval pauses
│   │   ├── tools/          # MCP-style tool registry & mock/real connectors
│   │   └── db/             # Models, migrations, pgvector queries
│   └── tests/
├── worker/
│   └── consumer.py         # Queue worker, retries, dead-letter handling
└── frontend/               # Client console, approval inbox, run inspector
```

## Build Roadmap

1. **Foundation:** Auth/tenant scoping, Postgres schema, idempotent run endpoint, `docker-compose.yml`.
2. **Agent + Tools:** One working tool-calling loop, read vs. write tool split, approval pause/resume flow.
3. **Reliability & Cost:** Redis worker, retry/backoff, per-tenant token & latency accounting, eval fixtures.
4. **Full-Stack Demo:** Minimal 3-screen UI + recorded walkthrough of a failed tool retry and approval gate.
