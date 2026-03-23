# Feature Research

**Domain:** Teacher classroom tools + AI assistance + gamified rewards
**Researched:** 2026-03-23
**Confidence:** MEDIUM

## Feature Landscape

### Table Stakes (Users Expect These)

Features users assume exist. Missing these = product feels incomplete.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Class roster and grouping | Teachers need quick student management before any reward logic | LOW | Must support import + manual add |
| Points and behavior logging | Core of daily classroom incentive workflows | MEDIUM | Needs audit trail and undo |
| Certificate template + export | Immediate visible reward outcome for students | MEDIUM | PDF/image export required |
| Session classroom tools (timer, random picker) | Common classroom interaction routines | LOW | Must be one-click access |
| History and basic analytics | Teachers need to explain decisions to parents/school | MEDIUM | Weekly trend summaries are enough for v1 |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Class pet growth engine | Turns reward tracking into long-term engagement loop | MEDIUM | Needs transparent growth rules |
| AI generated reward comments/certificate text | Saves teacher writing time and improves personalization | MEDIUM | Human-in-the-loop approval required |
| AI mini-game content generation | Rapidly creates new classroom activities | HIGH | Requires safety filters and fallback templates |
| Behavior-to-goal recommendation | Suggests interventions based on trend | HIGH | Better as v1.x after enough data |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Student social feed | Feels modern and engaging | High moderation/safety burden, drifts from teacher productivity | Keep teacher-controlled classroom board only |
| Full LMS replacement | “One app for all school workflows” | Huge scope explosion and long delivery cycle | Integrate selectively via import/export |
| Real-time multiplayer mini-game platform | Fun demo value | Heavy infra and content QA burden | Curated turn-based/simple interaction games |

## Feature Dependencies

```
Class roster
    -> requires -> Teacher auth and class ownership
Points ledger
    -> requires -> Class roster
Class pet growth
    -> requires -> Points ledger
Certificate generation
    -> enhances -> Points ledger and pet milestones
AI content assistant
    -> requires -> Prompt templates + moderation rules
Mini-games
    -> enhances -> Points ledger (reward events)
```

### Dependency Notes

- **Points ledger requires class roster:** points cannot be assigned reliably without student identity.
- **Class pet growth requires points ledger:** growth stages should come from transparent rules tied to points.
- **AI assistant requires moderation:** generated text must pass policy checks and allow teacher edits.

## MVP Definition

### Launch With (v1)

- [ ] Teacher account + class roster and grouping - foundational workflow
- [ ] Points/behavior event ledger - core data loop
- [ ] Certificate templates + export - immediate reward outcome
- [ ] Class pet basic growth rules - sticky engagement mechanism
- [ ] Essential classroom tools (timer/random picker) - daily utility

### Add After Validation (v1.x)

- [ ] AI feedback/comment assistant - add after baseline trust in data model
- [ ] Weekly AI summary for class behavior trends - add when enough event history exists
- [ ] Additional mini-game packs - add based on teacher usage metrics

### Future Consideration (v2+)

- [ ] Parent communication module - defer until teacher workflow is stable
- [ ] Cross-class school analytics dashboard - defer due governance complexity

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Class roster/grouping | HIGH | LOW | P1 |
| Points ledger | HIGH | MEDIUM | P1 |
| Certificate generator | HIGH | MEDIUM | P1 |
| Class pet growth | HIGH | MEDIUM | P1 |
| AI content assistant | HIGH | MEDIUM | P2 |
| Weekly trend insights | MEDIUM | MEDIUM | P2 |
| Mini-game content generation | MEDIUM | HIGH | P3 |

**Priority key:**
- P1: Must have for launch
- P2: Should have, add when possible
- P3: Nice to have, future consideration

## Competitor Feature Analysis

| Feature | Competitor A | Competitor B | Our Approach |
|---------|--------------|--------------|--------------|
| Reward system | Badge/points centered | Sticker + praise centered | Points + class pet growth narrative |
| Classroom utilities | Separate tools pages | Limited utility set | Unified toolbar optimized for in-class speed |
| AI assistance | Generic content generation | No AI | Teacher-safe templates + constrained generation |

## Sources

- Typical classroom management and reward apps feature sets
- Teacher workflow pain points from common classroom routines
- Product strategy inference for education productivity software

---
*Feature research for: teacher classroom tool app*
*Researched: 2026-03-23*
