# Requirements: 游艺（教师课堂助手）

**Defined:** 2026-03-23
**Core Value:** 让教师在不增加管理负担的前提下，快速完成课堂激励与班级管理，并持续提升学生参与度。

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Authentication & Access

- [ ] **AUTH-01**: 教师可以使用账号登录并安全退出
- [ ] **AUTH-02**: 教师可以通过邮箱流程重置密码
- [ ] **AUTH-03**: 教师仅能访问自己负责班级的数据与操作

### Class Management

- [ ] **CLAS-01**: 教师可以创建、编辑和归档班级
- [ ] **CLAS-02**: 教师可以添加、编辑和删除学生名单
- [ ] **CLAS-03**: 教师可以为学生分组并调整组别
- [ ] **CLAS-04**: 教师可以记录学生行为事件并附加标签/备注

### Rewards & Pet

- [ ] **REWD-01**: 教师可以配置积分规则（加分/扣分项）
- [ ] **REWD-02**: 教师可以在课堂中快速给个人或小组加减积分
- [ ] **REWD-03**: 系统可以追溯每次积分变更来源（事件账本）
- [ ] **PET-01**: 教师可以配置班级宠物及成长阶段
- [ ] **PET-02**: 系统可以按积分触发宠物基础成长阶段（至少 3 段）

### Certificate

- [ ] **CERT-01**: 教师可以选择模板生成学生个性化奖状
- [ ] **CERT-02**: 教师可以将奖状导出为可打印/可分享格式并保留记录

### Classroom Tools

- [ ] **TOOL-01**: 教师可以使用随机点名工具并自动记录点名结果
- [ ] **TOOL-02**: 教师可以使用课堂计时/倒计时工具（含预设场景）
- [ ] **TOOL-03**: 教师可以发起抢答并在正确作答后一键联动积分

### AI Assistant

- [ ] **AIAS-01**: 教师可以输入学生关键词并生成可选评语/颁奖词草稿
- [ ] **AIAS-02**: 教师在发布前必须审核并可编辑 AI 生成内容

### Reporting

- [ ] **RPT-01**: 教师可以一键生成班级周报（积分变化、活跃学生、进步趋势）并复制分享文本

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Expansion

- **GAME-01**: 教师可以使用互动任务板管理课堂临时任务并沉淀任务结果
- **GAME-02**: 教师可以从可扩展游戏库中一键启用新互动玩法
- **AIAS-03**: AI 可以生成节日/节点激励文案与课堂游戏方案
- **ANLY-01**: 教师可以查看跨周行为趋势与班级激励效果分析
- **ANLY-02**: 校级管理员可以查看多班级聚合看板
- **COMM-01**: 教师可以将奖励结果同步给家长沟通渠道
- **CLAS-05**: 教师可以使用可视化座位图并支持一键重排

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| 完整 LMS / 教务系统替代 | 偏离教师课堂提效主目标，交付风险过高 |
| 学生开放社交广场 | 内容治理和安全成本高，不适合 v1 |
| 家长端独立 App | 初期以内容分享触达家长，避免双端复杂度 |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| CLAS-01 | Phase 1 | Pending |
| CLAS-02 | Phase 1 | Pending |
| CLAS-03 | Phase 1 | Pending |
| CLAS-04 | Phase 2 | Pending |
| REWD-01 | Phase 2 | Pending |
| REWD-02 | Phase 2 | Pending |
| REWD-03 | Phase 2 | Pending |
| PET-01 | Phase 2 | Pending |
| PET-02 | Phase 2 | Pending |
| CERT-01 | Phase 3 | Pending |
| CERT-02 | Phase 3 | Pending |
| AIAS-01 | Phase 3 | Pending |
| AIAS-02 | Phase 3 | Pending |
| TOOL-01 | Phase 4 | Pending |
| TOOL-02 | Phase 4 | Pending |
| TOOL-03 | Phase 4 | Pending |
| RPT-01 | Phase 4 | Pending |

**Coverage:**
- v1 requirements: 20 total
- Mapped to phases: 20
- Unmapped: 0 - Complete

---
*Requirements defined: 2026-03-23*
*Last updated: 2026-03-23 after README alignment*
