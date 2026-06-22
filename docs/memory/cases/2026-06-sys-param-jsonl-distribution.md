# 长期记忆：系统参数 jsonl 文件分布规则

> **用途**：已验证的可复用经验  
> **写入条件**：新踩坑、新表流转、非显而易见改法

---

## 基本信息

- **禅道号**：无（参数新增任务）
- **项目名称**：南安医院
- **需求标题**：新增参数 drug_import_trace_code_length
- **完成时间**：2026-06-21
- **涉及项目**：fj-nasyy/zoe-optimus-nasyy

## 需求概述

新增系统参数 `drug_import_trace_code_length`（进口药前几位判断），用于控制进口药追溯码长度校验。

## 关键改动

### 后端
- 文件：`zoe-split-charge/zoe-split-charge-service/src/main/resources/params/ChargeBizSysParam.jsonl`
- 改动点：追加参数定义（jsonl 格式，每行一个 JSON 对象）

## 踩坑记录

### 1. 参数 jsonl 文件分布规则（重要）

**问题**：初始误将参数添加到 `zoe-optimus-service/src/main/resources/params/DrugBizSysParam.jsonl`，用户纠正应放在 `zoe-split-charge/.../ChargeBizSysParam.jsonl`。

**根因**：参数 jsonl 文件按**业务模块**分布，而非按功能域：
- `zoe-split-pres/.../PresBizSysParam.jsonl` → 处方相关参数
- `zoe-split-charge/.../ChargeBizSysParam.jsonl` → 收费相关参数（含药品收费参数）
- `zoe-optimus-service/.../params/` → 通用参数（无业务模块归属时使用）

**规则**：
1. 药品收费相关参数 → `ChargeBizSysParam.jsonl`
2. 处方相关参数 → `PresBizSysParam.jsonl`
3. 通用参数 → `zoe-optimus-service/.../params/` 下新建或追加

**判断依据**：参数使用场景（收费模块 vs 处方模块 vs 通用）

### 2. jsonl 格式要点

- 每行一个完整 JSON 对象，**不加逗号**
- 多个参数直接换行写 `{}`
- 示例：
  ```json
  {"paramEnglishName":"param1",...}
  {"paramEnglishName":"param2",...}
  ```

## 可复用结论

### 1. 参数文件定位流程

新增系统参数时，按以下顺序定位 jsonl 文件：
1. 确定参数业务归属（收费/处方/通用）
2. 查找对应模块的 `*BizSysParam.jsonl`
3. 若不存在，在 `zoe-optimus-service/.../params/` 下新建

### 2. 参数命名规范

- 英文命名：`snake_case`，前缀标识业务域（如 `drug_*`、`charge_*`）
- 中文命名：简洁明确，说明用途
- `valueTypeCode`：`"1"`=字符串，`"2"`=字典（需配合 `valueDict`）
- `multiChooseFlag`：`"0"`=单选，`"1"`=多选

### 3. 参数提交规范

- 参数 jsonl 必须**单独 commit**，不与功能代码混合
- commit 标题格式：`[*111111*]增加系统参数【paramEnglishName】【禅道号】`
- `[*111111*]` 为固定前缀，不写真实禅道号

## 相关链接

- 相关案例：无
- 参考文档：`docs/workflow.md` Step 6、`docs/memory/business-rules.md` 第 5 节
