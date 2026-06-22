# HIS5 旧架构 AI 辅助开发工作流

本仓库包含 HIS5 旧架构（his5）的 AI 辅助开发工作流、Skills、Rules 和记忆库结构。

**注意**：本仓库不包含项目代码，仅包含工作流配置和开发规范。

## 目录结构

```
his5_dev/
├── dev/                              # AI 辅助开发配置
│   ├── prompt                        # 总览文件（使用说明）
│   ├── workflow.md                   # 完整工作流（Step 0-12）
│   ├── prompt_external.md            # 外部分析 Agent 开场模板
│   ├── architecture-diff.md          # 新旧架构差异对比
│   ├── skills/                       # Skills（按需加载）
│   │   ├── his5-dev/SKILL.md         # 主编排器
│   │   ├── his5-frontend/SKILL.md    # 前端规范
│   │   ├── his5-backend/SKILL.md     # 后端规范
│   │   ├── his5-business/SKILL.md    # 业务规则
│   │   ├── his5-code-map/SKILL.md    # 代码地图
│   │   ├── his5-git-ops/SKILL.md     # Git 操作
│   │   └── _template/SKILL.md        # 需求 Skill 模板
│   └── rules/                        # Rules（始终生效）
│       ├── his5-naming.md            # 命名规范
│       ├── his5-code-style.md        # 代码风格
│       ├── his5-business.md          # 业务约束
│       ├── his5-db-tables.md         # 数据库表规范
│       ├── his5-sys-param.md         # 参数体系
│       ├── his5-git-branch.md        # Git 分支策略
│       └── his5-code-review.md       # AI 代码审查
└── docs/memory/                      # 记忆库
    ├── README.md                     # 记忆库说明
    ├── index.md                      # 记忆索引
    ├── business-rules.md             # 业务规则汇总
    ├── short-term/                   # 短期记忆（需求分析阶段）
    │   └── _template.md              # 短期记忆模板
    └── cases/                        # 长期记忆（已验证经验）
        └── _template.md              # 长期记忆模板
```

## 使用方式

### 方式 1：主 IDE 全流程（Cursor/Trae/MIMO）

```text
请按 dev/workflow.md 执行，逐步汇报进度清单。

【任务类型】功能改造 / Bug 修复
【需求描述】
（页面/菜单、期望行为、验收标准）

【已知线索】（可空）
- 页面/文件/接口：
- 截图或报错：

【禅道&项目】
[禅道号]【项目名称】

【约束】
- 遵守 dev/rules/*.md
- 复杂需求先出 spec 等我确认再改代码
- 实现期不要 commit/push
```

### 方式 2：外部分析 + 主 IDE 实现（分工协作）

**Step 0-4 外部分析**（Trae/CodeBuddy/MIMO）：复制 `dev/prompt_external.md` 中的模板

**Step 5+ 主 IDE 实现**（Cursor）：复制外部分析输出的交接块，配合主 IDE 开场模板

## 跨 IDE 兼容说明

Skills 和 Rules 使用纯 Markdown 格式（`.md`），不依赖特定 IDE 的插件机制：

| IDE | Skills 加载方式 | Rules 加载方式 |
|-----|----------------|---------------|
| **Cursor** | `.cursor/skills/` 自动识别 | `.cursor/rules/` 自动识别 |
| **Trae** | 手动 Read SKILL.md | 手动 Read rules/*.md |
| **MIMO** | 手动 Read SKILL.md | 手动 Read rules/*.md |

**建议**：Cursor 用户可将 `dev/skills/` 和 `dev/rules/` 软链接或复制到 `.cursor/` 目录下以自动加载。

## 新旧架构差异速查

| 维度 | 新架构（fj-common） | 旧架构（his5） |
|------|---------------------|----------------|
| 项目结构 | 多子仓库统一版本 | 独立项目独立版本 |
| 前端框架 | Nuxt 2 + Vue 2.6 | Express + Vue 2 |
| API 调用 | `$httpVue` + ES6 Class | `apiHelper.getPlatformApi` |
| 后端基础包 | `com.zoe.fjcommon` | `com.zoe.optimus` |
| Maven 命名 | `onelink-micro-{域}-fj-common` | `zoe-optimus-fj-{项目}` / `zoe-split-{域}` |
| JDK 版本 | 11 | 1.8 |
| Controller | `@RestController` | `@Controller` + `@ResponseBody` |
| Git 规范 | 关键词匹配项目分支 + tag | 独立项目独立版本 |

详细差异见 `dev/architecture-diff.md`。

## 持续优化

遇到新旧架构规范差异导致的问题时：
1. 记录问题到 `dev/architecture-diff.md` 的更新记录
2. 调整对应的 Skill 或 Rule
3. 若有通用经验，沉淀到 `docs/memory/cases/`

## 许可证

内部使用，请勿外传。
