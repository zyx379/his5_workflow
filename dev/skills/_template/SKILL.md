# 需求 Skill 模板

> **用途**：为具体需求创建临时 Skill，指导开发实现  
> **命名**：`{禅道号}-{slug}/SKILL.md`  
> **生命周期**：创建 → 实现 → 交付后删除（经验沉淀到 cases/）

---

## 模板内容

```markdown
---
name: {禅道号}-{slug}
description: >
  {需求标题}。触发词：{关键词1}, {关键词2}
---

# {需求标题}

> **Agent 会话标题（中文）**：{中文描述}

## 基本信息

- **禅道号**：{禅道号}
- **项目名称**：{项目名称}
- **复杂度**：Trivial / Standard / Complex
- **涉及项目**：{项目列表}

## 代码地图

| 项目 | 路径 | 角色 | 置信度 |
|------|------|------|--------|

### 调用关系
（页面 → API 映射 → Controller → Service → Dao → 表）

## Spec（改造计划）

### 涉及项目
- [ ] {project-a}：{改动说明}
- [ ] {project-b}：{改动说明}

### 文件清单
| 项目 | 路径 | 改动类型 |
|------|------|----------|

### 数据库
| 表名 | 操作 | 说明（池表/主细/流水） |
|------|------|----------------------|

### 参数
| 参数名 | 类型（系统参数/页面参数） | 默认值 | 说明 |
|--------|--------------------------|--------|------|

### 数据流变更
（文字或箭头图）

## 实现要点

### 前端
- 文件：
- 改动点：
- 注意事项：

### 后端
- 文件：
- 改动点：
- 注意事项：

### 数据库
- 表：
- 改动点：
- 注意事项：

## 业务校验点

- [ ] {校验点1}
- [ ] {校验点2}

## 待确认问题

1. {问题1}
2. {问题2}

## 人工审核意见（选填）

> Step 9 人工审查时由用户填写；有内容时须回到 Step 6 纳入改造。

（留空）

## 实现日志

| 时间 | 步骤 | 内容 |
|------|------|------|
| {时间} | Step {N} | {内容} |
```

---

## 使用说明

### 1. 创建时机

- **Step 4 需求分析**：创建临时 Skill，记录代码地图和 spec
- **Step 5 spec 确认**：更新 Skill，补充实现要点
- **Step 6 实现**：按 Skill 指导开发，记录实现日志

### 2. 命名规范

- 目录：`dev/skills/{禅道号}-{slug}/`
- 文件：`SKILL.md`
- 示例：`dev/skills/203364-outp-prepay-refund/SKILL.md`

### 3. 生命周期

- **创建**：Step 4 需求分析时
- **更新**：Step 5-6 实现过程中
- **删除**：Step 12 经验沉淀后（转为长期记忆 `docs/memory/cases/`）

### 4. 与短期记忆的区别

| 类型 | 位置 | 用途 | 生命周期 |
|------|------|------|----------|
| 短期记忆 | `docs/memory/short-term/` | 需求分析记录 | Step 4-12 |
| 需求 Skill | `dev/skills/{禅道号}-*/` | 开发指导 | Step 4-12 |
| 长期记忆 | `docs/memory/cases/` | 可复用经验 | 永久 |

---

## 示例

```markdown
---
name: 203364-outp-prepay-refund
description: >
  门诊预交金退费流程优化。触发词：门诊预交金, 退费, 预交金退费
---

# 门诊预交金退费流程优化

> **Agent 会话标题（中文）**：门诊预交金退费增加支付方式校验

## 基本信息

- **禅道号**：203364
- **项目名称**：【漳州市医院】
- **复杂度**：Standard
- **涉及项目**：zoe-optimus-fj-fd, zoehis-web-charge-fj-fd

## 代码地图

| 项目 | 路径 | 角色 | 置信度 |
|------|------|------|--------|
| zoe-optimus-fj-fd | zoe-split-charge-service/src/main/java/com/zoe/optimus/service/dict/web/prepay/ChargePrepayManagerController.java | Controller | 高 |
| zoe-optimus-fj-fd | zoe-split-charge-service/src/main/resources/mappings/dict/prepay/ChargePrepayManagerDao.xml | Dao XML | 高 |
| zoehis-web-charge-fj-fd | app/config/apiMap/fee.js | API 映射 | 高 |
| zoehis-web-charge-fj-fd | public/vue/charge/prepay/refund.vue | 退费页面 | 高 |

### 调用关系
refund.vue → fee.js(returnOutpPrepay) → ChargePrepayManagerController.returnOutpPrepay → ChargePrepayManagerService.returnOutpPrepay → ChargePrepayManagerDao.xml

## Spec（改造计划）

### 涉及项目
- [x] zoe-optimus-fj-fd：增加支付方式校验
- [x] zoehis-web-charge-fj-fd：退费页面增加支付方式选择

### 文件清单
| 项目 | 路径 | 改动类型 |
|------|------|----------|
| zoe-optimus-fj-fd | ChargePrepayManagerController.java | 修改 |
| zoe-optimus-fj-fd | ChargePrepayManagerDao.xml | 修改 |
| zoehis-web-charge-fj-fd | refund.vue | 修改 |

### 数据库
| 表名 | 操作 | 说明 |
|------|------|------|
| CHA_OUTP_PREPAY_RECORD | 查询 | 增加支付方式过滤 |

### 参数
| 参数名 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| outp_prepay_refund_pay_mode_check | 系统参数 | 0 | 是否启用支付方式校验 |

### 数据流变更
退费页面 → 选择支付方式 → 后端校验支付方式一致性 → 更新预交金账户 → 记录退费流水

## 实现要点

### 前端
- 文件：public/vue/charge/prepay/refund.vue
- 改动点：增加支付方式下拉选择
- 注意事项：使用 $getPageControlMap 读取页面参数

### 后端
- 文件：ChargePrepayManagerController.java
- 改动点：returnOutpPrepay 方法增加支付方式校验
- 注意事项：校验退费支付方式与充值支付方式是否一致

### 数据库
- 表：CHA_OUTP_PREPAY_RECORD
- 改动点：查询时增加 PAY_MODE_CODE 过滤
- 注意事项：使用 MCP get_table_schema 核验字段名

## 业务校验点

- [ ] 退费是否退回预交金账户？
- [ ] 是否记录退费流水？
- [ ] 支付方式校验是否生效？

## 待确认问题

1. 是否需要校验原支付方式？
2. 退费金额是否有限制？

## 人工审核意见（选填）

（留空）

## 实现日志

| 时间 | 步骤 | 内容 |
|------|------|------|
| 2026-06-21 10:00 | Step 4 | 完成代码地图 |
| 2026-06-21 10:30 | Step 5 | 完成 spec |
| 2026-06-21 11:00 | Step 6 | 开始实现 |
```
