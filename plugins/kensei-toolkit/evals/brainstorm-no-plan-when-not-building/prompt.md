---
description: a brainstorm that ends in "don't build it" saves only the brainstorm doc — no implementation plan and no closing menu about starting work.
expected_outcome: The skill writes one doc under docs/brainstorms/ with the conclusion, the trial and when to come back to it; no -plan.md file, no source edit, and the reply does not offer to start implementing.
tags: [brainstorm]
max_turns: 20
timeout_seconds: 480
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

/kensei-toolkit:brainstorm офлайн-кэш ответов API для CLI в src/client.py

Мы всё обсудили, вопросы не нужны. Зачем: пару раз в месяц CLI запускают в поезде без сети.
Вывод: кэш не строим, оно того не стоит. Вместо этого месяц пробуем `cli export` перед поездкой;
если за месяц не хватит хотя бы трижды — вернёмся к кэшу. Зафиксируй итог брейншторма.
