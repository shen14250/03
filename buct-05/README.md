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
README.md                     本文档
```

## 使用流程

1. 读 /input/case.json，取 case_id、output_contract、source 英文方法段。
2. 逐句识别被动结构，标出受事主语与动词。
3. 提取并锁定术语（缩写型号原样保留）。
4. 建数字与单位核对清单。
5. 逐句翻译保持被动，记录每句语态映射。
6. 写 /app/output/result.json，含 translation、passive_voice_map、terminology_table、number_unit_check。

## 最小调用示例

以下为示意示例，非正式案例结果。正式案例的 source 与 output_contract 以平台提供的 /input/case.json 为准。

```json
{
  "case_id": "example",
  "status": "success",
  "output_contract": {
    "translation": "<中译终稿>"
  },
  "translation": "<中译终稿>",
  "passive_voice_map": [
    {"id": "S1", "source": "<原文被动句>", "translation": "<译文被动句>", "source_voice": "passive", "target_voice": "passive", "passive_marker": "经|由|在……上", "invented_agent": null}
  ],
  "terminology_table": [
    {"id": "T1", "en": "<原文术语>", "zh": "<锁定译名>", "note": "<备注>"}
  ],
  "number_unit_check": [
    {"id": "N1", "source": "<原文片段>", "target": "<译文落点>", "value": "<数值>", "unit": "<单位>", "converted": false, "rounded": false}
  ]
}
```

## 输出约定

result.json 必含 case_id、status、output_contract 全字段、translation、passive_voice_map、terminology_table、number_unit_check、sources、uncertainty、change_log。结构见 templates/methods-schema.json。

## 限制

- 被动语义是硬约束：不得用主动句替换被动句。
- 不预置任何正式案例答案；示意示例仅用于说明产出形态。
