# 方法段英译中 Skill（methods-passive-zh-translation）

把英文实验方法段译成中文，保留被动语态语义与主语信息重心，不把被动硬改主动。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 被动留 | 用「经」「由」「在……上」等保持被动，不补造「我们/研究人员」等动作发出者 |
| 重心稳 | 原文句首受事主语在译文仍是信息重心，不改成操作者开头 |
| 术语准 | 试剂仪器方法术语一词一译，缩写与型号（PBS、Bruker Avance III）原样保留 |
| 数字单位全 | 数值单位温度浓度时间次数照抄，不换算不取整 |

## 目录

```
SKILL.md                      Skill 本体（规则、工作流、自检、异常处理）
templates/methods-schema.json 被动语态映射、术语表、数字单位核对表模板
result.json                   示例输出（演示本 Skill 的产出形态）
README.md                     本文档
```

## 使用流程

1. 读 /input/case.json，取 case_id、output_contract、source 英文方法段。
2. 逐句识别被动结构，标出受事主语与动词。
3. 提取并锁定术语（缩写型号原样保留）。
4. 建数字与单位核对清单。
5. 逐句翻译保持被动，记录每句语态映射。
6. 写 /app/output/result.json，含 translation、passive_voice_map、terminology_table、number_unit_check。

## 输出约定

result.json 必含 case_id、status、output_contract 全字段、translation、passive_voice_map、terminology_table、number_unit_check、sources、uncertainty、change_log。示例见根目录 result.json。

## 限制

- 被动语义是硬约束：不得用主动句替换被动句。
- 正式案例由平台提供；本仓库 result.json 仅为演示输出形态，不冒充正式案例答案。
