---
description: Build a brief, self-validating hands-on Microsoft Foundry lab for an AI-901 objective.
argument-hint: "[topic, e.g. 'Foundry agent' or 'Azure AI Vision OCR']"
allowed-tools: Read, Grep, Glob, mcp__ai901buddy-mslearn__microsoft_docs_search, mcp__ai901buddy-mslearn__microsoft_docs_fetch, mcp__ai901buddy-mslearn__microsoft_code_sample_search
---

Use the **ai901-cert-buddy** subagent and the **ai901-lab-creator** skill to build a short hands-on lab on: $ARGUMENTS

Rules:
1. Ground every step, service name, and code sample in Microsoft Learn first. Cite the URLs.
2. Use keyless auth via Microsoft Entra ID (`DefaultAzureCredential`). No API keys.
3. Include a validation gate (how the learner confirms it worked) and a mandatory cleanup step so nothing keeps billing.
4. Calibrate to a beginner who knows Python syntax and basic Azure.
