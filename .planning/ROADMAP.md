# Roadmap: 教师智能助手（暂定）

## Overview

该路线图先完成账号/班级/权限等底座，再建立可追溯激励闭环（积分 + 宠物成长 + 奖状），随后引入受控 AI 辅助和课堂互动工具，最后进入上线加固阶段。这样可以在较短周期内交付可用的教师工作流，同时把高风险能力放到后续阶段逐步落地。

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Platform Foundation & Class Setup** - 搭建教师账号、班级和权限基础能力
- [ ] **Phase 2: Reward Ledger & Pet Growth** - 建立可追溯积分系统与班级宠物成长机制
- [ ] **Phase 3: Certificates & AI Assistant** - 交付奖状流程与受控 AI 文案助手
- [ ] **Phase 4: Classroom Tools & Mini Games** - 提供课堂实时互动工具并联动激励体系
- [ ] **Phase 5: Launch Hardening & Pilot Readiness** - 完成性能、可观测性和发布准备

## Phase Details

### Phase 1: Platform Foundation & Class Setup
**Goal**: 构建可安全使用的教师端基础系统（认证、班级、学生、分组、权限）。
**Depends on**: Nothing (first phase)
**Requirements**: AUTH-01, AUTH-02, AUTH-03, CLAS-01, CLAS-02, CLAS-03
**Success Criteria** (what must be TRUE):
  1. 教师可以登录后创建并管理自己的班级。
  2. 教师可以维护学生名单和分组，页面交互稳定。
  3. 未授权用户无法访问非本班级数据。
**Plans**: 3 plans

Plans:
- [ ] 01-01: Initialize workspace and authentication flow
- [ ] 01-02: Implement class/student/group domain modules and UI
- [ ] 01-03: Enforce class-level RBAC and baseline integration tests

### Phase 2: Reward Ledger & Pet Growth
**Goal**: 建立奖励事件账本、积分规则和宠物成长闭环。
**Depends on**: Phase 1
**Requirements**: CLAS-04, REWD-01, REWD-02, REWD-03, PET-01, PET-02
**Success Criteria** (what must be TRUE):
  1. 教师可以定义规则并快速给个人/小组加减分。
  2. 每一笔积分变化都有可追溯事件记录。
  3. 班级宠物成长会随着积分进度自动更新。
**Plans**: 3 plans

Plans:
- [ ] 02-01: Build reward rule engine and event-ledger data model
- [ ] 02-02: Deliver in-class point operations and behavior event capture
- [ ] 02-03: Connect pet progression with reward milestones and tests

### Phase 3: Certificates & AI Assistant
**Goal**: 实现奖状生成导出与可控 AI 文案生成流程。
**Depends on**: Phase 2
**Requirements**: CERT-01, CERT-02, AIAS-01, AIAS-02
**Success Criteria** (what must be TRUE):
  1. 教师可以基于模板生成并导出奖状，且可追溯历史。
  2. AI 可以生成文案草稿，并在发布前支持教师编辑确认。
  3. AI 生成流程包含基础安全过滤与失败回退。
**Plans**: 3 plans

Plans:
- [ ] 03-01: Build certificate templates, rendering pipeline, and export formats
- [ ] 03-02: Add AI orchestration service with template prompts and moderation
- [ ] 03-03: Integrate teacher review workflow and generation audit logs

### Phase 4: Classroom Tools & Mini Games
**Goal**: 提供课堂实时互动工具，形成“互动 -> 奖励”联动。
**Depends on**: Phase 3
**Requirements**: TOOL-01, TOOL-02, GAME-01
**Success Criteria** (what must be TRUE):
  1. 教师可在课堂中快速使用随机点名和计时工具。
  2. 教师可发起至少一种轻量互动任务并立即关联积分。
  3. 课堂关键操作可在低步骤下完成，适合实时教学场景。
**Plans**: 3 plans

Plans:
- [ ] 04-01: Implement session toolbar (picker, timer, quick actions)
- [ ] 04-02: Ship first mini-game/task mode with reward hooks
- [ ] 04-03: Optimize classroom interaction UX and reliability checks

### Phase 5: Launch Hardening & Pilot Readiness
**Goal**: 完成上线前质量、性能、监控和试点发布准备。
**Depends on**: Phase 4
**Requirements**: None (quality hardening phase)
**Success Criteria** (what must be TRUE):
  1. 核心流程具备端到端测试覆盖并通过回归。
  2. 关键页面与操作达到既定性能阈值。
  3. 具备日志、告警、发布与回滚预案，可支持小规模试点。
**Plans**: 2 plans

Plans:
- [ ] 05-01: Add observability, performance budgets, and reliability gates
- [ ] 05-02: Complete pilot release checklist and deployment runbook

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Platform Foundation & Class Setup | 0/3 | Not started | - |
| 2. Reward Ledger & Pet Growth | 0/3 | Not started | - |
| 3. Certificates & AI Assistant | 0/3 | Not started | - |
| 4. Classroom Tools & Mini Games | 0/3 | Not started | - |
| 5. Launch Hardening & Pilot Readiness | 0/2 | Not started | - |
