---
name: his5-backend
description: >
  HIS5 旧架构后端开发规范。用于 Spring Boot + MyBatis 后端开发。
  触发词：后端, Controller, Service, Dao, MyBatis, SQL, 接口
---

# HIS5 旧架构后端开发规范

福建 HIS5 旧架构后端技术栈：Spring Boot + JDK 1.8 + MyBatis + 达梦/Oracle。

## 项目结构（以 zoe-optimus-fj-fd 为例）

```
zoe-optimus-fj-fd/
├── zoe-split-{域}/                    # 业务域模块（如 charge、pres）
│   ├── zoe-split-{域}-api/           # API 接口定义
│   ├── zoe-split-{域}-pojo/          # 实体类
│   │   └── src/main/java/
│   │       └── com/zoe/optimus/service/entity/{域}/
│   ├── zoe-split-{域}-service/       # 业务实现
│   │   ├── src/main/java/
│   │   │   └── com/zoe/optimus/service/{域}/
│   │   │       ├── web/{子域}/       # Controller
│   │   │       ├── service/{子域}/   # Service
│   │   │       └── dao/{子域}/       # Dao
│   │   └── src/main/resources/
│   │       └── mappings/{域}/{子域}/ # MyBatis XML
│   └── zoe-split-{域}-test/          # 测试
└── zoe-optimus-service-{域}/         # 基础服务模块
    └── src/main/
        ├── java/com/zoe/optimus/service/{域}/
        └── resources/mappings/{域}/
```

## 核心规范

### 1. Controller

```java
package com.zoe.optimus.service.{域}.web.{子域};

import com.zoe.optimus.core.common.web.BaseController;
import com.zoe.optimus.core.common.entity.Page;
import com.zoe.optimus.core.common.view.ResultModel;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.*;

@Controller(value = "{模块}_{子域}_ctrl")
@RequestMapping(value = "/{服务}/{模块}/{子域}")
public class XxxController extends BaseController {
    
    @Autowired
    private XxxService xxxService;
    
    /**
     * 查询列表
     * @param parameter 查询参数
     * @return 分页结果
     */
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
    
    /**
     * 保存数据
     * @param parameter 保存参数
     * @return 操作结果
     */
    @ResponseBody
    @RequestMapping(value = "/save")
    public ResultModel save(@RequestBody Map<String, Object> parameter) {
        try {
            xxxService.save(parameter);
            return ResultModel.success();
        } catch (Exception e) {
            logger.error("保存失败", e);
            return ResultModel.error(e.getMessage());
        }
    }
}
```

### 2. Service

```java
package com.zoe.optimus.service.{域}.service.{子域};

import com.zoe.optimus.core.common.entity.Page;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class XxxService {
    
    @Autowired
    private XxxDao xxxDao;
    
    public List<Map<String, Object>> findList(Map<String, Object> parameter, Page page) {
        return xxxDao.findList(parameter, page);
    }
    
    @Transactional(rollbackFor = Exception.class)
    public void save(Map<String, Object> parameter) {
        // 业务逻辑
        xxxDao.insert(parameter);
    }
}
```

### 3. Dao

```java
package com.zoe.optimus.service.{域}.dao.{子域};

import org.apache.ibatis.annotations.Param;
import java.util.List;
import java.util.Map;

public interface XxxDao {
    
    List<Map<String, Object>> findList(@Param("parameter") Map<String, Object> parameter,
                                       @Param("page") Page page);
    
    void insert(@Param("parameter") Map<String, Object> parameter);
    
    void update(@Param("parameter") Map<String, Object> parameter);
    
    void delete(@Param("id") String id);
}
```

### 4. MyBatis XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" 
    "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.zoe.optimus.service.{域}.dao.{子域}.XxxDao">
    
    <!-- 查询列表 -->
    <select id="findList" resultType="java.util.HashMap">
        SELECT 
            ID,
            NAME,
            CREATE_TIME
        FROM {表名}
        <where>
            <if test="parameter.name != null and parameter.name != ''">
                AND NAME LIKE CONCAT('%', #{parameter.name}, '%')
            </if>
            <if test="parameter.startDate != null and parameter.startDate != ''">
                AND CREATE_TIME &gt;= #{parameter.startDate}
            </if>
            <if test="parameter.endDate != null and parameter.endDate != ''">
                AND CREATE_TIME &lt;= #{parameter.endDate}
            </if>
        </where>
        ORDER BY CREATE_TIME DESC
    </select>
    
    <!-- 新增 -->
    <insert id="insert">
        INSERT INTO {表名} (
            ID,
            NAME,
            CREATE_TIME
        ) VALUES (
            #{parameter.id},
            #{parameter.name},
            SYSDATE
        )
    </insert>
    
    <!-- 更新 -->
    <update id="update">
        UPDATE {表名}
        <set>
            <if test="parameter.name != null and parameter.name != ''">
                NAME = #{parameter.name},
            </if>
            UPDATE_TIME = SYSDATE
        </set>
        WHERE ID = #{parameter.id}
    </update>
    
    <!-- 删除 -->
    <delete id="delete">
        DELETE FROM {表名}
        WHERE ID = #{id}
    </delete>
    
</mapper>
```

## 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| Controller | {业务}Controller | `ChargePrepayManagerController` |
| Service | {业务}Service | `ChargePrepayManagerService` |
| Dao | {业务}Dao | `ChargePrepayManagerDao` |
| Dao XML | {业务}Dao.xml | `ChargePrepayManagerDao.xml` |
| Entity | {业务}Entity 或直接 Map | `ChargePrepayRecord` |
| 基础包 | `com.zoe.optimus.service.{域}` | `com.zoe.optimus.service.dict` |

## 代码风格

- Java 缩进 **4 空格**
- JDK **1.8**（部分项目可能不同，以 pom.xml 为准）
- MyBatis XML 放在 `src/main/resources/mappings/` 下
- Controller 继承 `BaseController`
- Service 使用 `@Service` 注解
- 事务方法使用 `@Transactional(rollbackFor = Exception.class)`

## 数据库规范

- 表名：**大写 + 下划线**
- 前缀：`COM_` / `PAT_` / `CHA_` / `PRES_` / `APP_` / `DIC_`
- 门诊/住院：`_OUTP_` / `_INP_`
- 主细表：`_MASTER` / `_DETAIL`
- 池表：`_POOL`；记录表：`_RECORD`

## 禁止

- 编造不存在的表名或字段
- 在 Controller 中写业务逻辑（应放在 Service）
- 硬编码 SQL（应使用 MyBatis XML）
- 忽略异常（必须捕获并记录日志）
