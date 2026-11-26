# 合成资料字典

`fixtures/records.json` 是记录数组。`id` 全局唯一，`kind` 是类型，`links` 指向本资料集内的记录。身份按稳定ID判断，不能以名称替代。日期采用ISO 8601；带时区的时间按实际时刻比较。输入可继续新增，样例数量不是产品容量。

## 业务含义

- `inspection`：覆盖取样时确定组成；新来源加入后需新取样，单纯减少数量不失效。相同已检来源的封闭转罐可按原样品范围追溯。
- `meter-reading`：同校准累计量差值，换校准须有previousEndKg交接；无交接保持待核。
- `source-lot`：不同进口申报不得互相核销，即使品类相同。
- `quantity`：kg为整数，演练不做密度换算；兼容表中LPG与LPG可混，混合不代表自动合格。

## 记录与字段

- `tank`：示例ID为 `tank-a`；业务字段 `capacityKg`, `qualifiedKinds`, `pipeline`。
- `source-lot`：示例ID为 `source-a`；业务字段 `commodityKind`, `bonded`, `importDeclaration`。
- `tank-content`：示例ID为 `fill-a`；业务字段 `quantityKg`, `revision`。
- `sample`：示例ID为 `sample-a`；业务字段 `sampledAt`, `compositionDigest`。
- `inspection`：示例ID为 `lab-a`；业务字段 `scopeKind`, `result`, `validUntil`。
- `ship-order`：示例ID为 `ship-a`；业务字段 `quantityKg`, `shortToleranceKg`, `arrival`, `departure`。
- `berth`：示例ID为 `berth`；业务字段 `pipeline`, `rateKgHour`。
- `incoming-refill`：示例ID为 `refill`；业务字段 `quantityKg`, `at`, `revision`。
- `meter-reading`：示例ID为 `meter-a`；业务字段 `meterId`, `calibration`, `sequence`, `cumulativeKg`, `previousEndKg`。

`incoming-`类型及申请、提议记录只是可提交的输入事实，不表示已受理、已签认或已执行。对事实的审核、权限控制和业务后果没有在联调程序里实现。

所有船舶、罐源、计量和通关数据为合成，联调服务不控制真实码头。

`fixtures/actors.json` 的token只供本地演练。应用应从已验证身份取得权限，不能信任请求自行声明的角色。
