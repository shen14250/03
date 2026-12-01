# 术语表驱动的段落回译检查 Skill（glossary-backtranslation-check）

给定术语表与英文段落，按术语表译成中文，再回译成英文，比较回译与原文的语义差异，列出差异并给出修正。重点解决四个难点：

| 难点 | 机制 |
|-|-|
| 术语锁 | 术语表词严格按给定译名，回译必须回到同一英文词 |
| 译得全 | 首译逐句对应、不增删，数字单位否定因果指代保真 |
| 回译真 | 回译忠实于中文字面语义，不「美化」掩盖漂移 |
| 差异清 | 每处差异列类型、位置、原因、修正，二次回译复核收敛 |

## 目录

```
SKILL.md                          Skill 本体（规则、工作流、自检、异常处理）
templates/backtranslation-schema.json  术语锁定、差异点、修正、二次回译字段模板
README.md                         本文档
```

## 使用流程

1. 读 /input/case.json，取 case_id、output_contract、glossary、source。
2. 锁定术语表（每对「英文=中文」为硬约束）。
3. 首译英译中，术语表词用给定译名。
4. 回译中译英，忠实于中文字面语义。
5. 逐项比对差异，按类型归类并给修正。
6. 修正后二次回译复核收敛。
7. 写 /app/output/result.json，含 glossary、translation_cn、back_translation_en、differences、corrections、second_round。

## 最小调用示例

以下为示意示例，非正式案例结果。正式案例的 glossary 与 source 以平台提供的 /input/case.json 为准。

```json
{
  "case_id": "example",
  "status": "success",
  "output_contract": {
    "glossary": "见 glossary 字段",
    "differences": "见 differences 字段"
  },
  "glossary": [
    {"source_term": "<英文>", "zh_term": "<中文>", "locked": true}
  ],
  "translation_cn": "<首译中文>",
  "back_translation_en": "<回译英文>",
  "differences": [
    {"id": "D1", "location": "<位置>", "type": "term_drift", "original": "<原文>", "back_translation": "<回译>", "affects_meaning": true, "correction": "<修正>"}
  ],
  "corrections": [
    {"id": "C1", "target": "back_translation_en", "change": "<改动>", "reason": "<原因>"}
  ],
  "second_round": {"back_translation_en": "<二次回译>", "remaining_differences": [], "converged": true}
}
```

## 输出约定

result.json 必含 case_id、status、output_contract 全字段、glossary、translation_cn、back_translation_en、differences、corrections、second_round、sources、uncertainty、change_log。结构见 templates/backtranslation-schema.json。

## 限制

- 术语表是硬约束，回译不得替换同义词掩盖漂移。
- 不预置任何正式案例答案；示意示例仅用于说明产出形态。
