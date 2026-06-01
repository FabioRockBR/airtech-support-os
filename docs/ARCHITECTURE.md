# Architecture — Airtech Support OS

> **High-level, source-free overview.** This document describes the publicly-stated shape of Airtech Support OS at the same level of detail as [airtechsupport.net](https://airtechsupport.net). It deliberately omits internal hostnames, file paths, table names, deployment specifics, and anything that would constitute an attack surface map. The source is proprietary and private.

---

## One sentence

A maintenance operator works one conversation; a deterministic orchestrator routes the problem to seven specialist AI coworkers; the coworkers act through the customer's own Google Workspace under a server-enforced permission matrix; the platform keeps only short-lived case summaries, and a human holds every send button.

## The layered view

```
┌──────────────────────────────────────────────────────────────┐
│  OPERATOR SURFACES                                             │
│  Telegram (entry) · Live voice · Mission Control · War Room   │
│  The Crew · Shared Tools · Fleet · Knowledge                  │
└───────────────────────────────┬──────────────────────────────┘
                                 │
                                 ▼
┌──────────────────────────────────────────────────────────────┐
│  ORCHESTRATION  (deterministic)                               │
│  n8n orchestrator workflow — triage & routing by lane         │
│   Orchestrator → Cortana · Morpheus · Master Chief            │
│                  Moss · Hashief · Echo-419                     │
└───────────────────────────────┬──────────────────────────────┘
                                 │  per-role permission matrix
                                 │  enforced SERVER-SIDE at the
                                 │  specialist boundary
                                 ▼
┌──────────────────────────────────────────────────────────────┐
│  SHARED TOOLSET  =  the customer's own Google Workspace       │
│  Gmail (DRAFT-only) · Drive · Sheets · Docs · Calendar        │
│  Forms · NotebookLM (RAG over the Drive corpus)               │
│  → artefacts stay in the customer's own Workspace             │
└───────────────────────────────┬──────────────────────────────┘
                                 │  short-lived summaries only
                                 ▼
┌──────────────────────────────────────────────────────────────┐
│  PLATFORM DATA LAYER                                          │
│  PostgreSQL + pgvector   cases · events · auth · fleet        │
│  Redis                   queue · refresh-token store          │
│  Vector KB (ATA-tagged)  technical-manual retrieval           │
│  (platform keeps only short-lived case-summary strings)       │
└──────────────────────────────────────────────────────────────┘

  EDGE   Cloudflare Tunnel + DNS  —  TLS · WAF · per-host routing
  SITE   Next.js / React  —  marketing + multi-step onboarding wizard

  OPS SPINE  (no LLM in the loop)
  sentinel state machine · watchdog · integrity / drift auditor
  scheduled maintenance  →  alerts to a messaging channel
```

## Design principles

**1. Deterministic where it matters, probabilistic where it pays.**
The orchestrator that decides *who handles what* is an n8n workflow, not a model improvising. LLMs are used for reasoning inside a specialist's lane. This is the single most important property: it makes routing reproducible and the whole system auditable. Models that drive the build are strictly build-time tooling and never sit in the production request path.

**2. The tools are the customer's, not the platform's.**
The shared toolset *is* the customer's Google Workspace. Agents draft emails, write Docs, update Sheets, read Drive, and run RAG over the customer's own corpus. The artefacts they produce live where the customer already keeps their records. The platform itself retains only short-lived summary strings for dashboard auditing; the customer's records stay in their own Workspace. For on-premise Enterprise SBX, the entire system runs on customer-owned hardware and data never leaves the premises.

**3. Permissions are enforced at the boundary.**
There is one OAuth admin consent and one per-role permission matrix. A specialist can only reach the tools its role grants — checked server-side, with a structured refusal on a misrouted call. The minimum scope set is published openly for Marketplace review rather than hidden. The audit trail lives in the Workspace admin console and in the orchestration layer.

**4. A human holds the send button.**
Gmail is draft-only by default, behind a feature flag. Every agent email lands in Drafts for review. Nothing auto-sends. Human-in-the-loop is a structural property, not a guideline.

**5. The system heals itself without calling a model.**
An ops spine — a sentinel state machine, a watchdog, and an integrity/drift auditor, plus scheduled maintenance — handles health, recovery, and alerting on its own. Operational alerts go to a messaging channel, never to an LLM in the runtime path. Reliability does not depend on a model being available or correct.

## Multi-tenancy and operations

- **Tenant isolation** is scaffolded per-tenant (schema-, project-, and collection-per-tenant patterns) so one customer's data and knowledge never bleeds into another's.
- **Schema migrations** are idempotent and numbered, written so they can be applied safely to a running database.
- **A durable job queue** built on PostgreSQL drives onboarding, transactional email, and knowledge-base ingestion — no work is lost if a worker restarts.
- **Versioned restore points** provide snapshot-and-restore for safe rollback after a meaningful change.
- **Customer-identifying detail is kept out of agent output by default**, so operator and airline identity isn't surfaced where it shouldn't be.

## The request, end to end

1. The operator sends a message (text, voice, or photo) in Telegram, or speaks on the Live surface.
2. The orchestrator triages it and routes to the right specialist lane.
3. The specialist reasons within its lane and, where needed, acts through the customer's Workspace — drafting an email, writing a Doc, running RAG over the Drive corpus — always within its granted scopes.
4. The interaction becomes a War Room case with a live, multi-lane timeline; the case is summarized into a short audit string and added as a node to the Knowledge graph.
5. The operator reviews the draft output and clicks Send. The trail is in Workspace and in the orchestration layer.

---

*High-level overview only. For the product itself, see [airtechsupport.net](https://airtechsupport.net). Source is proprietary and private.*