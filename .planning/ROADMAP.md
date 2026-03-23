# Roadmap: 游艺（教师课堂助手）

## Overview

该路线图先完成账号/班级/权限等底座，再建立可追溯激励闭环（积分 + 宠物成长），随后交付奖状与“循循”AI 助手，再补齐课堂工具箱与周报输出，最后进入上线加固阶段。这样可以在较短周期内交付可用的教师工作流，同时把高风险能力放到后续阶段逐步落地。

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Platform Foundation & Class Setup** - 搭建教师账号、班级和权限基础能力
- [ ] **Phase 2: Reward Ledger & Pet Growth** - 建立可追溯积分系统与班级宠物成长机制
- [ ] **Phase 3: Certificates & Xunxun AI Assistant** - 交付奖状流程与受控 AI 评语能力
- [ ] **Phase 4: Classroom Toolbox & Weekly Reporting** - 提供课堂高频工具并生成班级周报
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

### Phase 3: Certificates & Xunxun AI Assistant
**Goal**: 实现奖状生成导出与“循循”AI 评语/颁奖词生成流程。
**Depends on**: Phase 2
**Requirements**: CERT-01, CERT-02, AIAS-01, AIAS-02
**Success Criteria** (what must be TRUE):
  1. 教师可以基于模板生成并导出奖状，且可追溯历史。
  2. 教师可基于学生关键词快速生成可编辑评语或颁奖词。
  3. AI 生成流程包含基础安全过滤与失败回退。
**Plans**: 3 plans

Plans:
- [ ] 03-01: Build certificate templates, rendering pipeline, and export formats
- [ ] 03-02: Add Xunxun AI orchestration with prompt templates and moderation
- [ ] 03-03: Integrate teacher review workflow and generation audit logs

### Phase 4: Classroom Toolbox & Weekly Reporting
**Goal**: 提供课堂实时工具并形成“课堂行为 -> 数据沉淀 -> 周报输出”闭环。
**Depends on**: Phase 3
**Requirements**: TOOL-01, TOOL-02, TOOL-03, RPT-01
**Success Criteria** (what must be TRUE):
  1. 教师可在课堂中快速使用随机点名、计时、抢答工具。
  2. 抢答与课堂工具可在关键流程中一键联动积分记录。
  3. 教师可一键生成可分享的班级周报摘要。
**Plans**: 3 plans

Plans:
- [ ] 04-01: Implement classroom toolbox (picker, timer, buzzer) and quick actions
- [ ] 04-02: Connect toolbox events with rewards and session records
- [ ] 04-03: Build weekly reporting pipeline and copy-friendly share output

### Phase 5: Launch Hardening & Pilot Readiness
**Goal**: 完成上线前质量、性能、监控和试点发布准备。
**Depends on**: Phase 4
**Requirements**: None (quality hardening phase)
**Success Criteria** (what must be TRUE):
  1. 核心流程具备端到端测试覆盖并通过回归。
  2. 关键页面与操作达到既定性能阈值，课堂工具在弱网场景可降级可用。
  3. 具备日志、告警、发布与回滚预案，可支持小规模试点。
**Plans**: 2 plans

Plans:
- [ ] 05-01: Add observability, performance budgets, and weak-network fallback checks
- [ ] 05-02: Complete pilot release checklist and deployment runbook

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Platform Foundation & Class Setup | 0/3 | Not started | - |
| 2. Reward Ledger & Pet Growth | 0/3 | Not started | - |
| 3. Certificates & Xunxun AI Assistant | 0/3 | Not started | - |
| 4. Classroom Toolbox & Weekly Reporting | 0/3 | Not started | - |
| 5. Launch Hardening & Pilot Readiness | 0/2 | Not started | - |
