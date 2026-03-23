# Architecture Research

**Domain:** Classroom management and teacher-assistant productivity app
**Researched:** 2026-03-23
**Confidence:** MEDIUM

## Standard Architecture

### System Overview

```
+--------------------------------------------------------------+
|                    Web App (Teacher UI)                      |
|  Class Mgmt | Rewards | Pet Growth | Tools | AI Assistant    |
+-----------------------------+--------------------------------+
                              |
                              v
+--------------------------------------------------------------+
|                   API Layer (NestJS)                         |
| Auth | Classes | Rewards | Certificates | Games | AI Module  |
+-----------------------------+--------------------------------+
                              |
                 +------------+-------------+
                 v                          v
+-------------------------------+   +--------------------------+
| PostgreSQL (source of truth)  |   | Redis / Queue / Cache    |
| users, classes, events, rules |   | leaderboard, jobs, locks |
+-------------------------------+   +--------------------------+
                              |
                              v
+--------------------------------------------------------------+
| Object Storage + External AI Provider                        |
| templates, generated files, prompt/result artifacts          |
+--------------------------------------------------------------+
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| Teacher UI | Fast classroom actions and configuration | Next.js feature routes + shared component library |
| Domain API | Business logic and policy enforcement | NestJS module-per-domain services |
| Reward Engine | Point events, rules, milestones | Transactional service + event table |
| AI Orchestrator | Prompting, moderation, retries | Queue-based async jobs + policy filters |
| Reporting | Weekly summaries and export | Scheduled jobs + materialized summaries |

## Recommended Project Structure

```
apps/
|- admin-web/               # Teacher-facing web app
|- server/                  # NestJS API + background workers
packages/
|- types/                   # Shared DTOs and domain types
|- ui/                      # Shared UI components
|- config/                  # lint/tsconfig/tooling presets
.planning/                  # GSD artifacts
```

### Structure Rationale

- **apps/** keeps deployment boundaries explicit.
- **packages/** enables reuse without tight coupling.
- **Module-per-domain backend** matches evolving feature roadmap.

## Architectural Patterns

### Pattern 1: Modular Monolith First

**What:** Keep one deployable backend with strict internal module boundaries.
**When to use:** Early phases with frequent scope changes.
**Trade-offs:** Fast iteration, but requires discipline to avoid cross-module leaks.

### Pattern 2: Event-Sourced Reward Ledger (lightweight)

**What:** Store immutable point/behavior events and derive balances.
**When to use:** Any rewards system needing auditability and rollback explanation.
**Trade-offs:** More storage, but much stronger traceability than mutable counters.

### Pattern 3: Human-in-the-Loop AI Pipeline

**What:** AI outputs are drafts; teacher confirms before publishing.
**When to use:** Classroom text generation and student-facing content.
**Trade-offs:** Slightly more clicks, but much safer and more trusted.

## Data Flow

### Request Flow

```
Teacher action
  -> Web UI form
  -> API controller
  -> Domain service
  -> DB transaction/event write
  -> Response + cache update
```

### State Management

```
Server state (query cache)
  <-> Feature UI actions
  -> optimistic updates where safe
  -> rollback on validation failure
```

### Key Data Flows

1. **Reward Event Flow:** teacher grants points -> event written -> student score recalculated -> pet stage updated.
2. **Certificate Flow:** teacher selects student/template -> AI draft optional -> teacher edits -> export file generated.
3. **Class Tool Flow:** timer/random picker action -> optional reward event -> class session history record.

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-500 teachers | Single region app + single DB instance |
| 500-5k teachers | Read replicas, queue workers, caching hot paths |
| 5k+ teachers | Partition by tenant/school, dedicated worker pools |

### Scaling Priorities

1. **First bottleneck:** certificate export and AI generation latency -> solve with queues and caching.
2. **Second bottleneck:** leaderboard/session queries -> solve with precomputed aggregates and Redis.

## Anti-Patterns

### Anti-Pattern 1: Embedding AI logic into every feature directly

**What people do:** each module calls AI provider ad hoc.
**Why it's wrong:** no consistent moderation, retries, quotas, or observability.
**Do this instead:** central AI orchestration module with reusable policies.

### Anti-Pattern 2: Mutable score totals without event history

**What people do:** update a single points column directly.
**Why it's wrong:** hard to explain disputes and impossible to reconstruct history.
**Do this instead:** append-only event ledger + derived balances.

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| OpenAI API | Centralized AI service wrapper | enforce prompt templates and output validation |
| S3-compatible storage | Signed upload/download URL | avoid passing large binary data through API |
| Email/notification provider | async queue jobs | avoid blocking teacher interactions |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| rewards -> pets | domain event | decouple rule changes from UI flows |
| class-tools -> rewards | explicit command | keep optional and user-controlled |
| ai -> certificates | draft payload contract | teacher confirms before publish |

## Sources

- Architecture patterns from productivity SaaS and gamified education tooling
- Official docs to validate in implementation phase: Next.js, NestJS, Prisma, Redis, OpenAI
- Practical pattern selection for greenfield modular monolith projects

---
*Architecture research for: teacher classroom assistant domain*
*Researched: 2026-03-23*
