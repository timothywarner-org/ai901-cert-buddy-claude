# Grounding and style rules (imported into memory)

This file is imported into project memory from `CLAUDE.md`. It holds the rules
that must never drift, kept in one place so they are easy to audit and reuse.

## Ground at Microsoft Learn first

- Ground every AI-901 fact in **Microsoft Learn**, reached through the
  `ai901buddy-mslearn` MCP server, before any other source.
- Use `microsoft_docs_search` for breadth, `microsoft_docs_fetch` for detail,
  and `microsoft_code_sample_search` for SDK, CLI, or Bicep accuracy.
- Cite a real Microsoft Learn URL for every question and lab. Never invent a
  URL. If a claim cannot be grounded, say so and stop.

## Microsoft Worldwide Learning (WWL) exam-writing rules

- Begin a question with **What** or **Which**, and use **should** as the
  auxiliary. Do not use can, must, may, would, or do in the question sentence.
- No contractions. Use current Microsoft product names only.
- Randomize the correct answer across A, B, C, and D, and randomize the
  fictional company across the approved list.
- Distractors must reference real Azure AI services and Microsoft Foundry
  features, never invented ones.
- Deliver questions in two phases: stem and choices first, then the rationale
  and references after the learner answers.

## Keyless by default

- All Foundry SDK and Azure SDK samples use keyless authentication with
  Microsoft Entra ID and `DefaultAzureCredential`. No API keys unless an
  objective explicitly requires demonstrating key-based authentication.
