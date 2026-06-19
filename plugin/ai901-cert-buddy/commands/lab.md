---
description: Build a hands-on Microsoft Foundry lab and SAVE it as a gradable document (instructions plus a canonical answer key).
argument-hint: "[topic, e.g. 'Azure AI Vision OCR']; leave blank for a short menu of lab topics"
allowed-tools: Read, Write, Grep, Glob, mcp__ai901buddy-mslearn__microsoft_docs_search, mcp__ai901buddy-mslearn__microsoft_docs_fetch, mcp__ai901buddy-mslearn__microsoft_code_sample_search
---

Use the **ai901-lab-creator** skill to build a short, hands-on Microsoft Foundry lab on: $ARGUMENTS

## If no topic is given, offer a pick-list

Show four or five beginner-friendly AI-901 lab topics, one per AI workload (language, speech, vision, document or content understanding, and a Foundry agent), then let the learner pick or choose one and say which.

## Emit a gradable lab document

Save the lab under `labs/<slug>/` as TWO files so it can be auto-graded later with `/grade`:

1. `labs/<slug>/lab.md` -- the learner-facing lab: objective, prerequisites, numbered steps (keyless auth via Microsoft Entra ID with `DefaultAzureCredential`), validation gates, troubleshooting, and a mandatory cleanup step.
2. `labs/<slug>/answer-key.json` -- the canonical answer key a grader compares against. Follow the schema in [`labs/README.md`](../../labs/README.md): a `checks` array where each entry has `id`, `description`, `expected`, and `points`, plus a `total_points` field.

Ground every step, service name, and code sample in Microsoft Learn first, and cite the URLs in `lab.md`. When done, tell the learner where the two files were saved and that they can run `/grade <slug>` once they have recorded their results in `labs/<slug>/submission.json`.
