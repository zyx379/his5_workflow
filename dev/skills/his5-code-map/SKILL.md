---
name: his5-code-map
description: >
  HIS5 旧架构代码地图构建。用于 Step 4 需求分析阶段，建立代码地图供 spec 使用。
  触发词：代码地图, 需求分析, 代码定位, 线索汇总, Step 4
---

# HIS5 旧架构代码地图（需求分析阶段）

在 **Step 4 需求分析** 为复杂需求或跨项目改动建立「代码地图」，供 Step 5 spec 与 Step 6 实现使用。

## 何时使用

- workflow Step 4（复杂需求必做；Standard 可简化为文件清单 + 一行调用关系）
- 外部编辑器（Trae/CodeBuddy/MIMO）做初步分析时，按本 Skill 输出格式交接给主 IDE

## 收集顺序（按优先级）

1. **长期记忆**：Read `docs/memory/index.md`（若存在），按页面/表/禅道/关键词找相关 `cases/`
2. **用户线索**：开场模板中的已知路径、接口名、截图、报错
3. **路径约定**：
   - 前端页面：`app/{业务域}/{页面名}/` + `public/vue/{业务域}/{页面名}/`
   - API 映射：`app/config/apiMap/{域}.js`
   - 后端 Controller：`zoe-split-{域}/zoe-split-{域}-service/src/main/java/com/zoe/optimus/service/{域}/web/{子域}/`
   - 后端 Dao XML：`zoe-split-{域}/zoe-split-{域}-service/src/main/resources/mappings/{域}/{子域}/`
4. **定向搜索**：Grep 类名/方法名/路由/`ctrlUrl`（小范围，带项目前缀）
5. **Read 关键文件**：仅读 Step 2 候选清单，不整文件通读大 Service
6. **MCP 字段核验（按需）**：代码地图涉及**表名、拟改 SQL 列、Dao.xml 字段**且未从已读源码确认时：
   - 调用 MCP `user-zoe-his-mcp` → **`get_table_schema(tableNamePattern)`**
   - 以返回**真实列名**写入短期记忆
   - 外部分析无法调 MCP 时标「待主 IDE Step 4 MCP 核验」，**禁止**猜测列名

## 必须输出

1. **短期记忆**：`docs/memory/short-term/{禅道号}-{slug}.md`
2. **代码地图表**（项目、路径、角色、置信度）
3. **调用关系**（页面 → API 映射 → Controller → Service → Dao → 表）
4. **记忆库命中**（case 链接 + 可复用结论）
5. **待确认问题**（低置信度路径、业务不清点）
6. **MCP 字段核验摘要**（若涉及表/SQL；无则注明「不涉及」）

## 代码地图模板

```markdown
## 代码地图

| 项目 | 路径 | 角色 | 置信度 |
|------|------|------|--------|

### 调用关系
（页面 → API 映射 → Controller → 后端 → 表）

### 记忆库命中
- case 链接 + 可复用结论一句

### 待确认
- 低置信度路径、业务不清点

### MCP 字段核验（按需）
- 已核对表 / 关键字段摘要，或「不涉及」
```

## 常用模式速查

| 场景 | 搜索关键词 / 路径 |
|------|-------------------|
| 基本字典下拉 | `dictName`、`findList`、`DIC_BASIC_DICT` |
| 页面参数 | `$getPageControlMap`、`configId` |
| 系统参数 | `$getSysParamList` |
| 池表流转 | `*_POOL`、对应 `*_RECORD` |
| 门诊/住院对称 | 同功能 `_OUTP_` / `_INP_` 成对检索 |

## 禁止

- 未读文件、未 MCP 核验就编造 Controller 路径或 SQL 列名
- 把猜测写进长期 `cases/`（未验证只放短期记忆 + 标待确认）
- 用全库无差别 Grep 替代 index/case 检索
