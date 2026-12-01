---
name: abstract-zh-terminology-translation
description: "Translate a supplied English abstract into Chinese with one locked rendering per term, every numeral and unit kept verbatim with no conversion or rounding, and no information added or dropped. Deliver the Chinese text, a terminology table, a number and unit reconciliation table and an add or omit self-check. Trigger on abstract translation, terminology consistency, number unit verbatim, information preserving Chinese rendering."
---

# 摘要中译 Skill（术语一致、数字单位原样、不增删信息）

把题面给出的英文摘要译成中文。本 Skill 只规定规则与方法，翻译与核对由模型完成。三条硬约束：术语统一、数字与单位原样保留、不增删信息。

## 四个硬性目标

1. 术语稳：同一术语全篇只用一个译名，先定名后使用；缩写首次出现写「全称（缩写）」，之后统一写法；学科固定译名不另造。
2. 数字准：数值、小数、百分数、统计量、上下标原样照抄，不四舍五入、不改写、不换成汉字数字。
3. 单位留：单位与符号（mg/day、%、p<、mg、K、mL 等）原样保留，不换算、不翻译、不遗漏。
4. 信息全：原文每个语义要素都译出，不增补原文没有的结论，也不删减原文已有的事实；否定、限定、比较、因果与原文一致。

## 执行步骤

### 第 1 步 读输入

读 /input/case.json，取 case_id、任务要求、output_contract 字段、source（英文摘要原文）与材料路径。若同时提供 /input/task.md，按其中范围翻译。以原文实际内容为准，找不到原文则 status=failed 并写明缺失路径。

### 第 2 步 提取并锁定术语表

从摘要中抽取术语与专有名词（疾病、药物、指标、试验设计术语、机构与物质名、缩写），逐一确定唯一译名并建术语表。一词一译，先定名后使用。缩写首次出现写「全称（缩写）」，例如「低密度脂蛋白胆固醇（LDL-C）」。术语表每项含：原文术语、锁定译名、首次位置、备注与禁用写法（同义改写）。

### 第 3 步 建数字与单位核对清单

把原文中的数值、单位、统计量、上下标、括号内容逐项列出，形成译后核对清单。数值照抄，单位原样，p 值、百分号、区间、小数点都不改动。区分「语言书写转换」与「单位换算」：week 译为「周」、participants 配「例」属量纲不变的中文书写，允许；mg/day 改为「毫克每天」属换算或改写，禁止。

### 第 4 步 逐句翻译

按原文句子顺序逐句翻译，不跳句、不并句、不拆意。每句先识别主语与动作，再按中文习惯组织。术语用第 2 步锁定译名，数字单位按第 3 步照抄。比较关系（versus、compared with）译出方向与对象，不混淆治疗组与对照组。

### 第 5 步 增删自查

逐句对照原文与译文，确认没有多译（原文没有的信息）与漏译（原文有但译文没有的信息）。限定词（only、solely、up to、at least）、否定（no、not）、统计量（p<0.001）必须保留。句式与语序调整（如 in placebo 提前为「安慰剂组」）允许，但必须在自查中登记，证明命题不变。

### 第 6 步 输出结构化结果

写 /app/output/result.json，必须是合法 JSON。必含：case_id、status（success/partial/failed 及原因）、output_contract 中每个字段、translation（中译终稿）、terminology_table（术语表）、number_unit_check（数字与单位逐项核对表）、information_check（增删自查）、sources、uncertainty、change_log。可选再写 answer.md 供人阅读，但 result.json 是主结果。

## 自检清单

逐项核对：每个术语译名是否全篇一致，缩写是否首次给全称；数字小数百分数正负号上下标是否照抄、未四舍五入；单位与符号是否原样、未换算；是否有多译或漏译；比较关系方向与对象是否正确；否定限定统计量是否保留；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id。

## 异常处理

术语无固定译名：采用通行译名并在备注说明，全篇保持一致。多义术语：按语境选译并在备注写明理由。数字疑似错误：照抄并标 [[待核]]，不改写。单位罕见：原样保留，不自行换算。原文残缺或乱码：保留原文片段并标 [[原文残缺]]，不补造。找不到材料：status=failed 并写明路径，停止。

## 资源

templates/abstract-schema.json（术语表、数字单位核对表、结果字段模板）、README.md、result.json（示例输出，不冒充正式案例）。核心翻译按本文规则完成。
