---
name: his5-frontend
description: >
  HIS5 旧架构前端开发规范。用于 Express + Vue 2 前端页面、组件、API 层开发。
  触发词：前端, 页面, 组件, API, Vue, Express, 路由, 样式
---

# HIS5 旧架构前端开发规范

福建 HIS5 旧架构前端技术栈：Express + Vue 2 + apiHelper。

## 项目结构（以 zoehis-web-charge-fj-fd 为例）

```
zoehis-web-charge-fj-fd/
├── app/                          # Express 路由 + 业务逻辑
│   ├── config/                   # 配置文件
│   │   ├── config.js            # 主配置（端口、API 地址等）
│   │   └── apiMap/              # API 映射定义
│   │       ├── fee.js           # 收费域 API
│   │       ├── pres.js          # 医嘱域 API
│   │       └── ...
│   ├── instance/                # 实例化
│   │   └── api-helper.js        # API 调用助手
│   ├── {业务域}/                # 如 operationManage、medicalManage
│   │   ├── routes.js            # 路由定义
│   │   └── {页面名}/
│   │       └── {页面名}.js      # 页面逻辑
│   └── common/                  # 公共模块
│       └── api-class.js         # API 基类
├── public/vue/                  # Vue 页面 + 组件
│   ├── {业务域}/
│   │   └── {页面名}/
│   │       └── {页面名}.vue     # Vue 页面
│   ├── js/common/               # 公共 Mixin
│   │   ├── axiosMixins.js
│   │   ├── comMixins.js
│   │   └── ...
│   └── projectCom/              # 项目公共组件
│       ├── patientInfo.vue
│       └── ...
└── views/                       # HTML 模板
    └── vue/
        └── {业务域}/
            └── {页面名}.html
```

## 核心规范

### 1. Express 路由

```javascript
// app/{业务域}/routes.js
var express = require('express');
var router = express.Router();
var apiHelper = require("../../instance/api-helper");

router.get("/indexVue.html", function (req, res, next) {
    render(res, "vue/{业务域}/{页面名}/{页面名}", {
        param1: req.param("param1"),
        param2: req.param("param2")
    });
});

router.post("/getData.do", function(req, res, next) {
    apiHelper.getPlatformApi("getData", null, function (err, ret) {
        res.send(ret);
    }, req, res);
});

module.exports = router;
```

### 2. API 映射定义

```javascript
// app/config/apiMap/{域}.js
module.exports = {
    APIMAP: {
        getData: { ctrlUrl: "/{服务}/api/{模块}/getData" },
        saveData: { ctrlUrl: "/{服务}/api/{模块}/saveData" }
    }
};
```

### 3. Vue 页面

```vue
<template>
  <div class="page-container">
    <!-- 页面内容 -->
  </div>
</template>

<script type="text/ecmascript-6">
export default {
  data() {
    return {
      dataList: [],
      loading: false
    };
  },
  
  mounted() {
    this.loadData();
  },
  
  methods: {
    async loadData() {
      this.loading = true;
      try {
        const res = await this.$httpVue().post('/api/getData', {
          param1: this.param1
        });
        if (res.code === '00000') {
          this.dataList = res.data || [];
        }
      } finally {
        this.loading = false;
      }
    }
  }
};
</script>

<style lang="scss" scoped>
.page-container {
  padding: 10px;
}
</style>
```

### 4. Mixin

```javascript
// public/vue/js/common/{名称}Mixins.js
export default {
  methods: {
    $formatDate(date) {
      // 格式化日期
      return date ? new Date(date).toLocaleDateString() : '';
    },
    
    $showMessage(msg, type = 'info') {
      this.$message({ message: msg, type });
    }
  }
};
```

## 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| 页面目录 | 小驼峰 camelCase | `feesList`、`patientInfo` |
| Vue 文件 | 小驼峰 camelCase | `feesList.vue` |
| Mixin 文件 | 小驼峰 + Mixin(s) 后缀 | `printMixins.js` |
| API 映射 Key | 小驼峰 camelCase | `getData`、`savePatient` |
| CSS 类名 | 短横线 kebab-case | `page-container`、`data-list` |

## 代码风格

- **不使用分号**，使用**单引号**
- Vue 缩进 **2 空格**
- **Options API**（非 Composition API）
- `<script type="text/ecmascript-6">`
- `<style lang="scss" scoped>`
- 路径别名：`@/`（需确认具体项目配置）
- 组件库：**优先匹配现有页面风格**（可能混用 Element UI 和自研组件）

## API 调用模式

### 模式 1：apiHelper（旧模式）

```javascript
// Express 路由中
router.post("/getData.do", function(req, res, next) {
    apiHelper.getPlatformApi("getData", null, function (err, ret) {
        res.send(ret);
    }, req, res);
});
```

### 模式 2：$httpVue（新模式，部分项目已迁移）

```javascript
// Vue 页面中
const res = await this.$httpVue().post('/api/getData', params);
```

**判断原则：** 查看同页面现有代码，保持一致。

## 参数体系

### 系统参数

```javascript
// 读取系统参数
const params = await this.$getSysParamList(['param1', 'param2']);
this.paramValue = params.param1 || '0';
```

### 页面参数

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

## 禁止

- 编造不存在的组件或 API
- 修改公共 Mixin 而不通知其他页面
- 在页面中硬编码配置值（应使用参数体系）
