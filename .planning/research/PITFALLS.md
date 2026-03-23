# Pitfalls Research

**Domain:** Teacher classroom engagement and management app
**Researched:** 2026-03-23
**Confidence:** MEDIUM

## Critical Pitfalls

### Pitfall 1: Reward Rules Feel Arbitrary

**What goes wrong:**
Teachers and students cannot understand why points or pet growth changed.

**Why it happens:**
Rules are hard-coded without transparent rule display or event history.

**How to avoid:**
Define explicit rule catalog, store immutable events, show “why” for each score change.

**Warning signs:**
Frequent teacher confusion, manual corrections, student disputes.

**Phase to address:**
Phase 2 (Reward engine and pet progression).

---

### Pitfall 2: AI Output Is Unsafe or Off-Tone

**What goes wrong:**
Generated comments/certificates contain inappropriate phrasing or unrealistic claims.

**Why it happens:**
No constrained prompts, no moderation, no teacher approval gate.

**How to avoid:**
Template prompts, safety filters, banned term checks, always require teacher confirmation.

**Warning signs:**
Teachers frequently delete AI output entirely, low reuse rate.

**Phase to address:**
Phase 3 (AI assistant).

---

### Pitfall 3: Classroom Interaction Is Too Slow

**What goes wrong:**
Tool takes too many clicks during class, teachers stop using it live.

**Why it happens:**
Desktop-style complex UI and lack of session-mode shortcuts.

**How to avoid:**
Design quick actions, keyboard shortcuts, session toolbar, minimal modal depth.

**Warning signs:**
Most events are backfilled after class instead of in real time.

**Phase to address:**
Phase 1 and Phase 4.

---

### Pitfall 4: Scope Explosion Into Full School ERP

**What goes wrong:**
Roadmap absorbs unrelated admin features and delays launch.

**Why it happens:**
No strict v1 boundary and no explicit out-of-scope register.

**How to avoid:**
Maintain REQ traceability, enforce core-value filter for all new requests.

**Warning signs:**
Frequent roadmap rewrites, low completion rate per phase.

**Phase to address:**
Phase 1 planning governance.

---

### Pitfall 5: Data Privacy and Permissions Are Afterthoughts

**What goes wrong:**
Student data overexposure or role misuse across classes.

**Why it happens:**
Auth exists, but no per-class authorization model and audit logs.

**How to avoid:**
Tenant/class RBAC, least privilege, immutable audit events, retention policy.

**Warning signs:**
Teachers can access classes they do not own; no access logs.

**Phase to address:**
Phase 1 baseline architecture.

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Store only current points total | Fast to ship | No auditability and hard dispute handling | Never for this product |
| Hardcode reward formulas in UI | Quick demo | Rule changes require frontend redeploy | Only prototype, not production |
| Inline AI calls from controllers | Fewer files | Poor retries/quotas/monitoring | Never once real users exist |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| AI provider | No timeout/retry budget | Queue jobs with retry policy and fallback templates |
| Object storage | Public bucket for convenience | Signed URLs + strict ACL |
| Email notifications | Send synchronously on request path | Async dispatch with dead-letter handling |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Recompute leaderboards on each request | Slow class dashboard | Precompute aggregates + cache | 100+ students / class history |
| Generate certificate assets synchronously | Button freezes | Async generation + progress status | Burst usage after events |
| Large session logs without pagination | UI stalls | Cursor pagination + filters | Weeks of continuous usage |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Missing class-level authorization | Cross-class data leakage | Enforce RBAC on every data query |
| Logging raw AI prompts with student PII | Privacy incident | Redact PII and limit retention |
| Trusting client-side point calculations | Score tampering | Server-authoritative reward computation |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Feature-first navigation | Teachers cannot find daily actions quickly | Session-first dashboard with quick actions |
| Long setup before first reward | Low activation | Starter templates and one-click default rules |
| No visual progress for class pet | Students disengage | Clear milestone map + celebratory feedback |

## "Looks Done But Isn't" Checklist

- [ ] **Reward Engine:** often missing audit replay - verify every score has source event.
- [ ] **Certificates:** often missing export quality checks - verify print-safe and mobile-share formats.
- [ ] **AI Assistant:** often missing fallback path - verify teacher can complete workflow without AI.
- [ ] **Class Tools:** often missing session persistence - verify timers/events survive refresh.

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Wrong reward formulas | MEDIUM | Recompute from event ledger and publish correction log |
| Unsafe AI output incident | HIGH | Disable template, patch moderation, notify impacted users |
| Performance degradation in class time | MEDIUM | Enable cache fallback mode and queue-heavy operations |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Arbitrary reward rules | Phase 2 | Rules and event replay tests pass |
| Unsafe AI output | Phase 3 | Moderation tests + manual approval gate present |
| Slow classroom interaction | Phase 4 | In-class key flows finish within target latency |
| Scope explosion | Phase 1 | Requirements traceability remains 100% |
| Privacy/permission gaps | Phase 1 | RBAC + audit logs validated |

## Sources

- Common failure modes in gamification and education productivity products
- Security and reliability practices for AI-assisted content workflows
- Operational lessons from classroom real-time interaction tools

---
*Pitfalls research for: teacher classroom assistant domain*
*Researched: 2026-03-23*
