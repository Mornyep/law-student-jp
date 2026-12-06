---
name: session
description: "就一个科目做固定题数的集中练习——択一题、记述・论文题或背诵卡片，记录成绩并更新复习计划。用户说“来 10 道[科目]”“做一组[科目]的练习”“背 5 张[科目]的卡”，或想练固定数量并让计划随之调整时使用。"
argument-hint: "<科目> <题数> [--taku | --kijutsu | --flashcards]"
---

# /session

1. 解析 `$ARGUMENTS` 的科目和题数 N。缺少时问：
   > 练哪个科目、几道？（例如 `行政法 10`、`民法 3 --kijutsu`、`憲法 5 --flashcards`）
2. 读取档案 → 目标考试、弱项、语言设定。
3. 有 `~/.claude/plugins/config/claude-for-legal/law-student/study-plan.yaml` 时读取，看这个科目的 `session_history`，把题目偏向学生弱的子论点。
4. 按方法分流：
   - `--taku`（目标是资格考试时的默认）：按 `bar-prep-questions` 的択一模式出 N 道题，按目标考试的形式（5肢択一、个数问题、组合问题等）。
   - `--kijutsu`：按 `bar-prep-questions` 的记述・论文模式出 N 道题并批改。只是为了大学期末练事例题时，按 `irac-practice` 的框架批改。
   - `--flashcards`：按 `flashcards` 的 `--drill` 流程练 N 张卡。
   - 没有指定、目标又只是大学期末时：问学生想做択一、事例题还是卡片。
5. 一道一道练。每道之后说明对错，涉及近年修法或学说对立时标出来。
6. 结束后写入结果：
   - 有 `study-plan.yaml`：按 study-plan 技能的格式追加到 `session_history`。
   - 没有：写入 `~/.claude/plugins/config/claude-for-legal/law-student/session-history.yaml`。
7. 报告（第一行写 `学习笔记 — 非法律意见`）：
   - 得分：X/N（百分比）
   - 错题：附子论点标签
   - 这次弱的子论点
   - 和以前比的规律（该科目有 2 次以上记录时）
   - 计划接下来建议做什么
