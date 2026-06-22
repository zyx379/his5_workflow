---
name: his5-dev
description: >
  HIS5 旧架构全栈开发工作流编排器。用于完整功能交付（前端 + 后端 + 数据库 + 业务）。
  自动按 dev/workflow.md 逐步执行。适用于 Trae、Cursor、MIMO 等 IDE。
  触发词：新功能, 改造, 全栈, 端到端, 需求开发, Bug修复, 功能开发, 功能改造
---

# HIS5 旧架构 AI 开发编排器

福建 HIS5 旧架构独立项目工作区（如 fj-fd、fj-xyz 等）。

**本 Skill 是编排器**，收到需求后：
1. 按 `dev/workflow.md` 逐步执行
2. Step 2 代码定位后，**按需 Read 领域 Skill**（不提前全部加载）

## 旧架构项目结构（以 fj-fd 为例）

| 项目 | 域 |
|------|-----|
| zoe-optimus-fj-fd | 后端主项目（含多个 service 子模块） |
| zoehis-web-client-fj-fd | 前端主项目（Node.js + Express + Vue 2） |
| zoehis-web-charge-fj-fd | 收费前端（独立项目） |
| zoe-adapter-fj-fd | 第三方适配器 |

## 领域 Skill 按需加载策略

**核心原则：** 不在收到需求时立即加载所有 Skill。Step 2 代码定位后，按改动文件类型加载对应 Skill：

| Step 2 定位结果 | 加载的 Skill（Read） |
|----------------|---------------------|
| Step 4 需求分析 | `skills/his5-code-map/SKILL.md` |
| 仅前端文件（app/、public/vue/） | `skills/his5-frontend/SKILL.md` |
| 仅后端文件（Controller/Service/Dao/Dao.xml） | `skills/his5-backend/SKILL.md` |
| 前端 + 后端 | `skills/his5-frontend/SKILL.md` + `skills/his5-backend/SKILL.md` |
| 涉及业务逻辑（池表/预交金/流水） | `skills/his5-business/SKILL.md` |
| Step 10 Git 交付 | `skills/his5-git-ops/SKILL.md` |
| Step 7 业务校验 | `skills/his5-business/SKILL.md` |
| Step 8 AI 代码审查 | `dev/rules/his5-code-review.md` |

## 强制工作流（不可跳步）

**必须**按 **[dev/workflow.md](workflow.md)** 执行，逐步汇报进度清单。

```
 0. 任务分流（功能/Bug/生产排查）
 1. 需求理解（业务域、数据流、待确认点）
 2. 代码定位（文件清单 + 项目清单）→ 按需加载领域 Skill
 3. Git 同步（各项目 master pull）
 4. 需求分析（代码地图 + 记忆库；Skill his5-code-map）
 5. 产出 spec + 用户确认（复杂需求门禁）
 6. 最小实现
 7. 业务校验（池表/流水/预交金）
 8. AI 局部审查（异常风险 + 幻觉/SQL MCP 核验）
 9. 等待人工审查
10. Git 交付（commit + push）
11. 测试验证（可选）
12. 经验沉淀（长期 cases）
```

**硬约束：** 业务流程不清时列待确认点，禁止编造表名/接口/流程。

## 复杂度分流

Agent 在 Step 0 判定后输出：

| 复杂度 | 条件 | 流程 |
|--------|------|------|
| **Trivial** | 单文件、不改逻辑、不涉及 DB | 0→6→9→10（Skip 4–5） |
| **Standard** | 单项目、不改 DB 表、逻辑清晰 | 全流程，Skip 5 spec（Step 4 可合并到 Step 2） |
| **Complex** | 跨项目 / 改 DB / 跨多接口 / 业务不明确 | 全流程（含 Step 4 代码地图 + Step 5 spec 门禁） |

## 默认行为（交付闭环）

### 1. 系统参数单独提交（硬约束）

参数文件不得与功能代码同一 commit。详见 `skills/his5-git-ops/SKILL.md`。

### 2. 默认沉淀一次经验（Step 12）

交付闭环后默认写经验 `docs/memory/cases/YYYY-MM-<slug>.md`，更新 `docs/memory/index.md`（若存在）。

## 输出要求

1. 涉及项目与文件清单
2. 涉及表及增删改
3. 业务校验点
4. 审查通过后 Git 交付（逐项目）
5. 可复用经验写入 `docs/memory/cases/`；清理 `docs/memory/short-term/`

## 技术栈

- 前端：Express + Vue 2 + apiHelper + SCSS scoped
- 后端：Spring Boot + JDK 1.8 + MyBatis `*Dao.xml` + 达梦/Oracle
- 基础设施：Dubbo + ZK；Maven api/pojo/service

## 参考资料

| 文件 | 用途 | 按需加载 |
|------|------|---------|
| [dev/workflow.md](workflow.md) | **最终版执行工作流（必读）** | 始终 |
| [skills/his5-frontend/SKILL.md](skills/his5-frontend/SKILL.md) | 前端 Express/Vue/API 层 | Step 2 判定前端改动 |
| [skills/his5-backend/SKILL.md](skills/his5-backend/SKILL.md) | 后端 Controller/Service/DAO/XML/Maven | Step 2 判定后端改动 |
| [skills/his5-business/SKILL.md](skills/his5-business/SKILL.md) | 业务模式/池表/主细/预交金 | Step 2/7 判定涉及业务 |
| [skills/his5-git-ops/SKILL.md](skills/his5-git-ops/SKILL.md) | Git 提交 | Step 10 Git 交付 |
| [skills/his5-code-map/SKILL.md](skills/his5-code-map/SKILL.md) | Step 4 代码地图 / 需求分析 | Step 4 或 Complex |

## 关联 Rules

- `dev/rules/his5-naming.md`
- `dev/rules/his5-code-style.md`
- `dev/rules/his5-business.md`
- `dev/rules/his5-db-tables.md`
- `dev/rules/his5-sys-param.md`
- `dev/rules/his5-git-branch.md`
- `dev/rules/his5-code-review.md`
