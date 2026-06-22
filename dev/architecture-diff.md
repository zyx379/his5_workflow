# 新旧架构差异对比

> **用途**：对比新架构（fj-common）与旧架构（his5）的差异，指导开发适配  
> **更新**：发现新差异时及时更新本文档

---

## 1. 项目结构

### 新架构（fj-common）

```
fj-common/
├── onelink-web-outp-fj-common/          # 门诊前端
├── onelink-web-pres-fj-common/          # 医嘱前端
├── onelink-web-his-charge-fj-common/    # 收费前端
├── onelink-web-his-drug-fj-common/      # 药库前端
├── onelink-web-his-fj-component/        # 公共组件
├── onelink-web-cis-common/              # CIS 公共组件（npm 包）
├── onelink-micro-pres-fj-common/        # 医嘱后端
├── onelink-micro-charge-fj-common/      # 收费后端
├── onelink-micro-optimus-fj-common/     # 基础后端
├── onelink-micro-insurance-fj-ybcommon/ # 医保后端
└── docs/                                # 文档
    ├── workflow.md
    └── prompt_external.md
```

**特点**：
- 多子仓库统一版本
- 前后端分离，按业务域划分
- 公共组件独立（fj-component、cis-common）

### 旧架构（his5）

```
his5/{项目名}/
├── zoe-optimus-fj-{项目}/              # 后端主项目
│   ├── zoe-split-charge/               # 收费模块
│   ├── zoe-split-pres/                 # 医嘱模块
│   ├── zoe-optimus-service-dict/       # 字典服务
│   └── zoe-optimus-web-api/            # Web API
├── zoehis-web-client-fj-{项目}/        # 前端主项目
├── zoehis-web-charge-fj-{项目}/        # 收费前端（独立）
└── zoe-adapter-fj-{项目}/              # 第三方适配器
```

**特点**：
- 独立项目独立版本
- 前后端混合，按功能划分
- 每个项目独立部署

---

## 2. 技术栈

### 前端

| 维度 | 新架构 | 旧架构 |
|------|--------|--------|
| **框架** | Nuxt 2 + Vue 2.6 | Express + Vue 2 |
| **API 调用** | `$httpVue` + ES6 Class | `apiHelper.getPlatformApi` |
| **路径别名** | `~/` | `@/`（待确认） |
| **组件库** | `zoehis-*` 统一 | 混用 Element UI + 自研 |
| **状态管理** | Vuex（core store） | Vuex（独立） |
| **样式** | SCSS scoped | SCSS scoped |
| **路由** | Nuxt 文件路由 | Express 手动路由 |

### 后端

| 维度 | 新架构 | 旧架构 |
|------|--------|--------|
| **基础包** | `com.zoe.fjcommon` | `com.zoe.optimus` |
| **Maven 命名** | `onelink-micro-{域}-fj-common` | `zoe-optimus-fj-{项目}` / `zoe-split-{域}` |
| **JDK 版本** | 11 | 1.8 |
| **Spring Boot** | 2.3 | 2.x（版本不一） |
| **MyBatis** | `*Dao.xml` | `*Dao.xml` |
| **XML 路径** | `mappings/{域}/{子域}/` | `mappings/{域}/{子域}/` |
| **Controller** | `@RestController` | `@Controller` + `@ResponseBody` |
| **Service** | 接口 + Impl | 接口 + Impl |

### 数据库

| 维度 | 新架构 | 旧架构 |
|------|--------|--------|
| **表命名** | 大写 + 下划线 | 大写 + 下划线 |
| **前缀** | COM_ / PAT_ / CHA_ / PRES_ / APP_ / DIC_ | COM_ / PAT_ / CHA_ / PRES_ / APP_ / DIC_ |
| **门诊/住院** | `_OUTP_` / `_INP_` | `_OUTP_` / `_INP_` |
| **方言** | 达梦/Oracle | 达梦/Oracle |

**结论**：数据库规范一致。

---

## 3. 代码规范

### 前端代码风格

| 维度 | 新架构 | 旧架构 |
|------|--------|--------|
| **分号** | 不使用 | 不使用 |
| **引号** | 单引号 | 单引号 |
| **缩进** | 2 空格 | 2 空格 |
| **API** | ES6 Class | Express 路由函数 |
| **Mixin** | `$` 前缀方法 | `$` 前缀方法 |
| **Vue API** | Options API | Options API |

**结论**：前端代码风格基本一致。

### 后端代码风格

| 维度 | 新架构 | 旧架构 |
|------|--------|--------|
| **缩进** | 4 空格 | 4 空格 |
| **Controller** | `@RestController` | `@Controller` + `@ResponseBody` |
| **事务** | `@Transactional` | `@Transactional` |
| **日志** | `@Slf4j` | `logger` 手动定义 |

**差异点**：
- 新架构使用 `@RestController`，旧架构使用 `@Controller` + `@ResponseBody`
- 新架构使用 Lombok `@Slf4j`，旧架构手动定义 `logger`

---

## 4. Git 规范

### 新架构

```bash
# 多子仓库统一版本
cd onelink-micro-charge-fj-common
git checkout master
git pull origin master

# 提交
git add <files>
git commit -m "[禅道号]【项目名称】需求标题"
git push origin master

# 合并到项目分支
git checkout release-1.168
git merge master
git push origin release-1.168

# 打 tag
git tag 1.168.13
git push origin 1.168.13
```

**特点**：
- 多子仓库独立 Git
- 关键词匹配项目分支（如 `【漳州市医院】` → `release-1.168`）
- Tag 在项目分支上打

### 旧架构

```bash
# 独立项目独立版本
cd zoe-optimus-fj-fd
git checkout master
git pull origin master

# 提交
git add <files>
git commit -m "[禅道号]【项目名称】需求标题"
git push origin master
```

**特点**：
- 每个项目独立 Git
- 无统一的项目分支匹配规则
- Tag 规则由项目决定

---

## 5. 参数体系

### 新架构

```javascript
// 系统参数
const params = await this.$getSysParamList(['param1', 'param2']);

// 页面参数
const map = await this.$getPageControlMap('130201');
const cfg = map['130201'] || {};
this.flag = !$.zoe.isNullOrEmpty(cfg.param_name) && cfg.param_name.state * 1 === 1;
```

### 旧架构

```javascript
// 系统参数
const params = await this.$getSysParamList(['param1', 'param2']);

// 页面参数
const map = await this.$getPageControlMap('130201');
const cfg = map['130201'] || {};
this.flag = !$.zoe.isNullOrEmpty(cfg.param_name) && cfg.param_name.state * 1 === 1;
```

**结论**：参数体系一致。

---

## 6. 业务模式

### 池表模式

| 维度 | 新架构 | 旧架构 |
|------|--------|--------|
| **流转规则** | POOL → 执行 → RECORD + 删 POOL | POOL → 执行 → RECORD + 删 POOL |
| **核心表** | APP_*_LAY_DRUG_POOL/RECORDS | APP_*_LAY_DRUG_POOL/RECORDS |

**结论**：业务模式一致。

### 预交金模式

| 维度 | 新架构 | 旧架构 |
|------|--------|--------|
| **流转规则** | 充值/消费/退费流水 | 充值/消费/退费流水 |
| **核心表** | CHA_*_PREPAY_* | CHA_*_PREPAY_* |

**结论**：业务模式一致。

---

## 7. 工作流

### 新架构

```
0. 任务分流 → 1. 需求理解 → 2. 代码定位 → 3. Git 同步 → 4. 需求分析
→ 5. Spec 确认 → 6. 实现 → 7. 业务校验 → 8. AI 审查 → 9. 人工审查
→ 10. Git 交付 → 11. MCP 测试 → 12. 经验沉淀 → 13. 会话收尾
```

### 旧架构

```
0. 任务分流 → 1. 需求理解 → 2. 代码定位 → 3. Git 同步 → 4. 需求分析
→ 5. Spec 确认 → 6. 实现 → 7. 业务校验 → 8. AI 审查 → 9. 人工审查
→ 10. Git 交付 → 11. 测试验证 → 12. 经验沉淀
```

**差异点**：
- 新架构有 Step 11 MCP 测试库造数，旧架构无（可选）
- 新架构有 Step 13 会话收尾，旧架构无

---

## 8. 适配要点

### 从新架构迁移到旧架构

1. **项目结构**：从多子仓库改为独立项目
2. **前端框架**：从 Nuxt 2 改为 Express + Vue 2
3. **API 调用**：从 `$httpVue` 改为 `apiHelper.getPlatformApi`
4. **后端基础包**：从 `com.zoe.fjcommon` 改为 `com.zoe.optimus`
5. **JDK 版本**：从 11 改为 1.8
6. **Controller 注解**：从 `@RestController` 改为 `@Controller` + `@ResponseBody`

### 从旧架构迁移到新架构

1. **项目结构**：从独立项目改为多子仓库
2. **前端框架**：从 Express + Vue 2 改为 Nuxt 2
3. **API 调用**：从 `apiHelper.getPlatformApi` 改为 `$httpVue`
4. **后端基础包**：从 `com.zoe.optimus` 改为 `com.zoe.fjcommon`
5. **JDK 版本**：从 1.8 改为 11
6. **Controller 注解**：从 `@Controller` + `@ResponseBody` 改为 `@RestController`

---

## 9. 总结

### 一致点

- 数据库表命名规范
- 业务模式（池表、主细表、预交金）
- 参数体系（系统参数、页面参数）
- 前端代码风格（无分号、单引号、Options API）
- 后端代码风格（4 空格缩进、事务注解）

### 差异点

- 项目结构（多子仓库 vs 独立项目）
- 前端框架（Nuxt 2 vs Express + Vue 2）
- API 调用方式（$httpVue vs apiHelper）
- 后端基础包（com.zoe.fjcommon vs com.zoe.optimus）
- JDK 版本（11 vs 1.8）
- Controller 注解（@RestController vs @Controller + @ResponseBody）
- Git 规范（统一版本 vs 独立版本）

---

## 10. 更新记录

| 时间 | 更新内容 |
|------|----------|
| 2026-06-21 | 初始版本 |
