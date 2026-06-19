---
description: Generate ONE exam-realistic AI-901 practice question, two-phase. Shows a plain-English pick-list when you do not specify options.
argument-hint: "[domain: identify|implement] [bloom: Remember|Understand|Apply|Analyze] [difficulty: easy|medium|hard]"
allowed-tools: Read, Grep, Glob, mcp__ai901buddy-mslearn__microsoft_docs_search, mcp__ai901buddy-mslearn__microsoft_docs_fetch, mcp__ai901buddy-mslearn__microsoft_code_sample_search
---

Use the **ai901-cert-buddy** subagent and the **ai901-item-creator** skill to generate ONE original, exam-realistic AI-901 practice question.

Requested options (any may be blank): $ARGUMENTS

## If an option is missing, do not guess silently

A beginner cannot be expected to know the Bloom levels or the domain split. When `domain`, `bloom`, or `difficulty` is not supplied, show this short menu in plain language, then proceed with the marked defaults and tell the learner in one line which defaults you used and how to change them.

**Domain** (which half of the exam):

- `identify` -- Identify AI concepts and capabilities (40-45% of the exam)
- `implement` -- Implement AI solutions by using Microsoft Foundry (55-60%)
- *default:* a pick weighted by exam percentage

**Bloom level** (how hard you have to think):

- `Remember` -- recall a fact (for example, which service does OCR)
- `Understand` -- explain an idea in your own words
- `Apply` -- use it in a scenario *(default)*
- `Analyze` -- compare options and choose the best fit

**Difficulty:** `easy` | `medium` *(default)* | `hard`

Example of the one-line note to show: "No options given, so I picked the Implement domain, Apply, medium. Add for example `domain=identify bloom=Remember` to steer."

## Then generate

1. Ground the correct behavior in Microsoft Learn through the `ai901buddy-mslearn` MCP server.
2. **Phase 1:** present the metadata, the scenario stem, and the answer choices ONLY. Stop and wait.
3. **Phase 2 (after I answer):** reveal the correct letter, a two-sentence rationale per choice, and the Microsoft Learn URLs.
4. Randomize the correct letter across A, B, C, and D, and the fictional company across the approved list.
