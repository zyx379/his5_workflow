---
name: his5-business
description: >
  HIS5 旧架构业务规则与表结构：池表(POOL→RECORD)、主细表、预交金、门诊/住院对称。
  用于业务校验、数据流设计、表关系验证。
  触发词：业务, 池表, 主细表, 预交金, 摆药, 收费, 退费, POOL, RECORD, MASTER, DETAIL
---

# HIS5 旧架构业务规则与表结构

福建 HIS5 核心业务模式：池表流转、主细表、预交金、门诊/住院对称。

## 核心模式

### 参数体系

| 类型 | API | 用途 |
|------|-----|------|
| **系统参数** | `getSysParamList` / `getSysParams` | 全局配置、跨页面共享 |
| **页面参数** | `$getPageControlMap(configId)` | 单页面开关/默认值 |

### 池表模式

```
业务数据 → 池表(POOL)新增 → 执行后产生记录(RECORD) → 删除池表数据
```

| 业务环节 | 池表 | 记录表 |
|----------|------|--------|
| 门诊摆药 | `APP_OUTP_LAY_DRUG_POOL` | `APP_OUTP_LAY_DRUG_RECORDS` |
| 住院摆药 | `APP_INP_LAY_DRUG_POOL` | `APP_INP_LAY_DRUG_RECORDS` |
| 门诊单据 | `APP_OUTP_APPLY_SHEET_POOL` | `APP_OUTP_APPLY_SHEET` |
| 住院单据 | `APP_INP_APPLY_SHEET_POOL` | `APP_INP_APPLY_SHEET` |

**关键约束：** 执行后必须删池表并产生正式记录。

### 主细表模式

```
主表(_MASTER): 单据级（患者、科室、总金额、状态）
细表(_DETAIL): 明细级（项目、数量、单价）
```

### 预交金扣费模式

```
充值: PREPAY_RECORD(新增) + PREPAY_ACCT(更新余额)
消费: PREPAY_ACCT(更新扣减) + CONSUME_MASTER(新增流水)
退费: PREPAY_ACCT(更新退回)
```

### 门诊/住院对称

表名通过 `_OUTP_` / `_INP_` 区分，业务逻辑一致。

## 数据库表命名

- 前缀：`COM_` 公共 / `PAT_` 患者 / `CHA_` 收费 / `PRES_` 处方 / `APP_` 申请 / `DIC_` 字典
- 门诊/住院：`_OUTP_` / `_INP_`
- 后缀：`_MASTER` / `_DETAIL` / `_POOL` / `_RECORD` / `_DICT`
- 全部大写+下划线

## 核心表速查

**患者：** PAT_BASIC_INFO, PAT_IN_HOSPITAL, PAT_OUTP_PATIENT_CLINIC_INFO
**处方：** PRES_OUTP_PRES_MASTER/DETAIL, PRES_INP_PRES_RECORD, PRES_APPLY_RECORDS_POOL
**摆药：** APP_*_LAY_DRUG_POOL/RECORDS, APP_*_APPLY_SHEET_POOL
**收费：** CHA_*_PREPAY_*, CHA_*_CHARGE_DETAIL, CHA_*_SETTLE_MASTER
**字典：** DIC_DRUG_DICT, DIC_BED_DICT, DIC_PAY_MODE_DICT

## 业务校验清单

改动后（Step 7 自检）：
- [ ] 池表：执行后是否删 POOL 并写 RECORD？
- [ ] 主细表：MASTER/DETAIL 是否成对？
- [ ] 预交金：扣费是否同时记 CONSUME 流水？退费是否退回账户？
- [ ] 门诊/住院：是否误用 `_OUTP_` / `_INP_` 表？
