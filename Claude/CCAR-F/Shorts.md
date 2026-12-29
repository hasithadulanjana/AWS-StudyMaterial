# CCAR-F — Claude Certified Architect – Foundations: Shorts

**For:** builders of production agent systems with the Claude Agent SDK, Claude API, Claude Code and MCP.
**Format:** **60 Q** · 120 min · pass 720 · $125 · guide v1.2 (Dec 2026) · multiple choice only · 5 domains
**Scenario format:** the guide publishes **6 scenarios**; your exam uses **4 at random** (~15 Q each). Prepare all six.

| # | Domain | Weight |
|---|---|---|
| 1 | Agentic Architecture & Orchestration | **27%** |
| 2 | Tool Design & MCP Integration | 18% |
| 3 | Claude Code Configuration & Workflows | 20% |
| 4 | Prompt Engineering & Structured Output | 20% |
| 5 | Context Management & Reliability | 15% |

**The 6 scenarios**
1. **Customer support agent:** Agent SDK + MCP tools (`get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`); 80% first-contact resolution target; when to escalate
2. **Code generation with Claude Code:** custom slash commands, CLAUDE.md, plan mode vs direct execution
3. **Multi-agent research system:** lead agent delegates to search, analysis, summary and report subagents
4. **Developer productivity:** exploring unfamiliar code with built-in tools (Read, Write, Edit, Bash, Grep, Glob) + MCP
5. **Claude Code in CI/CD:** automated review, test generation, PR comments, cutting false positives
6. **Structured data extraction:** JSON schemas, edge cases, handing results to downstream systems

---

## D1 — Agentic architecture & orchestration (27%)
- Agent loop runs on **`stop_reason`**: `tool_use` → run tools → return `tool_result` → loop; `end_turn` → done. Never infer "done" from the reply text
- **Subagents don't see the lead agent's history.** Pass everything they need in the task prompt
- Spawn subagents with the **Task** tool; `"Task"` must be in `allowedTools` (exam guide term; current Claude Code calls it the **Agent** tool)
- Emit **several Task calls in one response** to run subagents in parallel
- **Hooks vs prompt instructions:** a hook **guarantees** behavior (e.g., `PreToolUse` blocks a refund above a limit; `PostToolUse` normalizes or logs results); a prompt only makes it likely. Required compliance → hook
- Escalate to a human on policy exceptions, low confidence, customer request, or repeated failure, with a structured handoff summary
- Lead agent: decompose → delegate with clear scope and output format → synthesize → verify coverage. Avoid overlapping subagent tasks

## D2 — Tool design & MCP (18%)
- **Descriptions are how Claude picks tools:** purpose, when to use and when not to, parameters with formats, return shape. Ambiguous or overlapping tools → wrong tool choice
- Give each agent **only the tools it needs** (fewer tools = better selection); split tools across specialized agents
- Errors: return `isError: true` with an actionable message (retryable? what to change?) so the agent can recover
- MCP: servers expose **tools**, **resources** and prompts; configure project servers in **`.mcp.json`** (checked in), with **environment variables** for secrets (`${API_KEY}`), never hard-coded
- Prefer existing community or official MCP servers before building your own

## D3 — Claude Code configuration & workflows (20%)
- **CLAUDE.md order:** user (`~/.claude/CLAUDE.md`) → project (`./CLAUDE.md`) → folder-level CLAUDE.md (loaded when working there); `@import` other files; check with **`/memory`**
- **`.claude/rules/`** with path patterns for file-type-specific rules
- **`.claude/commands/`**: custom slash commands (project, shared via git) vs `~/.claude/commands/` (personal). Commands are now merged into skills; both formats work
- **`.claude/skills/<name>/SKILL.md`** frontmatter: `name`, `description`, **`allowed-tools`**, **`context: fork`** (run in a separate context so it doesn't flood the main one)
- **Plan mode** for big or unfamiliar changes (explore and plan read-only, then execute); direct execution for small, clear edits
- Context tools: `/compact`, `/clear`, `--resume`, `fork_session`, **Explore** subagent for read-only codebase search
- **CI:** `claude -p` (non-interactive), `--output-format json`, `--json-schema` for structured output, `--allowedTools`, `--max-turns`. Reduce false positives with explicit review criteria in CLAUDE.md and by asking only for high-confidence findings
- v1.2 adds: **enforced configuration** (managed settings), run limits and prompt flags for pipeline runs

## D4 — Prompt engineering & structured output (20%)
- Current docs: use **JSON outputs** (`output_config.format`) or **strict tool use** (`strict: true`); forced `tool_choice` returns 400 on the newest models (Fable 5.x, Opus/Sonnet 5.5–5.6). The exam guide's pattern, still valid on older models:
- Structured output: define a **tool with a JSON `input_schema`** and force it with `tool_choice`:
  - `auto` → model may answer in text
  - `any` → must call some tool
  - `{"type":"tool","name":"extract"}` → must call this tool
- Make fields **optional or nullable** so the model doesn't invent values; use `enum` for fixed categories; include an "other"/"unclear" option
- **Few-shot examples** for ambiguous or edge cases (format and judgment calls)
- **Validate** output against the schema; on failure, retry with the validation error fed back
- Clear, specific instructions with explicit criteria; XML tags to separate data from instructions
- **Message Batches API** for large non-urgent extraction: ~50% cheaper, results within 24 h, match by **`custom_id`**; not for real-time or interactive flows

## D5 — Context management & reliability (15%)
- Long conversations: summarize or compact; **sliding windows**; keep key facts (case ID, decisions) in a persistent structured summary; trim tool outputs to what's needed
- Tool definitions also consume context: keep them lean, load on demand
- Subagents isolate context: delegate verbose exploration and return a concise summary
- Reliability: retries with backoff for 429/529, idempotent tools (no double refunds), validation loops, timeouts, graceful escalation
- Information provenance: keep source references through multi-agent hand-offs so the final report can cite them

## Official courses
Claude Code in Action · Building with the Claude API · Introduction to Model Context Protocol (Claude Academy)

## Hands-on (exam tests exact details)
`stop_reason`-driven loop · CLAUDE.md at three levels + `/memory` · SKILL.md with `context: fork` and `allowed-tools` · blocking hook · headless `-p --output-format json --json-schema` · `tool_choice` auto/any/named · a batch matched by `custom_id`
