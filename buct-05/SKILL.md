---
name: methods-passive-zh-translation
description: "Translate an English experimental methods passage into Chinese while preserving the passive voice and the subject information focus, never turning the passive into an active sentence with an invented agent. Lock terminology, keep numbers and units verbatim, and annotate each sentence with its passive voice mapping. Trigger on methods translation, passive voice preservation, English to Chinese methods rendering."
---

# 方法段英译中 Skill（保留被动语态语义）

把题面给出的英文实验方法段译成中文。核心约束：保留被动语态语义与主语信息重心，不把被动硬改成带人为主语（如「我们」「研究人员」）的主动句。本 Skill 只规定规则，翻译与核对由模型完成。

## 四个硬性目标

1. 被动留：原文是被动的，译文保持被动语义，用「经」「由」「在……上」「被」「予以」等表达，不凭空补出动作发出者。
2. 重心稳：原文句首的受事主语（样品、光谱等）在译文中仍是句子的信息重心，不改成「操作者」开头。
3. 术语准：试剂、仪器、方法术语用固定译名，一词一译；缩写与型号原样保留（PBS、Bruker Avance III）。
4. 数字单位全：数值、单位、pH、温度、扫描次数、浓度原样照抄，不换算、不取整、不遗漏。

## 执行步骤

### 第 1 步 读输入

读 /input/case.json，取 case_id、任务要求、output_contract 字段、source（英文方法段原文）。若同时提供 /input/task.md，按其中范围翻译。以原文实际内容为准，找不到原文则 status=failed 并写明缺失路径。

### 第 2 步 识别被动句与主语重心

逐句识别语态：被动句标出受事主语与动词（如 Samples were lyophilized、Spectra were acquired）。记录每句的语态映射：原文被动结构、译文的被动表达方式、主语是否保持为句首信息重心。

### 第 3 步 提取并锁定术语

抽取试剂、仪器、方法、单位术语，建术语表（原文术语、锁定译名、首次位置、备注）。一词一译。缩写与型号原样保留：PBS、pH、Bruker Avance III、600 MHz 不改写；必要时在首次出现写「全称（缩写）」。

### 第 4 步 建数字与单位核对清单

把数值、单位、温度、浓度、时间、次数逐项列出。数值照抄，单位原样（h、M、K、MHz、scans 等不换算、不改为中文单位）。

### 第 5 步 逐句翻译（保持被动）

按原文句序翻译。被动句保持被动语义：优先用「样品经冷冻干燥」「光谱在……上采集」等无主句或「经/由」结构，不补造「我们/操作者/研究人员」作主语。主动句才译成主动。翻译后逐句核对主语信息重心是否与原文一致。

### 第 6 步 输出结构化结果

写 /app/output/result.json，必须是合法 JSON。必含：case_id、status（success/partial/failed 及原因）、output_contract 中每个字段、translation（中译终稿）、passive_voice_map（逐句被动语态映射）、terminology_table（术语表）、number_unit_check（数字单位核对表）、sources、uncertainty、change_log。

## 自检清单

逐项核对：被动句是否保持被动、未补造人为主语；句首受事主语是否仍是信息重心；术语是否一词一译、缩写型号是否原样；数值单位温度浓度时间次数是否照抄、未换算；是否有漏译或多译；result.json 是否合法 JSON 且含 output_contract 全字段与 case_id。

## 异常处理

被动难以直译：用「经」「由」「在……上」等被动表达，不改为主动；若确需主动，在 passive_voice_map 中登记并说明理由。术语无固定译名：采用通行译名并备注。仪器型号或缩写：原样保留，不意译。数字疑似错误：照抄并标 [[待核]]。原文残缺：保留原文片段并标 [[原文残缺]]。找不到材料：status=failed 并写明路径，停止。

## 资源

templates/methods-schema.json（被动语态映射、术语表、数字单位核对表模板）、README.md、result.json（示例输出，不冒充正式案例）。核心翻译按本文规则完成。
