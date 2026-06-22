# HIS5 业务规则汇总

> **用途**：汇总 HIS5 核心业务规则，供需求分析和代码审查参考  
> **更新**：交付后若发现新规则，及时更新本文档

---

## 1. 池表模式

### 流转规则
```
业务数据 → 池表(POOL)新增 → 执行后产生记录(RECORD) → 删除池表数据
```

### 核心表
| 业务环节 | 池表 | 记录表 |
|----------|------|--------|
| 门诊摆药 | `APP_OUTP_LAY_DRUG_POOL` | `APP_OUTP_LAY_DRUG_RECORDS` |
| 住院摆药 | `APP_INP_LAY_DRUG_POOL` | `APP_INP_LAY_DRUG_RECORDS` |
| 门诊单据 | `APP_OUTP_APPLY_SHEET_POOL` | `APP_OUTP_APPLY_SHEET` |
| 住院单据 | `APP_INP_APPLY_SHEET_POOL` | `APP_INP_APPLY_SHEET` |

### 校验点
- [ ] 执行后是否删 POOL 并写 RECORD？
- [ ] 池表删增是否在同一事务中？

---

## 2. 主细表模式

### 结构
```
主表(_MASTER): 单据级（患者、科室、总金额、状态）
细表(_DETAIL): 明细级（项目、数量、单价）
```

### 核心表
| 业务 | 主表 | 细表 |
|------|------|------|
| 门诊处方 | `PRES_OUTP_PRES_MASTER` | `PRES_OUTP_PRES_DETAIL` |
| 住院医嘱 | `PRES_INP_PRES_MASTER` | `PRES_INP_PRES_DETAIL` |
| 门诊结算 | `CHA_OUTP_SETTLE_MASTER` | `CHA_OUTP_SETTLE_DETAIL` |

### 校验点
- [ ] MASTER/DETAIL 是否成对操作？
- [ ] 主表金额是否等于细表合计？

---

## 3. 预交金模式

### 流转规则
```
充值: PREPAY_RECORD(新增) + PREPAY_ACCT(更新余额)
消费: PREPAY_ACCT(更新扣减) + CONSUME_MASTER(新增流水)
退费: PREPAY_ACCT(更新退回)
```

### 核心表
| 类型 | 门诊表 | 住院表 |
|------|--------|--------|
| 预交金记录 | `CHA_OUTP_PREPAY_RECORD` | `CHA_INP_PREPAY_RECORD` |
| 预交金账户 | `CHA_OUTP_PREPAY_ACCT` | `CHA_INP_PREPAY_ACCT` |
| 消费流水 | `CHA_OUTP_CONSUME_MASTER` | `CHA_INP_CONSUME_MASTER` |

### 校验点
- [ ] 扣费是否同时记 CONSUME 流水？
- [ ] 退费是否退回预交金账户？
- [ ] 余额是否实时更新？

---

## 4. 门诊/住院对称

### 命名规则
表名通过 `_OUTP_` / `_INP_` 区分，业务逻辑一致。

### 核心表对照
| 业务 | 门诊表 | 住院表 |
|------|--------|--------|
| 摆药池 | `APP_OUTP_LAY_DRUG_POOL` | `APP_INP_LAY_DRUG_POOL` |
| 预交金记录 | `CHA_OUTP_PREPAY_RECORD` | `CHA_INP_PREPAY_RECORD` |
| 费用明细 | `CHA_OUTP_CHARGE_DETAIL` | `CHA_INP_CHARGE_DETAIL` |
| 结算 | `CHA_OUTP_SETTLE_MASTER` | `CHA_INP_SETTLE_MASTER` |

### 校验点
- [ ] 是否误用 `_OUTP_` / `_INP_` 表？
- [ ] 门诊/住院逻辑是否对称？

---

## 5. 参数体系

### 系统参数
- **API**：`$getSysParamList` / `getSysParams`
- **用途**：全局配置、跨页面共享
- **示例**：`return_drug_new_valid_hours`

### 页面参数
- **API**：`$getPageControlMap(configId)`
- **用途**：单页面开关/默认值
- **示例**：`oper_date_default_empty`

### 判断原则
1. 多页面/接口共用 → 系统参数
2. 仅单页面行为控制 → 页面参数
3. 首次使用前先查原页面已有参数体系

---

## 6. 费用审核人与结算人分离

### 规则
同一 SQL 若同时维护「业务标志」与「操作人」：
- **结算/冲销/取消锁定**流程只改标志（如 `FEE_AUDIT_FLAG`），**不改操作人**（如 `FEE_AUDIT_OPERATOR`）
- **手工审核**接口才更新操作人

### 涉及表
- `PAT_IN_HOSPITAL.FEE_AUDIT_OPERATOR`
- `PAT_ADMISSION_RECORD.FEE_AUDIT_OPERATOR`

### 校验点
- [ ] 结算流程是否只改标志，不改操作人？
- [ ] 手工审核是否同时更新标志和操作人？

---

## 7. 有效期类需求模式

### 实现步骤
1. 新增系统参数（默认值 0/空 = 不限制，兼容其他医院）
2. 列表/树/消息 SQL 增加时间过滤
3. 执行入口增加校验方法，超时抛业务异常
4. 参数 jsonl 与功能代码**分 commit 提交**

### 校验点
- [ ] 参数默认值是否为 0/空？
- [ ] SQL 是否正确过滤时间？
- [ ] 执行入口是否校验有效期？

---

## 更新记录

| 时间 | 禅道号 | 更新内容 |
|------|--------|----------|
| 2026-06-21 | - | 初始版本 |
