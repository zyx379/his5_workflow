# HIS5 旧架构参数体系规范

## 核心区分

| 类型 | API | 用途 |
|------|-----|------|
| **系统参数** | `$getSysParamList` / `getSysParams` | 全局配置、跨页面共享 |
| **页面参数** | `$getPageControlMap(configId)` | 单页面开关/默认值 |

### 判断原则

1. **多个页面/接口共用** → 系统参数
2. **仅单个页面行为控制** → 页面参数（`$getPageControlMap`）
3. **首次使用前先查原页面已有参数体系**，与同页面其他 flag 保持一致
4. **不确定时列待确认点，不猜测**

## 系统参数

### 后端读取

```java
String val = sysParamService.getSysParam("param_name", "默认值");
```

- 默认值 `"0"` 或 `""` 表示关闭/不限制，兼容其他医院

### 前端读取

```javascript
const params = await this.$getSysParamList(['param1', 'param2']);
this.paramValue = params.param1 || '0';
```

## 页面参数

### 模式（固定三步）

```javascript
// 1. data() 声明变量
data() {
  return {
    operDateDefaultEmptyFlag: null
  };
},

// 2. 读取页面参数
async loadPageParams() {
  const map = await this.$getPageControlMap('130201');
  const cfg = map['130201'] || {};
  this.operDateDefaultEmptyFlag = !$.zoe.isNullOrEmpty(cfg.oper_date_default_empty)
    && cfg.oper_date_default_empty.state * 1 === 1;
},

// 3. 使用
const operationDate = this.operDateDefaultEmptyFlag ? '' : t;
```

- 页面参数 key 命名：**snake_case**（如 `oper_date_default_empty`），与代码变量 camelCase 对应
- ConfigId 从页面已有 `$getPageControlMap` 调用处获取
- 运维需在对应 configId 下配置 key，state=1 生效

## 提交规范（硬约束）

### 参数文件必须单独 commit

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

`[*111111*]` 前缀 **固定**，末尾写真实禅道号。
