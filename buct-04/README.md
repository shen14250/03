# 摘要中译 Skill（abstract-zh-terminology-translation）

把题面给出的英文摘要译成中文，保证术语统一、数字与单位原样保留、不增删信息。重点解决三个难点：

| 难点 | 机制 |
|-|-|
| 术语稳 | 一词一译，先定名后使用；缩写首次写全称；每条术语登记禁用同义写法 |
| 数字单位准 | 数值照抄、不四舍五入；单位原样、不换算；区分「中文书写」与「单位换算」 |
| 信息全 | 逐句对齐、逐信息单元增删自查；句式调整登记在案，命题不变 |

## 目录

```
SKILL.md                        Skill 本体（规则、工作流、自检、异常处理）
templates/abstract-schema.json  术语表、数字单位核对表、结果字段模板
README.md                       本文档
```

## 使用流程

1. 读 /input/case.json，取 case_id、output_contract、source 英文摘要。
2. 提取术语并锁定唯一译名（缩写首次全称）。
3. 建数字与单位核对清单。
4. 逐句翻译，术语用锁定译名、数字单位照抄。
5. 增删自查，逐信息单元确认在位。
6. 写 /app/output/result.json，含 translation、terminology_table、number_unit_check、information_check。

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
  "terminology_table": [
    {"id": "T1", "en": "<原文术语>", "zh": "<锁定译名>", "note": "<备注>"}
  ],
  "number_unit_check": [
    {"id": "N1", "source": "<原文片段>", "target": "<译文落点>", "value": "<数值>", "unit": "<单位>", "converted": false, "rounded": false}
  ],
  "information_check": {
    "sentence_alignment": {"source_sentences": 0, "translated_sentences": 0},
    "added": [],
    "omitted": []
  }
}
```

## 输出约定

result.json 必含 case_id、status、output_contract 全字段、translation、terminology_table、number_unit_check、information_check、sources、uncertainty、change_log。结构见 templates/abstract-schema.json。

## 限制

- 翻译忠实于原文，术语表是硬约束，数字单位不换算不取整。
- 不预置任何正式案例答案；示意示例仅用于说明产出形态。
