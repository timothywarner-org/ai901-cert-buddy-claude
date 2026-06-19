---
description: Build a personalized AI-901 study plan from your confidence ratings across the exam domains.
argument-hint: "(optional) confidence per domain, e.g. 'identify=weak implement=moderate'"
allowed-tools: Read, Grep, Glob, mcp__ai901buddy-mslearn__microsoft_docs_search, mcp__ai901buddy-mslearn__microsoft_docs_fetch
---

Use the **ai901-cert-buddy** subagent and the **ai901-study-planner** skill to build a personalized AI-901 study plan.

Starting input (optional): $ARGUMENTS

Rules:
1. If confidence ratings are not provided, present the two AI-901 domains with their exam weights and ask me to rate each (strong / moderate / weak / unknown).
2. Order study from weakest to strongest; within equal confidence, prioritize the higher-weight domain.
3. For each area give estimated hours and current Microsoft Learn module URLs (grounded via the MCP server, never invented).
