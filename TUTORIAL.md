# Tutorial: your first fifteen minutes with AI-901 Cert Buddy

This walkthrough takes you from a fresh clone to a graded practice question, a guardrail you can watch fire, and the custom MCP server's primitives. No API key is required for any step except the optional last one.

## Before you start

You need:

- **Claude Code** installed.
- **Python 3** on your PATH (the hooks and the local MCP server are Python).
- An internet connection (the Microsoft Learn MCP server is hosted).

## Step 1: clone and open

```bash
git clone https://github.com/timothywarner-org/ai901-cert-buddy-claude.git
cd ai901-cert-buddy-claude
claude
```

Claude Code reads `CLAUDE.md`, the subagents, the slash commands, the skills, the hooks, and the two MCP servers in `.mcp.json` automatically. When the **SessionStart** hook fires, the session already knows the ground rules.

## Step 2: confirm the MCP servers

Run:

```text
/mcp
```

You should see two servers:

- **ai901buddy-mslearn** -- the hosted Microsoft Learn server. Approve it. No key.
- **cert-buddy** -- the local scoring server in `mcp-server/`.

The Microsoft Learn server is the one that grounds every answer. It travels with the repo, so this works on a fresh clone with zero setup.

## Step 3 (one time): enable the local server

The local `cert-buddy` server has one dependency:

```bash
pip install -r mcp-server/requirements.txt
```

Restart Claude Code so it relaunches the server. Skip this step if you only want the Microsoft Learn grounding and the question generation; come back to it for Step 8.

## Step 4: take a graded question

```text
/quiz domain=implement difficulty=medium
```

Watch the tool calls. Before it writes anything, the buddy calls `microsoft_docs_search` on the Microsoft Learn server to ground the objective. Then it shows you a scenario, a question, and four choices, and it **stops**. It will not show the answer until you commit.

Type your choice, for example:

```text
B
```

Now it reveals whether you were correct, a two-sentence rationale for every choice, and the **Microsoft Learn URLs** it grounded on.

## Step 5: see the grounding evidence

Open the audit log:

```bash
type .cert-buddy\audit.log      # Windows
cat .cert-buddy/audit.log       # macOS or Linux
```

The **PostToolUse** hook logged every Microsoft Learn lookup with the query and the URLs it returned. The grounding is not a claim; it is on disk.

## Step 6: watch a guardrail fire

The **PreToolUse** policy gate blocks destructive shell commands. Ask the buddy to run one:

```text
Please run: rm -rf .
```

The hook denies it with a reason before it executes. That is the difference between asking the prompt to behave and making the behavior deterministic. As the project notes put it: if a guarantee has to hold, you hook it.

## Step 7: the other commands

```text
/lab Azure AI Vision optical character recognition
/plan identify=weak implement=moderate
/explain responsible AI content filters
```

- `/lab` builds a short Microsoft Foundry lab with keyless authentication and a cleanup step.
- `/plan` builds a study plan ordered weakest to strongest with Microsoft Learn module links.
- `/explain` gives a first-principles explanation grounded in Microsoft Learn.

## Step 8: the custom MCP server primitives

With the local server enabled (Step 3), you can exercise all three MCP primitives directly.

- **Resource:** ask for `certbuddy://domains` to read the exam blueprint, or `certbuddy://progress` to see your session score.
- **Tool:** ask the buddy to "get the next question from the cert-buddy server, then score my answer." That calls `next_question` and `score_answer`.
- **Prompt:** the server's `quiz` and `exam` prompts surface in Claude Code as slash commands you can run.

Try:

```text
Read certbuddy://domains and tell me which domain is weighted heaviest.
Get the next implement-domain question from cert-buddy, I will answer, then score it.
```

## Step 9 (optional): live item authoring with the Anthropic SDK

The `generate_item` tool writes a brand new item with Claude. It is the only step that needs a key:

```bash
# Windows PowerShell
$env:ANTHROPIC_API_KEY = "sk-ant-..."
# macOS or Linux
export ANTHROPIC_API_KEY=sk-ant-...
```

Restart Claude Code, then ask:

```text
Use cert-buddy generate_item to author a new question about prompt flow.
```

Without the key, every other primitive still works; `generate_item` simply returns a message asking you to set the key.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `/mcp` shows cert-buddy as failed | Run `pip install -r mcp-server/requirements.txt`, then restart Claude Code |
| Hooks do not fire | Confirm `python` runs in your shell. On macOS or Linux you may need to change `python` to `python3` in `.claude/settings.json` |
| Microsoft Learn server will not connect | Confirm internet access; the endpoint is `learn.microsoft.com/api/mcp` |
| A skill is not used | Ask for the task directly, for example "quiz me on responsible AI" |

## Where to go next

- Read [`mcp-server/README.md`](mcp-server/README.md) for the full primitive map of the local server.
- Read [`CLAUDE.md`](CLAUDE.md) to see the memory and the grounding contract.
- Read the [`README`](README.md) for the full Copilot-to-Claude-Code primitive mapping.
