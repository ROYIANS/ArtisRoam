# Project Research Summary

**Project:** 教师智能助手（暂定）
**Domain:** Teacher productivity + classroom engagement + AI assistance
**Researched:** 2026-03-23
**Confidence:** MEDIUM

## Executive Summary

该项目属于“高频教学场景下的轻量生产力工具”，成功关键不在于功能堆叠，而在于课堂中的可用性和稳定性。研究显示，v1 应优先建立可解释的班级管理与激励数据闭环，再叠加可控的 AI 辅助能力。

推荐采用 Web-first + 模块化后端架构，先实现班级管理、积分事件、奖状生成和基础课堂工具，形成最小可用产品。AI 相关能力应通过“模板化 + 人工确认”方式上线，确保教育场景安全与可控。

最大风险是范围膨胀与课堂体验不顺滑；缓解策略是用 REQUIREMENTS traceability 严格控 scope，并将“课堂实时操作效率”作为每个阶段的验收标准之一。

## Key Findings

### Recommended Stack

推荐 TypeScript 全栈（Next.js + NestJS + PostgreSQL + Redis + Queue + Object Storage）作为核心组合。该组合对快速迭代、模块化扩展和审计追踪友好，适合同时承载管理工具、激励引擎和 AI 任务流。

**Core technologies:**
- **Next.js**: 教师端 Web 应用 - 支持快速交付和路由组织
- **NestJS**: 后端领域模块 - 便于按班级管理/奖励/AI/小游戏拆分
- **PostgreSQL**: 事件与业务主数据 - 支持可追溯奖励体系
- **Redis + Queue**: 排行榜缓存和异步任务 - 保障课堂高峰响应

### Expected Features

**Must have (table stakes):**
- 班级名册与分组管理
- 积分/行为事件记录
- 奖状模板与导出
- 课堂基础工具（计时、随机点名）

**Should have (competitive):**
- 班级宠物成长系统
- AI 评语/激励文案助手（教师确认后使用）

**Defer (v2+):**
- 家长沟通中心
- 跨校级深度管理报表

### Architecture Approach

架构上建议“模块化单体优先”，通过领域模块和事件日志保证可解释性，再按压力点逐步优化。核心组件包括：班级管理模块、奖励事件引擎、奖状/导出服务、AI 编排模块、课堂工具会话层。

**Major components:**
1. **Class Management** - 管理教师、班级、学生、分组
2. **Reward & Pet Engine** - 处理积分、成长阶段、里程碑
3. **Certificate & Export** - 模板渲染与文件导出
4. **AI Orchestrator** - 模板化生成、审核、重试与日志
5. **Classroom Toolkit** - 课堂实时交互工具

### Critical Pitfalls

1. **奖励规则不可解释** - 使用事件账本和规则目录避免争议
2. **AI 输出不安全** - 强制模板与教师确认流程
3. **课堂操作太慢** - 以“低点击路径 + 快捷入口”设计交互
4. **范围失控** - 维护明确 out-of-scope 与阶段边界
5. **隐私与权限后置** - Phase 1 就落实 RBAC 与审计

## Implications for Roadmap

Based on research, suggested phase structure:

### Phase 1: Platform Foundation & Class Management
**Rationale:** 所有后续功能都依赖账号、班级、学生和权限基础。
**Delivers:** Teacher auth, class roster, grouping, baseline audit logs.
**Addresses:** 班级管理 table stakes。
**Avoids:** 权限和数据边界风险。

### Phase 2: Reward Ledger, Pet Growth, Certificate Pipeline
**Rationale:** 先形成可解释激励闭环，再做 AI 增强。
**Delivers:** 积分事件、宠物成长规则、奖状模板/导出。
**Uses:** Postgres event model + object storage。
**Implements:** Reward engine 和 certificate 模块。

### Phase 3: AI Teaching Assistant
**Rationale:** 在核心业务稳定后引入 AI，降低风险。
**Delivers:** 评语/奖状文案生成、小游戏素材生成（受控）。
**Uses:** Queue + moderation + teacher approval workflow。

### Phase 4: Classroom Tools & Lightweight Games
**Rationale:** 连接日常课堂高频行为，提高使用粘性。
**Delivers:** 计时器、随机点名、抢答/互动任务、奖励联动。

### Phase 5: Insights, Hardening, and Launch Readiness
**Rationale:** 发布前完成可观测性、性能与质量闭环。
**Delivers:** 周报洞察、监控告警、E2E 稳定性与发布清单。

### Phase Ordering Rationale

- 班级与权限是所有功能依赖，必须先完成。
- 奖励事件先于 AI，确保 AI 有可靠上下文输入。
- 课堂工具在激励模型后接入可直接复用奖励链路。
- 最后统一做性能与上线治理，降低返工。

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 3:** AI 安全策略、prompt 模板治理、成本控制策略
- **Phase 5:** 真实课堂负载下的性能阈值与容量策略

Phases with standard patterns (skip research-phase):
- **Phase 1:** 认证、RBAC、班级 CRUD 为成熟模式
- **Phase 2:** 事件账本 + 导出流程有明确实现路径

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | 组合成熟，但具体版本需实际锁定验证 |
| Features | HIGH | 与教师场景高频需求一致 |
| Architecture | MEDIUM | 模块边界清晰，需结合实现细节微调 |
| Pitfalls | HIGH | 风险点在同类产品中重复出现 |

**Overall confidence:** MEDIUM-HIGH

### Gaps to Address

- AI 成本与响应 SLA 需要在 Phase 3 前做小样本压测
- 奖状导出格式（PDF/图片）要结合实际打印场景验证
- 小游戏内容审查规则需要上线前形成可执行清单

## Sources

### Primary (HIGH confidence)
- 课堂管理与激励类产品共性实现模式
- SaaS 模块化架构与事件记录最佳实践

### Secondary (MEDIUM confidence)
- 教育工具常见功能分层（table stakes vs differentiators）
- AI 生产辅助产品的人类确认流程经验

### Tertiary (LOW confidence)
- 具体竞品公开资料的功能推断（需后续验证）

---
*Research completed: 2026-03-23*
*Ready for roadmap: yes*
