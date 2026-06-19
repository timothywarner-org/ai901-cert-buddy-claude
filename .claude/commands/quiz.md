---
description: Generate ONE exam-realistic AI-901 practice question, two-phase (stem first, rationale after you answer).
argument-hint: "[domain=identify|implement] [bloom=Apply] [difficulty=medium]"
allowed-tools: Read, Grep, Glob, mcp__ai901buddy-mslearn__microsoft_docs_search, mcp__ai901buddy-mslearn__microsoft_docs_fetch, mcp__ai901buddy-mslearn__microsoft_code_sample_search
---

Use the **ai901-cert-buddy** subagent and the **ai901-item-creator** skill to generate ONE original, exam-realistic AI-901 practice question.

Arguments (all optional): $ARGUMENTS

Parse them as:
- `domain` = identify | implement (blank = pick one weighted by exam percentage and say which).
- `bloom` = Remember | Understand | Apply | Analyze | Evaluate.
- `difficulty` = easy | medium | hard.

Rules:
1. Ground the correct behavior in Microsoft Learn via the `ai901buddy-mslearn` MCP server before writing.
2. **Phase 1:** present the metadata, the scenario stem, and the answer choices ONLY. Then stop and wait.
3. **Phase 2 (after I answer):** reveal the correct letter, a two-sentence rationale per choice, and the Microsoft Learn URLs.
4. Randomize the correct letter across A-D and the fictional company across the approved list.
