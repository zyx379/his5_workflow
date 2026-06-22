# HIS5 旧架构命名规范

## 前端命名

- 页面目录：小驼峰 camelCase（如 `feesList`、`patientInfo`）
- Vue 文件：小驼峰 camelCase（如 `feesList.vue`）
- Mixin 文件：小驼峰 + Mixin(s) 后缀（如 `printMixins.js`）
- API 映射 Key：小驼峰 camelCase（如 `getData`、`savePatient`）
- CSS 类名：短横线 kebab-case（如 `page-container`、`data-list`）

## 后端命名

- Maven 项目：`zoe-optimus-fj-{项目}` 或 `zoe-split-{域}`
- 子模块：`{父模块}-{分层}` (api/pojo/service/test)
- Java 基础包：`com.zoe.optimus.service`
- Controller 包：`com.zoe.optimus.service.{业务域}.web.{子域}`
- Service 包：`com.zoe.optimus.service.{业务域}.service.{子域}`
- Dao 包：`com.zoe.optimus.service.{业务域}.dao.{子域}`
- MyBatis XML：`*Dao.xml`（非 `*Mapper.xml`）
- Dao XML 路径：`mappings/{业务域}/{子域}/*.Dao.xml`

## 数据库表命名

- 全部大写+下划线
- 前缀：`COM_` 公共 / `PAT_` 患者 / `CHA_` 收费 / `PRES_` 处方 / `APP_` 申请 / `DIC_` 字典
- 门诊/住院：`_OUTP_` / `_INP_`
- 主细表：`_MASTER` / `_DETAIL`
- 池表：`_POOL`；记录表：`_RECORD` / `_RECORDS`

## 接口命名

- Controller 类：`{业务}Controller`（如 `ChargePrepayManagerController`）
- Service 类：`{业务}Service`（如 `ChargePrepayManagerService`）
- Dao 接口：`{业务}Dao`（如 `ChargePrepayManagerDao`）
- 请求路径：`/{服务}/{模块}/{子域}/{方法}`（如 `/charge/prepay/manager/getOutpatientPrepayInfo`）
