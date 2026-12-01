# 科研文献翻译 Skill（literature-translation）

把真实科研文献翻译为**可核验、可回看原文**的双语对照结果，重点解决四个高频难点：

| 难点 | 机制 |
|-|-|
| 术语稳 | 一词一译术语锁定，先定名后使用，缩写首次全称 |
| 段落全 | 段落级对齐，不跳段、不重段、不错位，段号与原文一一对应 |
| 关系准 | 否定、因果、指代、数字单位、公式、文献编号保真 |
| 可核验 | 每段译文指回原文位置，译不准处显式标注 |

## 目录

```
SKILL.md                  Skill 本体（规则、工作流、自检、异常处理）
templates/result.json     结构化结果模板（含 output_contract、uncertainty、change_log）
templates/terminology.txt 术语表模板
templates/bilingual.md    双语对照输出模板
README.md                 本文档
```

## 使用流程

1. 读 /input/case.json、/input/task.md 与真实材料。
2. 识别段落与原文定位，逐段编号。
3. 提取并锁定术语表（一词一译）。
4. 逐段翻译，关系保真（否定/因果/指代/数字单位/公式/编号）。
5. 输出双语对照，每段给定位与译法依据。
6. 汇总 /app/output/result.json。

## 输出约定

result.json 必含 case_id、status、output_contract 全字段、translation、terminology_table、sources、evidence、uncertainty、change_log。

## 本主题改造版

针对具体子任务的三份聚焦 Skill 见同仓库子目录：`buct-04/`（摘要中译术语一致）、`buct-05/`（方法段被动语态）、`buct-06/`（术语表驱动回译检查）。
