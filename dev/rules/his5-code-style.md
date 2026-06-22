# HIS5 旧架构代码风格规范

## 前端

- 不使用分号，使用单引号（Prettier: semi=false, singleQuote=true）
- Vue 缩进 2 空格；**Options API**（非 Composition API）
- `<script type="text/ecmascript-6">`
- props 使用 `require` + `default`
- `<style lang="scss" scoped>`；路径别名 `@/`（需确认具体项目配置）
- 组件库：优先匹配现有页面风格（可能混用 Element UI 和自研组件）

### Express 路由

```javascript
var express = require('express');
var router = express.Router();
var apiHelper = require("../../instance/api-helper");

router.post("/getData.do", function(req, res, next) {
    apiHelper.getPlatformApi("getData", null, function (err, ret) {
        res.send(ret);
    }, req, res);
});
```

### API 映射

```javascript
module.exports = {
    APIMAP: {
        getData: { ctrlUrl: "/{服务}/api/{模块}/getData" }
    }
};
```

### Vue 页面

```vue
<script type="text/ecmascript-6">
export default {
  data() {
    return {
      dataList: []
    };
  },
  methods: {
    async loadData() {
      const res = await this.$httpVue().post('/api/getData', params);
      if (res.code === '00000') {
        this.dataList = res.data || [];
      }
    }
  }
};
</script>
```

### Mixin

```javascript
export default {
  methods: {
    $formatDate(date) {
      return date ? new Date(date).toLocaleDateString() : '';
    }
  }
};
```

## 后端

- Java 缩进 4 空格；JDK 1.8（以 pom.xml 为准）
- MyBatis XML：`src/main/resources/mappings/**/*.xml`
- Controller 继承 `BaseController`
- Service 使用 `@Service` 注解
- 事务方法使用 `@Transactional(rollbackFor = Exception.class)`

### Controller

```java
@Controller(value = "{模块}_{子域}_ctrl")
@RequestMapping(value = "/{服务}/{模块}/{子域}")
public class XxxController extends BaseController {
    @Autowired
    private XxxService xxxService;
    
    @ResponseBody
    @RequestMapping(value = "/findList")
    public ResultModel findList(@RequestBody Map<String, Object> parameter) {
        try {
            Page page = new Page(parameter);
            List<Map<String, Object>> list = xxxService.findList(parameter, page);
            return ResultModel.success(list, page);
        } catch (Exception e) {
            logger.error("查询失败", e);
            return ResultModel.error(e.getMessage());
        }
    }
}
```

### Service

```java
@Service
public class XxxService {
    @Autowired
    private XxxDao xxxDao;
    
    @Transactional(rollbackFor = Exception.class)
    public void save(Map<String, Object> parameter) {
        xxxDao.insert(parameter);
    }
}
```

### MyBatis XML

```xml
<mapper namespace="com.zoe.optimus.service.{域}.dao.{子域}.XxxDao">
    <select id="findList" resultType="java.util.HashMap">
        SELECT ID, NAME, CREATE_TIME
        FROM {表名}
        <where>
            <if test="parameter.name != null and parameter.name != ''">
                AND NAME LIKE CONCAT('%', #{parameter.name}, '%')
            </if>
        </where>
        ORDER BY CREATE_TIME DESC
    </select>
</mapper>
```

## Maven

- 版本：`${revision}` 或直接指定版本号
- 分层：api / pojo / service / test
- groupId：`com.zoe`
- 依赖：`com.zoe:{模块}:{version}`
