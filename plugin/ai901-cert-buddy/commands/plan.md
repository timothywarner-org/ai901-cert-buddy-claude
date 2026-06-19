---
description: Build a personalized AI-901 study plan from your confidence ratings across the two exam domains.
argument-hint: "(optional) e.g. 'identify=weak implement=moderate' (levels: strong|moderate|weak|unknown)"
allowed-tools: Read, Grep, Glob, mcp__ai901buddy-mslearn__microsoft_docs_search, mcp__ai901buddy-mslearn__microsoft_docs_fetch
---

Use the **ai901-cert-buddy** subagent and the **ai901-study-planner** skill to build a personalized AI-901 study plan.

Starting input (optional): $ARGUMENTS

## If no ratings are given, show the pick-list

Present the two AI-901 domains with their exam weights, and ask the learner to rate each on a simple scale, explained in plain language:

- **Domain 1** -- Identify AI concepts and capabilities (40-45%)
- **Domain 2** -- Implement AI solutions by using Microsoft Foundry (55-60%)

Confidence levels:

- `strong` -- comfortable, needs light review only
- `moderate` -- familiar, needs targeted practice
- `weak` -- limited experience, needs focused study
- `unknown` -- not sure, treat as weak

## Then plan

1. Order study from weakest to strongest; within equal confidence, prioritize the higher-weight domain.
2. For each area give estimated hours and current Microsoft Learn module URLs (grounded through the MCP server, never invented).
