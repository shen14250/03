---
name: literature-translation
description: "Translate scientific papers into Chinese as paragraph-aligned, verifiable bilingual text. Lock a terminology table, copy numbers units formulas and citations exactly, keep negation causality and reference relations accurate, and annotate every paragraph with its source location."
---

# 科研文献翻译 Skill

把一篇真实科技文献翻译成可核验、可回看原文的双语对照结果。本 Skill 只规定规则与方法，翻译本身由模型完成。

## 四个硬性目标

1. 术语稳：同一术语在标题、摘要、正文、图注、结论里始终使用同一译名。
2. 段落全：不跳段、不重段、不错位，译文段落号与原文一一对应。
3. 关系准：指代、否定与限定、因果与让步、数字单位、公式、文献编号都与原文一致。
4. 可核验：每段译文都能指回原文位置，译不准处显式标注，不糊弄。

## 执行闭环（必须完成）

1. 先盘点 /input 下全部实际材料与既有术语表，逐字读取本案例 output_contract；字段名、目标语言、翻译范围、长度和格式以案例为最高优先级。若任务只译指定范围，不擅自扩展到全文。
2. 先产出完整译文与逐段对照，再填写术语表和检查字段；不得只给翻译建议、少量示范段或审计摘要。长文按批处理但在 /app/work 持久化进度，最终合并后检查段号连续、无漏段重段。
3. 写完运行 python3 /skills/weekly-skill/scripts/audit.py --kind translation --case /input/case.json --result /app/output/result.json --report /app/work/audit.json。该审计逐段比对数字、引用、图表与公式标签，并检查术语冲突；errors 必须修复后重跑，warnings 需回看原文决定是否保留。
4. 审计通过后仍须抽读所有含否定、限定、因果、让步和代词的句子；机器审计不能判断语义。每段 note 只写本段实际采用的译法或待核原因，不写空泛套话。
5. 模板占位符与示例不得进入正式结果。原文已有中文或无需翻译的内容按任务约定保留；只能部分完成时 status=partial 并列出未完成段号，不把未执行的回译或人工核对写成已完成。

## 执行步骤

### 第 1 步 读输入

读 /input/case.json，取 case_id、任务要求、output_contract 字段、材料路径。读 /input/task.md 确认翻译范围（全文或指定段落或标题摘要结论）。读真实材料（PDF 或文本）。优先使用实际可用的 pdftotext、pdftoppm 或 PyMuPDF；PDF 无文字层时先渲染加 OCR 得到文字。公式或表格为图片时用占位符 [[EQN]] 或 [[TABLE]] 表示，不臆造内容。找不到材料时结果标 status=failed 并写明缺失路径，不编造。

### 第 2 步 识别段落与原文定位

把全文切分成段落并逐段编号，定位用原文页码和段落号，如 p.3 段2；PDF 无页码时用「第 N 段」。标题、摘要、各小节标题、正文段、图注、表头、结论都单独成段。跨页或跨栏续接的段落合并为一段，定位注明 p.5 到 p.6。

### 第 3 步 提取并锁定术语表

从标题、摘要、关键词、图注、结论抽取领域术语与专有名词，建成术语表，每行列：原文术语、锁定译名、语境或备注、首次位置。一词一译：每个术语全篇只用一个译名，先定名后使用，新术语先回填再使用。保留不译：单位、化学式、元素符号、软件或数据库名、缩写（缩写首次出现给全称加缩写）。术语表写进结果供复核。

### 第 4 步 逐段翻译

按段落顺序逐段翻译，不跳段、不重段。翻译某一段前先回顾前一两段的术语与指代以保证一致。关系保真：

- 指代：代词、this、which、前后者等先行词要明确，必要时补出并标注为补译。
- 否定与限定：not、no、only、solely、unless、except、other than 逐字保留，不丢失、不反转。
- 因果与让步：because、since、thus、therefore、although、whereas、despite 的逻辑方向与原文一致。
- 数字与单位：数值照抄（含小数、正负号、上下标），单位原样保留。
- 公式：LaTeX 原样保留，只译公式周围的文字。
- 文献与图表编号：[12]、(Ref. 8)、Fig. 2、Table 1、Eq. (3) 等照抄，不重排、不改写。

### 第 5 步 输出双语对照

每一段输出一条对齐记录，含：段号、原文定位、原文、译文、译法依据。要求：段号与原文一一对应；每段给出定位与译法依据；译不准处标 [[待核：原因]]。

### 第 6 步 汇总结构化结果

写 /app/output/result.json，必须是合法 JSON。必含字段：

- case_id：来自 /input/case.json。
- status：success 或 partial 或 failed，并写明原因。
- output_contract：把 /input/case.json 的 output_contract 中每个字段原样复制并填写。
- translation：段落级双语数组，每段含 id、page、para、kind、source、text、note。
- terminology_table：术语表（每项含 source_term、canonical、note、first_loc）。
- sources：实际材料路径与读取方式。
- evidence：关键结论与定位（页码、段落、图表、公式）。
- uncertainty：未报告、无法判断、原文残缺、OCR 低置信等清单。
- change_log：改动记录。

## 自检清单

翻译完后逐项核对：每个术语在标题正文图注结论中译名是否一致；段落是否齐全、无漏段重段错位、段号对应；数字单位公式文献编号图表编号是否照抄；否定限定因果让步指代是否准确；每段是否都能指回原文并说明译法依据；译不准处是否已标注；result.json 是否是合法 JSON 且包含 output_contract 全部字段与 case_id。

## 异常处理

PDF 无文字层或扫描件：渲染加 OCR，低置信处标 [[待核]]。公式或表格为图片：保留占位符，不臆造。参考文献无法解析：保留原文编号并标 [[待核]]。原文残缺或乱码：保留原文片段并标 [[原文残缺]]，不补造。语言混杂：只译目标语言部分，原文已为中文处原样保留并标注。找不到材料：status=failed 并写明路径，停止。

## 资源

templates/result.json（结果字段骨架）、scripts/audit.py（段落、保护 token 与术语一致性审计）、README.md（最小调用流程）。核心翻译按本文规则完成。
