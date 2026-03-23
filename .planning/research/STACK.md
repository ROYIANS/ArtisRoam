# Stack Research

**Domain:** AI-assisted teacher productivity and classroom engagement app
**Researched:** 2026-03-23
**Confidence:** MEDIUM

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| TypeScript | 5.x | Unified typing across frontend/backend | Reduces defects in fast-iterating feature modules |
| Next.js | 15.x | Teacher-facing web app and API edge integration | Fast delivery for web-first UX, built-in routing/SSR |
| NestJS | 11.x | Structured backend modules and service boundaries | Clear domain modules for class management, rewards, AI, games |
| PostgreSQL | 16.x | Source of truth for users/classes/points/events | Strong relational consistency for scoring and auditability |
| Redis | 7.x | Leaderboards, rate limits, short-term cache | Improves responsiveness for classroom live interactions |
| S3-compatible Storage | 2026 API | Certificate assets and generated files | Durable storage for templates, exports, generated media |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| Prisma | 6.x | DB schema + query safety | Multi-module data model and migration management |
| TanStack Query | 5.x | Frontend data fetching/cache | High-frequency classroom UI actions |
| Zod | 3.x | Runtime validation | Validate AI output and API payloads |
| BullMQ | 5.x | Background jobs | AI content generation, export rendering, scheduled summaries |
| OpenAI Node SDK | 4.x | LLM integration | Prompted generation for comments, certificates, game content |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| pnpm workspaces | Monorepo dependency management | Keep app/server/shared types aligned |
| Turborepo | Task orchestration and cache | Faster CI for multi-package project |
| Playwright | End-to-end flow verification | Verify teacher workflows before release |

## Installation

```bash
# Core
pnpm add next react react-dom nestjs @nestjs/core @nestjs/common

# Supporting
pnpm add prisma @prisma/client zod bullmq ioredis openai @tanstack/react-query

# Dev dependencies
pnpm add -D typescript eslint prettier playwright turbo
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Next.js | Nuxt/Remix | Team has strong Vue/Remix expertise and existing components |
| NestJS | Fastify/Express + custom layering | Very small backend with low module complexity |
| PostgreSQL | MySQL | Existing managed MySQL ops stack is already mature |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Spreadsheet-only point tracking | Data drift, poor auditability, no automation hooks | PostgreSQL + event logs |
| AI direct output without moderation | Hallucination and classroom-safety risks | Prompt templates + output validation + teacher confirmation |
| All-in-one monolithic frontend state | Fragile as modules grow (games/rewards/AI) | Feature-scoped state + server-state caching |

## Stack Patterns by Variant

**If single-school deployment:**
- Use one shared database with tenant_id
- Because setup and maintenance are simpler

**If district-level deployment:**
- Use tenant isolation per school and stricter RBAC
- Because privacy boundaries and compliance expectations increase

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| Next.js 15.x | React 19.x | Keep app router patterns consistent |
| NestJS 11.x | Node.js 22 LTS | Stable runtime + modern fetch/streams |
| Prisma 6.x | PostgreSQL 16.x | Supports robust migrations and relation modeling |

## Sources

- Official docs to validate during Phase 1: Next.js, NestJS, Prisma, Redis, OpenAI API
- Domain practice baseline from teacher productivity SaaS and classroom management tooling patterns
- Confidence note: versions should be pinned after `pnpm` lockfile generation

---
*Stack research for: AI teacher classroom tool app*
*Researched: 2026-03-23*
