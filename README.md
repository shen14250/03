# 科研文献翻译 Skill（literature-translation）

将真实科研论文译为段落对齐、术语一致、数字与引用可核验的双语文本。核心规则与异常处理见 `SKILL.md`，结果字段骨架见 `templates/result.json`。

## 最小调用流程

1. 读取 `/input/case.json`、`/input/task.md` 与实际论文，确认目标语言、翻译范围和 output_contract。
2. 建立原文段落索引与术语表，逐段翻译并保留原文定位。
3. 写 `/app/output/result.json`，完整包含案例要求字段、translation、terminology_table、sources、evidence、uncertainty、change_log。
4. 运行 `python3 /skills/weekly-skill/scripts/audit.py --kind translation --case /input/case.json --result /app/output/result.json --report /app/work/audit.json`。
5. 修复全部 errors 并重跑；随后人工复核否定、限定、因果、让步、指代与术语一致性。

## 限制

审计器只检查结构、数字、引用、图表与公式标签，不能替代语义审校。扫描件先 OCR，低置信处标待核。模板与示例仅说明接口，不是正式案例答案；正式材料由评测平台提供。
