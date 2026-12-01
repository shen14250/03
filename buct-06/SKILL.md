---
name: glossary-backtranslation-check
description: "Check a paragraph translation with a supplied glossary by translating English to Chinese, back-translating the Chinese to English, then comparing the back-translation against the source to list semantic differences and give corrections. Lock glossary terms, preserve numbers and relations, and verify fixes with a second round-trip. Trigger on back translation check, glossary driven translation, semantic drift detection, round trip verification."
---

# 术语表驱动的段落回译检查 Skill

给定术语表与一段英文，先按术语表译成中文，再把中文回译成英文，逐项比较回译与原文的语义差异，列出差异点并给出修正。本 Skill 只规定规则与方法，翻译与比对由模型完成。

## 四个硬性目标

1. 术语锁：术语表中的词严格按给定译名翻译，回译时也必须回到同一英文词，不替换同义词。
2. 译得全：首译不跳句、不增删信息，数字、单位、否定、因果、指代与原文一致。
3. 回译真：回译忠实于中文译文的字面语义，不为了和原文一致而「美化」回译，暴露真实漂移。
4. 差异清：回译与原文的每处语义差异都列出类型、位置、原因与修正，修正后再回译复核，确认收敛。

## 执行步骤

### 第 1 步 读输入

读 /input/case.json，取 case_id、任务要求、output_contract 字段、glossary（术语表）、source（英文段落原文）。若同时提供 /input/task.md，按其中范围处理。以原文实际内容为准，找不到原文则 status=failed 并写明缺失路径。

### 第 2 步 锁定术语表

把 glossary 中的每对「英文=中文」记录为硬约束，建术语锁定表。翻译时源词只能用给定中文，回译时该中文只能回到同一英文词。术语表外的词按通行译名处理，并在备注中登记。

### 第 3 步 首译（英译中）

按术语表把英文段落译成中文，逐句对应，不跳句、不增删。数字、单位、否定、因果、指代保真。术语表词严格使用给定译名。

### 第 4 步 回译（中译英）

把中文译文再译回英文。回译必须忠实于中文的字面语义，不参考原文「纠正」到与原文一致。目的是让语义漂移暴露出来，而不是掩盖它。

### 第 5 步 逐项比对差异

逐句比较回译与原文，找出每处语义差异，按类型归类（术语漂移、词义偏差、信息增减、关系改变、数字单位变化、指代偏移、语序导致的主次变化）。每处差异给：位置（句/短语）、原文、回译、类型、是否影响命题、修正建议。

### 第 6 步 修正并二次回译复核

按差异修正中文译文或回译表述，再回译一次，确认差异已收敛或消除。保留修正前后对照。

### 第 7 步 输出结构化结果

写 /app/output/result.json，必须是合法 JSON。必含：case_id、status（success/partial/failed 及原因）、output_contract 中每个字段、glossary（术语锁定表）、translation_cn（首译中文）、back_translation_en（回译英文）、differences（差异点列表）、corrections（修正建议）、second_round（二次回译复核）、sources、uncertainty、change_log。

## 自检清单

逐项核对：术语表词是否严格按给定译名、回译是否回到同一词；首译是否逐句对应、无增删；回译是否忠实于中文、未「美化」；每处差异是否列全类型与位置；修正是否二次回译复核；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id。

## 异常处理

术语表词歧义：按给定译名执行，歧义在备注登记。回译产生同义词（如 method 变 approach）：若不影响命题记为轻微差异，若改变术语边界记为术语漂移。差异无法收敛：标记 [[待核]] 并说明。原文残缺：保留原文片段并标 [[原文残缺]]。找不到材料：status=failed 并写明路径，停止。

## 资源

templates/backtranslation-schema.json（术语锁定、差异点、修正、二次回译字段模板）、README.md、result.json（示例输出，不冒充正式案例）。核心比对按本文规则完成。
