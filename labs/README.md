# Labs and grading

Each lab the buddy generates is saved here as its own folder, `labs/<slug>/`, so it can be auto-graded against a canonical answer key.

## Files in a lab folder

| File | Who writes it | Purpose |
| --- | --- | --- |
| `lab.md` | the buddy (`/lab`) | The learner-facing hands-on lab: objective, steps, validation gates, cleanup |
| `answer-key.json` | the buddy (`/lab`) | The canonical key a grader compares against |
| `submission.json` | the learner | What the learner actually observed, keyed by check `id` |

## answer-key.json schema

```json
{
  "lab_id": "vision-ocr-01",
  "objective": "Read printed text from an image with Azure AI Vision",
  "domain": "identify",
  "total_points": 100,
  "checks": [
    { "id": "resource_created", "description": "An Azure AI Vision resource exists", "expected": "yes", "points": 30 },
    { "id": "ocr_text_found",  "description": "OCR output contains the label text", "expected": "SHIP TO", "points": 40 },
    { "id": "cleanup_done",    "description": "The resource group was deleted",      "expected": "yes", "points": 30 }
  ]
}
```

Each check has an `id` (stable key), a `description`, an `expected` value, and `points`. The sum of `points` should equal `total_points`.

## submission.json shape

A flat object mapping each check `id` to the value the learner observed:

```json
{
  "resource_created": "yes",
  "ocr_text_found": "SHIP TO",
  "cleanup_done": "no"
}
```

## Grading

Run `/grade <slug>`. The command reads `answer-key.json` and `submission.json` and calls the **cert-buddy** MCP tool `grade_lab`, which compares each submitted value against the expected value (case-insensitive, trimmed), sums the points for passing checks, and returns the score, the percentage, and a per-check pass or fail list. Comparison is intentionally simple and transparent so the grading is easy to audit and extend.
