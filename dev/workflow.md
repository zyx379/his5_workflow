# HIS5 旧架构需求处理工作流

> **每次处理需求必读。** Agent 须按本文件逐步执行并汇报进度。
> 本工作流适用于 `D:\zoe_work_space\his5` 下的独立项目（如 `fj-fd`、`fj-xyz` 等）。

---

## 进度清单（Agent 每步完成后勾选汇报）

```
需求处理进度:
- [ ] 0. 任务分流（功能 / Bug / 生产排查）
- [ ] 1. 需求理解（业务域、数据流、待确认点）
- [ ] 2. 代码定位（项目 + 文件清单）
- [ ] 3. Git 同步（项目仓库 pull）
- [ ] 4. 需求分析（代码地图 + 记忆库检索）
- [ ] 5. 产出 spec + 用户确认（复杂需求门禁）
- [ ] 6. 最小实现
- [ ] 7. 业务校验（池表/流水/预交金）
- [ ] 8. AI 局部审查（异常风险 + 幻觉/SQL 字段核验）
- [ ] 9. 等待人工审查
- [ ] 10. Git 交付：commit + push
- [ ] 11. 测试验证（可选）
- [ ] 12. 经验沉淀（长期 cases）
```

---

## 流程总览

```mermaid
flowchart TD
  S0[0 任务分流] --> S1[1 需求理解]
  S1 --> S2[2 代码定位]
  S2 --> S3[3 Git 同步]
  S3 --> S4[4 需求分析]
  S4 --> S5{复杂需求?}
  S5 -->|是| S5a[5 产出 spec]
  S5 -->|否| S6[6 最小实现]
  S5a --> S6
  S6 --> S7[7 业务校验]
  S7 --> S8[8 AI 审查]
  S8 --> S9[9 人工审查]
  S9 -->|不通过| S6
  S9 -->|通过| S10[10 Git 交付]
  S10 --> S11[11 测试验证]
  S11 --> S12[12 经验沉淀]
```

---

## Step 0 — 任务分流

| 类型 | 走本工作流？ | 说明 |
|------|--------------|------|
| **功能改造** | ✅ 全流程 | 新需求、增强 |
| **Bug 修复** | ✅ 全流程（可跳过 spec） | 先复现/定位根因 |
| **生产排查** | ❌ 改走排查链路 | 有 traceId 走日志排查；**验证前不改代码** |

---

## Step 1 — 需求理解

**Agent 必须输出：**

1. 任务类型（功能 / Bug）
2. 业务域：门诊 / 住院 / 收费 / 药库 / 医保 / 基础字典
3. 参数体系识别（新增/修改开关时必填）：
   - 系统参数 `getSysParamList`？页面参数？
   - 若已有同页面参数，保持同一体系
   - 不确定时列待确认点
4. 预期数据流（涉及哪些表、池表→记录、预交金/流水）
5. **待确认点**（业务不清时必填；禁止编造表名、接口、流程）

**硬约束：** 信息不足时只列问题，不开始改代码。

---

## Step 2 — 代码定位

**旧架构项目结构（以 `fj-fd` 为例）：**

| 项目 | 说明 |
|------|------|
| `zoe-optimus-fj-fd` | 后端主项目（含多个 service 子模块） |
| `zoehis-web-client-fj-fd` | 前端主项目（Node.js + Express + Vue 2） |
| `zoehis-web-charge-fj-fd` | 收费前端（独立项目） |
| `zoe-adapter-fj-fd` | 第三方适配器 |

**后端代码路径约定：**

| 层级 | 路径模式 |
|------|----------|
| Controller | `zoe-split-{域}/zoe-split-{域}-service/src/main/java/com/zoe/optimus/service/{域}/web/{子域}/*Controller.java` |
| Service | `zoe-split-{域}/zoe-split-{域}-service/src/main/java/com/zoe/optimus/service/{域}/service/{子域}/*Service.java` |
| Dao | `zoe-split-{域}/zoe-split-{域}-service/src/main/java/com/zoe/optimus/service/{域}/dao/{子域}/*Dao.java` |
| Dao XML | `zoe-split-{域}/zoe-split-{域}-service/src/main/resources/mappings/{域}/{子域}/*Dao.xml` |
| Entity | `zoe-split-{域}-pojo/src/main/java/com/zoe/optimus/service/entity/{域}/{子域}/*.java` |

**前端代码路径约定：**

| 层级 | 路径模式 |
|------|----------|
| 页面 | `app/{业务域}/{页面名}/*.js` + `public/vue/{业务域}/{页面名}/*.vue` |
| 路由 | `app/{业务域}/routes.js` |
| API 映射 | `app/config/apiMap/{域}.js` |
| 公共组件 | `public/vue/projectCom/` |
| Mixin | `public/vue/js/common/*Mixins.js` |

**Agent 必须输出：**

- 将改动的 **项目清单**（如 `zoe-optimus-fj-fd`、`zoehis-web-charge-fj-fd`）
- 拟改动 **文件清单**（前/后端）
- 若跨项目：说明调用关系

---

## Step 3 — Git 同步

对 Step 2 列出的 **每个项目** 执行：

```bash
cd <项目路径>
git checkout master
git pull origin master
```

**实现期禁止：** `commit` / `push` / `merge`

---

## Step 4 — 需求分析

在 Step 2 候选清单基础上，建立 **代码地图** 与业务上下文。

### 4.1 代码地图

**Agent 操作：**

1. 检索 `docs/memory/index.md`（若存在）与相关 cases
2. 验证调用链（页面 → API 映射 → Controller → Service → Dao → 表）
3. 识别参数体系（系统参数 / 页面参数 / 无）与数据流
4. **MCP 字段核验（按需）**：涉及表名、拟改 SQL 列、Dao.xml 字段且**未从现有代码确认**时，调用 MCP `user-zoe-his-mcp` → **`get_table_schema(tableNamePattern)`**
5. **复杂需求**：写入 `docs/memory/short-term/{禅道号}-{slug}.md`
6. **简单需求**：在回复中说明「Step 4 与 Step 2 合并」

**Agent 必须输出：**

- 代码地图表（项目、路径、角色、**置信度**）
- 记忆库命中（case 链接 + 可复用结论）
- MCP 字段核验摘要（若涉及表/SQL；无则注明「不涉及」）
- 待确认问题（低置信度路径、业务不清点）

**禁止**：编造表名、SQL 列名、接口 URL。

---

## Step 5 — 产出 spec + 用户确认（复杂需求门禁）

**满足任一即视为复杂，必须出 spec 并等人确认：**

- 跨 2 个及以上项目
- 跨多页面 / 多接口
- 新建表或改核心流水
- 业务规则不明确

### Spec 模板（Agent 填写）

```markdown
## 改造计划

### 涉及项目
- [ ] project-a：改动说明
- [ ] project-b：改动说明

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

### 待确认问题
1. ...
```

**门禁：** 用户回复「spec 确认」或等价确认前，**不进入 Step 6**。

---

## Step 6 — 最小实现

**原则：** 最小 diff、匹配现有风格、不扩 scope。

### 旧架构前端要点

- **Vue 2 Options API**（非 Composition API）
- **Express 路由**：`router.get/post("/xxx.do", function(req,res,next){...})`
- **API 调用**：`apiHelper.getPlatformApi("apiName", params, callback, req, res)`
- **API 映射**：在 `app/config/apiMap/{域}.js` 中定义 `ctrlUrl`
- **样式**：`<style lang="scss" scoped>`
- **路径别名**：`@/`（需确认具体项目配置）
- **组件**：可能混用 Element UI 和自研组件，**优先匹配现有页面风格**

### 旧架构后端要点

- **基础包**：`com.zoe.optimus.service`
- **Controller**：继承 `BaseController`，使用 `@Controller` + `@RequestMapping`
- **Service**：接口 + Impl 模式
- **Dao**：MyBatis `*Dao.xml`（非 `*Mapper.xml`）
- **XML 路径**：`src/main/resources/mappings/{域}/{子域}/*.Dao.xml`
- **JDK**：1.8（部分项目可能不同，以 pom.xml 为准）

### 业务模式

| 模式 | 要点 |
|------|------|
| 池表 | POOL→执行→RECORD+删POOL |
| 主细表 | MASTER/DETAIL 成对 |
| 预交金 | 充值/消费/退费流水 |
| 门诊/住院 | `_OUTP_`/`_INP_` 对称 |

---

## Step 7 — 业务校验

改完后自检（Agent 在回复中逐项说明）：

- [ ] 池表：执行后是否删 POOL 并写 RECORD？
- [ ] 主细表：MASTER/DETAIL 是否成对？
- [ ] 预交金：扣费是否同时记 CONSUME 流水？退费是否退回账户？
- [ ] 门诊/住院：是否误用 `_OUTP_` / `_INP_` 表？
- [ ] 发送/校对：是否满足「先发送再入池」等业务前置？

---

## Step 8 — AI 局部审查

对 **本次 diff** 审查，未通过不得进入 Step 9。

### 8.1 规范与数据流

- [ ] 命名、代码风格
- [ ] 池表 / 主细表 / 预交金 / 流水（针对改动点）

### 8.2 运行时异常排除（必查）

| 类型 | 检查要点 |
|------|----------|
| **空指针 NPE** | 入参、DAO 返回值、集合元素、前端 `res`/`rows[i]` |
| **SQL 异常** | 表/列是否存在、绑定类型、动态 SQL 空集合、达梦/Oracle 方言 |
| **索引越界** | List/数组下标、循环边界、`split`/`substring` |
| **类型转换** | 数字/日期解析、`BigDecimal`、前后端字段类型不一致 |

### 8.3 幻觉代码排除（必查）

下列内容 **不得猜测**；无依据则视为幻觉，必须修正或 MCP 核实：

- 不存在的类、方法、接口 URL、配置 key
- 不存在的表名、**SQL 列名**、MyBatis `resultMap` 属性
- 编造的状态码、字典项、枚举

**SQL / Dao.xml 字段存疑时（强制）：**

1. 调用 MCP `user-zoe-his-mcp` → **`get_table_schema(tableNamePattern)`**
2. 以返回的 **真实列名** 为准对比 diff 中的 SQL/实体字段
3. 不一致 → 修正代码后重新做 8.2、8.3

### 8.4 审查输出（Agent 必须给出）

```markdown
## AI 局部审查

### 通过项
- ...

### 异常风险
- 无 / 或：【类型】位置 — 风险 — 建议

### 幻觉核验
- 无 / 或：已 get_table_schema：<表> → 关键字段 …；修正项 …

### 结论
✅ 通过，可进入人工审查  /  ❌ 需修改（列出项）
```

---

## Step 9 — 人工审查（Git 门禁）

**Agent：** 汇总 diff 要点，**停止一切 git 写操作**，等待用户。

| 用户反馈 | Agent 动作 |
|----------|------------|
| 有问题 | 回到 Step 6 修改，再 7→8→9 |
| 审查通过 | 进入 Step 10 |

---

## Step 10 — Git 交付（仅人审通过后）

### 用户触发语

| 你说 | Agent 做 |
|------|----------|
| **审查通过，提交并 push** | commit + push master |
| **只生成 commit message** | 仅起草，不执行 git |

**commit 标题规范：** `[禅道号/需求号]【项目名称】需求标题`

### 10.1 commit + push

```bash
git add <files>
git commit -m "[禅道号/需求号]【项目名称】需求标题"
git push origin master
```

- 多项目顺序：**先后端，再前端**
- 每步后汇报 `git status`

---

## Step 11 — 测试验证（可选）

功能交付后，可选进行界面/接口手工测试。

---

## Step 12 — 经验沉淀

将本次**已验证**、可复用的经验写入 **长期记忆**。

### Agent 操作

1. **交付后**：新建 `docs/memory/cases/YYYY-MM-<slug>.md`
2. 更新 `docs/memory/index.md`（若存在）
3. 纯一次性修改 → 可跳过，进度清单注明「无沉淀」

---

## 与新架构的关键差异

| 维度 | 新架构（fj-common） | 旧架构（his5） |
|------|---------------------|----------------|
| **前端框架** | Nuxt 2 + Vue 2.6 | Express + Vue 2 |
| **API 调用** | `$httpVue` + ES6 Class | `apiHelper.getPlatformApi` |
| **路径别名** | `~/` | `@/`（待确认） |
| **基础包** | `com.zoe.fjcommon` | `com.zoe.optimus` |
| **Maven 命名** | `onelink-micro-{域}-fj-common` | `zoe-optimus-fj-{项目}` / `zoe-split-{域}` |
| **JDK 版本** | 11 | 1.8 |
| **Git 结构** | 多子仓库统一版本 | 独立项目独立版本 |
| **组件库** | `zoehis-*` 统一 | 可能混用 Element UI |

---

*版本：2026-06-21（旧架构工作流 v1.0）*
