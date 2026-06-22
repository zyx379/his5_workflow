---
name: his5-git-ops
description: >
  HIS5 旧架构 Git 操作规范。用于 Step 10 Git 交付阶段。
  触发词：Git, 提交, commit, push, 分支, 发布
---

# HIS5 旧架构 Git 操作规范

福建 HIS5 旧架构为**独立项目独立版本**（与新架构多子仓库统一版本不同）。

## 项目结构

每个项目独立 Git 仓库：
- `zoe-optimus-fj-fd`（后端）
- `zoehis-web-client-fj-fd`（前端）
- `zoehis-web-charge-fj-fd`（收费前端）
- `zoe-adapter-fj-fd`（适配器）

## 分支策略

- **master**：所有功能开发在此分支；改前 `git checkout master && git pull origin master`
- **release-***：项目发布分支；**禁止**在 release 上直接改功能，仅 merge master

## 交付期顺序（审查确认后）

### 1. commit + push master

```bash
git add <files>
git commit -m "[禅道号/需求号]【项目名称】需求标题"
git push origin master
```

**Commit 标题规范：** `[禅道号/需求号]【项目名称】需求标题`

**Commit 正文约束（硬约束）：**

- **禁止**在 commit message 中出现 `Co-authored-by: Cursor` 或 `cursoragent@cursor.com` 等 Agent/IDE 署名行
- 仅保留一行标题：`[禅道号/需求号]【项目名称】需求标题`，**不要**追加 Co-authored-by、Made-with-Cursor 等 trailer
- 若环境自动注入 Co-authored-by，提交前用 `git log -1 --format=full` 核对；含上述字样则 `--amend` 去掉后再 push

### 2. 系统参数单独提交（硬约束）

**参数文件不得与功能代码同一 commit。**

```bash
# 先提交功能代码
git add <功能文件>
git commit -m "[禅道号]【项目名称】需求标题"
git push origin master

# 再提交参数文件
git add <参数文件>
git commit -m "[*111111*]增加系统参数【paramEnglishName】【禅道号】"
git push origin master
```

### 3. 合并到项目分支（可选，按用户要求）

```bash
git checkout <项目分支>
git pull origin <项目分支>
git merge master
git push origin <项目分支>
git checkout master
```

### 4. Tag（在项目分支：当前分支最大 tag + 1）

```bash
git checkout <项目分支>
git pull origin <项目分支>
# 取该分支最大 tag，版本 +1
git tag <新版本号>
git push origin <新版本号>
git checkout master
```

## Agent 两阶段

| 阶段 | 允许 | 禁止 |
|------|------|------|
| 实现期 | 改代码；master pull | commit / push / merge / tag |
| 交付期（人审确认后） | commit + push | 未经确认不得 git |

### 触发语

- 「审查通过，提交并 push」→ commit + push master
- 「只生成 commit message」→ 仅起草，不执行 git

多项目顺序：**先后端，再前端**。

## 禁止

- 未经人工审查直接 commit/push
- 在 commit message 中添加 Agent 署名
- 参数文件与功能代码同一 commit
