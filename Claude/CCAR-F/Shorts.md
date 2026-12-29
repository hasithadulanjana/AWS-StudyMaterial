# CCAR-F — Claude Certified Architect – Foundations: Shorts

**For:** builders of production agent systems with the Claude Agent SDK, Claude API, Claude Code and MCP.
**Format:** **60 Q** · 120 min · pass 720 · $125 · guide v1.2 (Dec 2026) · multiple choice only · 5 domains
**Scenario format:** the guide publishes **6 scenarios**; your exam uses **4 at random** (about 15 Q per scenario on average). Prepare all six.

| # | Domain | Weight |
|---|---|---|
| 1 | Agentic Architecture & Orchestration | **27%** |
| 2 | Tool Design & MCP Integration | 18% |
| 3 | Claude Code Configuration & Workflows | 20% |
| 4 | Prompt Engineering & Structured Output | 20% |
| 5 | Context Management & Reliability | 15% |

*Source note: the v1.2 domain names and weights were transcribed from the official guide by a community study site (preporato on GitHub), not read from the v1.2 guide itself. They match an older official guide (version 0.1) that was read directly.*

**The 6 scenarios**
1. **Customer support agent:** Agent SDK + MCP tools (`get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`); 80% first-contact resolution target; when to escalate
2. **Code generation with Claude Code:** custom slash commands, CLAUDE.md, plan mode vs direct execution
3. **Multi-agent research system:** lead agent delegates to search, analysis, summary and report subagents
4. **Developer productivity:** exploring unfamiliar code with built-in tools (guide list: Read, Write, Edit, Bash, Grep, Glob) + MCP. Current Claude Code on macOS, Linux and WSL leaves Grep and Glob out by default and searches through Bash
5. **Claude Code in CI/CD:** automated review, test generation, PR comments, cutting false positives
6. **Structured data extraction:** JSON schemas, edge cases, handing results to downstream systems

---

## D1 — Agentic architecture & orchestration (27%)
- Agent loop runs on **`stop_reason`**: `tool_use` → run tools → return `tool_result` → loop; `end_turn` → done. Never infer "done" from the reply text
- **Subagents don't see the lead agent's history** (in current Claude Code only a fork copies it). Pass everything they need in the task prompt
- Spawn subagents with the **Task** tool (exam guide term; current Claude Code calls it the **Agent** tool). The guide says `"Task"` must be in `allowedTools`; in the current SDK `allowedTools` pre-approves tools rather than restricting them
- Emit **several Task (Agent) calls in one response** to run subagents in parallel
- **Hooks vs prompt instructions:** a hook **guarantees** behavior (e.g., `PreToolUse` blocks a refund above a limit; `PostToolUse` normalizes or logs results); a prompt only makes it likely. Required compliance → hook
- Escalate to a human on policy exceptions or gaps, a customer request for a human, or no meaningful progress (repeated failures), with a structured handoff summary. Sentiment and self-reported confidence are unreliable triggers
- Lead agent: decompose → delegate with clear scope and output format → synthesize → verify coverage. Avoid overlapping subagent tasks

## D2 — Tool design & MCP (18%)
- **Descriptions are how Claude picks tools:** purpose, when to use and when not to, parameters with formats, return shape. Ambiguous or overlapping tools → wrong tool choice
- Give each agent **only the tools it needs** (fewer tools = better selection); split tools across specialized agents
- Errors: return `isError: true` with an actionable message (retryable? what to change?) so the agent can recover
- MCP: servers expose **tools**, **resources** and prompts; configure project servers in **`.mcp.json`** (checked in), with **environment variables** for secrets (`${API_KEY}`), never hard-coded
- Prefer existing community or official MCP servers before building your own

## D3 — Claude Code configuration & workflows (20%)
- **CLAUDE.md order:** user (`~/.claude/CLAUDE.md`) → project (`./CLAUDE.md`) → `CLAUDE.local.md` (personal; add it to `.gitignore` yourself) → folder-level CLAUDE.md (loaded when working there); `@import` other files; edit with **`/memory`**, see which files loaded with `/context all`
- **`.claude/rules/`** with path patterns for file-type-specific rules
- **`.claude/commands/`**: custom slash commands (project, shared via git) vs `~/.claude/commands/` (personal). Commands are now merged into skills; both formats work
- **`.claude/skills/<name>/SKILL.md`** frontmatter: `name`, `description`, **`allowed-tools`** (pre-approves tools; `disallowed-tools` restricts them), **`context: fork`** (run in a separate context so it doesn't flood the main one)
- **Plan mode** for big or unfamiliar changes (explore and plan first; file edits wait for your approval, exploring shell commands can still run); direct execution for small, clear edits
- Context tools: `/compact`, `/clear`, `--resume`, `fork_session`, **Explore** subagent for codebase search (no Edit or Write tools, but it still has Bash and MCP tools)
- **CI:** `claude -p` (non-interactive), `--output-format json`, `--json-schema '<schema JSON>'` for structured output, `--allowedTools`, `--max-turns`. Cut false positives with explicit review criteria in CLAUDE.md and categories of what to report and skip ("only report high-confidence findings" doesn't improve precision)
- v1.2 adds: **enforced configuration** (permission rules and hooks, with managed settings on top; CLAUDE.md is only guidance), run limits and prompt flags for pipeline runs

## D4 — Prompt engineering & structured output (20%)
- Current docs: use **JSON outputs** (`output_config.format`) or **strict tool use** (`strict: true`); forced `tool_choice` returns 400 on Fable 5.1/5.2, Mythos 5.1/5.2, Opus 5.5/5.6 and Sonnet 5.5/5.6. The exam guide's pattern, still valid on Fable 5, Mythos 5, Haiku 5.5 and older models:
- Structured output: define a **tool with a JSON `input_schema`** and force it with `tool_choice`:
  - `auto` → model may answer in text
  - `any` → must call some tool
  - `{"type":"tool","name":"extract"}` → must call this tool
- Make fields **optional or nullable** so the model doesn't invent values; use `enum` for fixed categories; include an "other"/"unclear" option
- **Few-shot examples** for ambiguous or edge cases (format and judgment calls)
- **Validate** output against the schema; on failure, retry with the validation error fed back
- Clear, specific instructions with explicit criteria; XML tags to separate data from instructions
- **Message Batches API** for large non-urgent extraction: 50% cheaper, most batches finish within 1 h (unfinished requests expire after 24 h), match by **`custom_id`**; not for real-time or interactive flows

## D5 — Context management & reliability (15%)
- Long conversations: summarize or compact; **sliding windows**; keep key facts (case ID, decisions) in a persistent structured summary; trim tool outputs to what's needed
- Tool definitions also consume context: keep them lean, load on demand
- Subagents isolate context: delegate verbose exploration and return a concise summary
- Reliability: retries with backoff for 429/529, idempotent tools (no double refunds), validation loops, timeouts, graceful escalation
- Information provenance: keep source references through multi-agent hand-offs so the final report can cite them

## Official courses
Claude Code in Action · Building with the Claude API · Introduction to Model Context Protocol (Claude Academy)

## Hands-on (exam tests exact details)
`stop_reason`-driven loop · CLAUDE.md at three levels + `/memory` or `/context all` · SKILL.md with `context: fork` and `allowed-tools` · blocking hook · headless `-p --output-format json --json-schema '<schema JSON>'` · `tool_choice` auto/any/named (force on a model that still accepts it, such as Haiku 5.5) · a batch matched by `custom_id`

Checked against public documentation on 29 December 2026. Sources are listed in Notes.md and ../00-Platform-Reference.md.
