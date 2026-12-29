# Afinia

### Financial intelligence infrastructure for African businesses.

**Afinia turns fragmented bank statements, ledgers, invoices, and mobile money activity into reconciled financial truth, explainable risk, and auditable decisions.**

![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20%20%7C%2022-339933?style=flat-square&logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=next.js&logoColor=white)
![Tests](https://img.shields.io/badge/tests-3%2C100%2B%20passing-2EA043?style=flat-square)

> **Public overview:** This repository contains only the product and engineering summary. Source code, internal documentation, and implementation details remain private. A live code walkthrough is available during interviews.

---

## The problem

African businesses operate across bank statements, spreadsheets, ERPs, invoices, mobile money, and internal ledgers. Financial data is fragmented, reconciliation is manual, mismatches surface late, and finance teams struggle to prove which number is correct.

Generic dashboards and AI chat wrappers do not solve this. Finance needs deterministic controls, traceable evidence, and auditable decisions.

## What Afinia is

Afinia is a full-stack financial intelligence platform that connects fragmented financial activity into one controlled operating loop:

**Ingest -> Normalize -> Reconcile -> Investigate -> Decide -> Govern -> Learn**

It is built for correctness first: exact monetary arithmetic, explicit uncertainty, enforced tenant isolation, auditable decisions, and deterministic financial logic before any AI layer.

## What I built

I designed and built the product and platform end to end: product direction, architecture, data modeling, backend, frontend, testing, and deployment readiness.

- **Financial truth layer:** ingestion, normalization, deduplication, balance integrity, exact minor-unit accounting, cash position, forecasting, liquidity, and working capital analytics.
- **Reconciliation workspace:** matching records, surfacing exceptions, analyzing variances, managing rules and resolutions, and routing items through review queues.
- **Investigation and attention:** case management with evidence, root causes, questions, decisions, timelines, SLA tracking, escalation, and provenance.
- **Underwriting decision support:** deterministic ratio analysis, versioned policies, scenario testing, evidence verification, segregation of duties, and immutable decision snapshots.
- **Enterprise controls:** multi-tenant RBAC, entitlements, audit events, approvals, workflow automation, background jobs, and provider abstraction.
- **Full-stack experience:** a Next.js workspace for operational workflows, dashboards, inspections, and approvals.

## Architecture at a glance

```mermaid
flowchart TB
    WEB["Next.js web application"] --> API["Express API: auth, RBAC, validation"]
    API --> APP["Application services and workflow engine"]
    APP --> DOMAIN["Financial domain engines"]
    APP --> PORTS["Repository and provider ports"]
    PORTS --> DB[("PostgreSQL")]
    APP --> QUEUE[("Redis and background workers")]
    APP --> ADAPTERS["External provider adapters"]
```

Clean architecture keeps domain logic independent of infrastructure. PostgreSQL is the source of truth, background workers handle asynchronous workflows, and external providers sit behind adapter boundaries.

## Selected engineering highlights

- **Exact-money accounting:** monetary values use integer minor units, ratios return explicit missing states instead of fabricated zeros, and cross-currency inputs are rejected rather than silently aggregated.
- **High-integrity financial operations:** transactional consistency, concurrency guards, unique constraints, foreign keys, and rollback tests protect mutations.
- **Multi-tenant security:** organization identity comes from the authenticated session, never the client. Server-side RBAC, audit trails, idempotency, and segregation of duties are enforced in the backend.
- **Substantial relational model:** 146 Prisma models and 24 additive PostgreSQL migrations covering the active platform schema.
- **Provider independence:** AI, banking, FX, billing, email, storage, OCR, and document providers are integrated through ports and deterministic adapters.
- **Verification culture:** 3,100+ automated tests across 253 files, verified on Node 20 and Node 22, plus real PostgreSQL persistence tests, cross-tenant denial checks, and browser acceptance journeys.

## Technology stack

| Area | Technology |
|---|---|
| **Backend** | TypeScript, Node.js, Express, Zod, Pino |
| **Data** | PostgreSQL 17, Prisma 6, Redis 7, BullMQ |
| **Frontend** | Next.js 15, React 19, TanStack Query, Tailwind CSS, Recharts |
| **Architecture** | pnpm monorepo, clean architecture, domain-driven design, event-driven workflows |
| **Infrastructure** | Docker, health and metrics endpoints, environment validation, migration discipline |

## Status

The core platform is implemented and locally verified: identity, financial ingestion and truth, reconciliation, investigations, attention, underwriting, receivables, workflows, private processing, and deal room controls.

Production integrations are adapter-based and enabled per deployment. Source code and internal documentation are private.

## Contact

Designed and built by [Ezawadi](https://github.com/Ezawadi). Open to conversations about backend, platform, and financial infrastructure engineering.

---

**Copyright 2026 Ezawadi. All rights reserved.** This README is a public project overview. The Afinia source code, architecture, internal documentation, and implementation details are private and not licensed for reuse.
