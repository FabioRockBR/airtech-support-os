# Airtech Support OS

> A multi-tenant aviation-maintenance AI platform — one operator stays in command while seven specialist AI coworkers work a problem as a crew, sharing one institutional memory and one Google identity.

[![Status](https://img.shields.io/badge/Status-LIVE_·_2026-009B3A?style=flat)](https://airtechsupport.net)
[![n8n](https://img.shields.io/badge/Orchestration-n8n-EA4B71?style=flat&logo=n8n&logoColor=white)](https://n8n.io)
[![FastAPI](https://img.shields.io/badge/Dashboard-FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Google Workspace](https://img.shields.io/badge/Built_on-Google_Workspace-4285F4?style=flat&logo=google&logoColor=white)](https://workspace.google.com)
[![Source](https://img.shields.io/badge/Source-Proprietary_·_Private-555555?style=flat)](#source-is-private--this-is-a-case-study)

---

> **Source is private — this is a case study.**
> Airtech Support OS is a proprietary, revenue-bearing product. This repository ships **no source code, no secrets, no customer data, no fleet records**. It is an architecture-and-capability overview written to document the engineering, at or below what is already public on **[airtechsupport.net](https://airtechsupport.net)**. If you want to see it run, that's the place.

---

## Overview

**Airtech Support OS — Aviation Maintenance, Rendered as Instrument.**

A maintenance operator opens one conversation and stays in command. Behind it, seven specialist AI coworkers — triage, line maintenance, troubleshooting, AOG authority, planning, quality, parts — work the problem together as a crew. They share one institutional memory and one Google identity, so a question asked in Telegram becomes a documented case with a timeline, an audit trail, and a dispatch-ready output, without the operator ever leaving the conversation.

It is live in 2026, built on Google Workspace, and sold by the seat. This case study explains how it's put together.

## The problem

In a maintenance organization, the knowledge that resolves an AOG event lives in three places at once: the technical manuals (AMM, SBs, ADs and their revisions), the regulatory record-keeping obligations (EASA Part-M / Part-145, FAA FAR 121), and the heads of the people who've seen it before. Getting from "the operator messages a problem" to "a compliant, dispatch-ready memo" means crossing all three — and today that crossing is manual, slow, and lossy. The MEL/TLB cycle drags. War-room responses lag. Institutional memory walks out the door at the end of a shift.

The hard part isn't a chatbot that answers questions. It's making a system that an aviation organization can **trust and audit**: every case documented, every action attributable, every artefact kept inside the customer's own boundary, and a human always holding the final click.

## What it does

One operator, seven coworkers, seven surfaces.

**The crew** — each a specialist persona with its own lane:

| Coworker | Role |
|---|---|
| **Orchestrator** | Triage & coordination — routes the problem to the right specialist |
| **Cortana** | Technical maintenance lead |
| **Morpheus** | Troubleshooting & TLB |
| **Master Chief** | Management authority / AOG |
| **Moss** | MOC · planning |
| **Hashief** | Quality / CAMO auditor (EASA Part-M / Part-145, FAR 121) |
| **Echo-419** | Parts & logistics |

**The surfaces** the operator works in:

- **Mission Control** — the operator's home base
- **War Room** — a Telegram conversation becomes a case with a live timeline
- **The Crew** — per-coworker bio, lane, and telemetry
- **Shared Tools** — every coworker inherits the same toolset
- **Live** — push-to-talk voice (Whisper speech-to-text, persona-matched text-to-speech), sub-three-second turnaround
- **Fleet** — live ADS-B aircraft tracking via OpenSky (callsign, altitude, ground speed)
- **Knowledge** — a force-directed institutional brain where every case becomes a node

The toolset, bundled as **Google Suite Plus**, is the customer's own Google Workspace: Gmail, Drive, Sheets, Docs, Calendar, Forms, and NotebookLM for retrieval over the Drive corpus (search across SBs, ADs, AMM revisions). Every coworker inherits every tool.

**A human always holds the send button.** Gmail is **draft-only** by default — every agent-written email lands in the customer's Drafts for human review. The operator clicks Send.

## Architecture (high-level)

The runtime is **n8n + HTTP tool services + shared backends + a FastAPI dashboard + a Next.js marketing and onboarding site.** There is no LLM in the production request path doing orchestration by improvisation — a deterministic orchestrator workflow routes work, and an ops spine of host-level daemons handles health and self-healing independent of any model.

```
                         OPERATOR
              Telegram · Live voice · Dashboard
                            │
                            ▼
                  ┌───────────────────┐
                  │   Orchestrator    │   triage & routing
                  │  (n8n workflow)   │
                  └─────────┬─────────┘
                            │  dispatches by lane
          ┌─────────────────┼─────────────────┐
          ▼                 ▼                 ▼
     Specialist        Specialist        Specialist
     coworkers …       coworkers …       coworkers …
          │   per-role permission matrix, enforced
          │   server-side at the specialist boundary
          ▼
   ┌──────────────────────────────────────────────┐
   │  Shared toolset  =  the customer's Workspace  │
   │  Gmail (DRAFT-only) · Drive · Sheets · Docs   │
   │  Calendar · Forms · NotebookLM (RAG)          │
   └──────────────────────────────────────────────┘
          │
          ▼
   ┌──────────────────────────────────────────────┐
   │  Platform data layer  (short-lived only)      │
   │  Postgres + pgvector · Redis · vector KB      │
   │  cases · events · auth · fleet                │
   └──────────────────────────────────────────────┘

   Edge: Cloudflare Tunnel + DNS  (TLS · WAF · per-host routing)
   Ops:  sentinel · watchdog · integrity auditor → alerts to a
         messaging channel, never to an LLM in the request path
```

**Where the data lives.** Artefacts stay in the customer's own Google Workspace; the platform retains only short-lived case-summary strings for dashboard auditing. Customer-identifying detail is kept out of agent output by default. For Enterprise SBX, the whole system installs on customer-owned hardware in the customer's hangar, so data never leaves the premises.

**How permissions work.** One OAuth admin consent, one per-role permission matrix. The minimum set of scopes is published openly for Marketplace review — Workspace (gmail.compose, drive.readonly, spreadsheets, documents), Calendar (calendar.events), Forms (forms.body, forms.responses.readonly), and NotebookLM (drive.readonly). Permissions are enforced **server-side at the specialist boundary**: a misrouted call is refused, not best-effort'd. The audit trail lives in the Workspace admin console and in n8n.

Full prose and the safe diagram: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Engineering highlights

- **Deterministic orchestration, probabilistic reasoning — kept apart.** The orchestrator is an n8n workflow, not an LLM winging it. Specialist personas run as sub-workflows or direct personas behind a planner. LLMs do reasoning; code does execution and routing. That separation is what keeps the system auditable.
- **A real case-timeline model.** A Telegram message becomes a War Room case with multiple perspective lanes and live, server-pushed updates — so the operator and the crew see the same case evolve in real time.
- **Permission enforcement at the boundary, not the prompt.** The per-role matrix is checked server-side; an agent can't reach a tool it isn't entitled to, regardless of what it "decides."
- **Human-in-the-loop by construction.** Draft-only Gmail behind a feature flag means no agent ever auto-sends. The compliance posture is a property of the architecture, not a policy memo.
- **Durable memory and a self-building knowledge graph.** Every case becomes a node in the institutional brain; retrieval is grounded in the customer's own technical corpus (ATA-tagged vector KB + NotebookLM over Drive).
- **An ops spine that doesn't need an LLM.** A sentinel state machine, a watchdog, and an integrity/drift auditor handle self-healing and alerting on their own; incidents go to a messaging channel, never to a model in the runtime path.
- **Multi-tenant scaffolding.** Per-tenant isolation (schema / project / collection), idempotent numbered SQL migrations, versioned restore points for safe rollback, and a durable Postgres-backed job queue for onboarding, email, and KB-ingestion work.
- **Sold by the seat.** Enterprise customers get per-seat deployments; the product onboards self-serve through a multi-step web wizard (verify → checkout → provision) and bills across tiers.

## Capabilities (publicly described)

- **Channels** — Telegram-first; text + voice (Whisper STT, persona-matched TTS, sub-3-second turnaround); photo OCR of placards, part numbers, and ECAM messages.
- **Languages** — English and Brazilian Portuguese.
- **Knowledge** — institutional KB plus fleet-specific manuals (B737 Classic / NG, B757).
- **Regulatory framing** — designed to support EASA Part-M / Part-145 and FAA FAR 121 record-keeping via dual logging and case cross-referencing. Records and artefacts live inside the customer's own Google Workspace tenant, under their existing Workspace security and compliance controls.
- **Public demo** — *"Try Cortana"*: one free question per browser-tab session on the Lead tier, on the marketing site.

## Tech

```
Orchestration     n8n (self-hosted) — orchestrator + specialist workflows
Dashboard/Auth    FastAPI · Python 3.13
Marketing/Onboard Next.js 15 · React 19
Data & memory     PostgreSQL 16 + pgvector · Redis · self-hosted vector KB (ATA-tagged)
Edge              Cloudflare Tunnel + DNS (TLS · WAF · per-host routing)
Channels          Telegram Bot API (voice / text / photo)
Voice             Whisper STT · persona-matched TTS
Fleet             OpenSky ADS-B
AI models         OpenAI GPT-4.1 (primary workforce + specialist)
                  Google Gemini embeddings (vector embeddings)
                  Anthropic Claude (build-time engineering only — never in the runtime path)
Deploy            Docker Compose
```

## Where to see it

- **Product:** [airtechsupport.net](https://airtechsupport.net) — pricing, the crew, the surfaces, and the live demo.
- **Open-source companion:** [`cortana-ai-os`](https://github.com/FabioRockBR/cortana-ai-os) — a self-hostable AI agent platform for airline maintenance, three deployment tiers, each a complete Docker stack with its own AI agent, vector DB, and document ingestion. That repo is the part that's open; this one explains the product built on the same ideas.

## Status

`LIVE · 2026` · built on Google Workspace · Google Workspace Marketplace listing in review.

---

*This is a case study of a proprietary system. No source, secrets, customer data, or fleet records are published here — only what is already public on [airtechsupport.net](https://airtechsupport.net).*

*Built by [Fabio Silva](https://github.com/FabioRockBR) — AI automation & systems engineering. Available for freelance n8n / RAG / AI-agent work: [aerotechsupport.net](https://aerotechsupport.net).*