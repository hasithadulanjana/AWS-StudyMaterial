# CCAR-F — Claude Certified Architect – Foundations: Detailed Notes

Exam guide v1.2 (December 2026; code CCAR-F, often called CCA-F) · **60 questions, multiple choice only** · 120 min · pass 720/1000 · $125 · 5 domains.
Source note: the v1.2 domains, weights and changes were transcribed from the official guide by a community study site (preporato on GitHub), not read from the v1.2 guide itself. They match an older official guide (labelled version 0.1) that was read directly. Format, scoring and fee come from the official certification FAQ.
Verified technical facts: [../00-Platform-Reference.md](../00-Platform-Reference.md). Quick version: [Shorts.md](Shorts.md).

## Format: scenario-based
The guide publishes **six scenarios**. Each exam draws **four at random** (60 questions, so about 15 per scenario on average). You can't know which four, so prepare all six. Questions test implementation-level knowledge and judgment about the Agent SDK, Claude Code, MCP and the Claude API.

| # | Domain | Weight | ≈ Qs |
|---|---|---|---|
| 1 | Agentic Architecture & Orchestration | 27% | 16 |
| 2 | Tool Design & MCP Integration | 18% | 11 |
| 3 | Claude Code Configuration & Workflows | 20% | 12 |
| 4 | Prompt Engineering & Structured Output | 20% | 12 |
| 5 | Context Management & Reliability | 15% | 9 |

**v1.2 changes:** same length, domains and weights; multiple choice only; new material on **enforced configuration**, **run limits and prompt flags for pipeline runs**, and **sliding windows and tool definitions** in context management.

> **Terminology warning.** The guide's appendix uses the **Task** tool to spawn subagents (with "Task" in `allowedTools`). In current Claude Code the same tool is called the **Agent** tool. The guide also describes structured output through `tool_choice` forcing, which the newest models (Opus 5.5/5.6, Sonnet 5.5/5.6, Fable 5.1/5.2) reject (Haiku 5.5 and older models still accept it); current docs recommend **structured outputs** or **strict tool use**. Answer questions in the guide's terms, but know the current behavior.

---

## The six scenarios — what each tests

### S1 Customer support resolution agent
- Agent SDK agent with MCP tools: `get_customer`, `lookup_order`, `process_refund`, `escalate_to_human`; goal 80% first-contact resolution.
- Tests: tool descriptions that prevent wrong calls (e.g., verify identity with `get_customer` before `process_refund`); **hooks** enforcing business rules (block refunds above a limit, require verification); **when to escalate** (policy exceptions or gaps, customer asks for a human, no meaningful progress such as repeated failures, high-value or sensitive cases; not sentiment or self-reported confidence, which the guide calls unreliable); structured handoff summaries for the human (customer ID, issue, steps taken, what's needed).
- Trap: "add a line to the system prompt telling it never to refund over $500" — a hook is the guaranteed control.

### S2 Code generation with Claude Code
- Custom slash commands (now skills), CLAUDE.md conventions, **plan mode vs direct execution**.
- Plan mode for multi-file, architectural or unfamiliar changes; direct execution for small, well-specified edits.
- Team standards go in project `CLAUDE.md` (committed); personal preferences in user CLAUDE.md or `CLAUDE.local.md`.

### S3 Multi-agent research system
- Lead (coordinator) agent delegates to subagents: web search, document analysis, summarization, report writing.
- Tests: subagents **don't inherit** the lead's conversation (in current Claude Code only a fork copies it) — pass the full brief; run independent subagents **in parallel** (multiple Task/Agent calls in one response); avoid duplicated work with distinct scopes; preserve **source provenance** through handoffs so the report can cite; the lead verifies coverage before finalizing.

### S4 Developer productivity
- Exploring unfamiliar codebases with built-in tools: **Read, Write, Edit, Bash, Grep, Glob**, plus MCP servers. (That is the guide's list. Current Claude Code on macOS, Linux and WSL leaves Grep and Glob out of the default tool set and searches through Bash.)
- Tests: Grep/Glob to locate before Read; **Explore subagent** for read-only search that keeps the main context clean; when to add an MCP server (internal docs, issue tracker) vs use Bash.

### S5 Claude Code for CI/CD
- Automated code review, test generation, PR comments, reducing false positives.
- Tests: headless `claude -p`, `--output-format json`, `--json-schema` for machine-readable results, `--allowedTools` / `--permission-mode dontAsk`, `--max-turns` / budget **run limits**, review criteria in CLAUDE.md, **explicit categories** of what to report and what to skip (the guide says "only report high-confidence findings" doesn't improve precision), enforced configuration (deny rules and hooks rather than CLAUDE.md guidance) in pipelines.

### S6 Structured data extraction
- JSON schemas, edge cases, passing data downstream.
- Tests: schema design (required vs optional/nullable, enums with "other"/"unknown"), validation and retry with the error message, few-shot examples for ambiguous documents, **Message Batches API** for large non-urgent volumes (50% off, results matched by `custom_id`), never inventing values for missing fields.

---

## Domain 1 — Agentic Architecture & Orchestration (27%)

**Agent loop and `stop_reason`**
- Loop until `stop_reason` is `end_turn` (or a limit); on `tool_use`, execute tools and return results; on `max_tokens`, handle truncation; on `pause_turn`, send back to continue.
- Anti-pattern: checking reply text for "done" or "FINAL ANSWER".

**Coordinator / subagent patterns**
- Hub-and-spoke: lead agent plans, delegates, aggregates. Subagents have isolated context (good for verbose work; bad if you forget to pass context).
- Spawn with Task/Agent tool; the guide says the tool must be in `allowedTools` (in the current SDK, `allowedTools` pre-approves tools rather than limiting them); define subagents with description, prompt, tools and model.
- **Parallel**: emit several subagent calls in a single response.
- Give each subagent: objective, scope boundaries, inputs, output format, sources to use.
- Use cheaper models (Haiku/Sonnet) or `low` effort for simple subagents.

**Hooks vs instructions**
- PreToolUse hook: inspect tool name + input, **block** (exit 2 / `permissionDecision: "deny"`) or modify. Examples: block `process_refund` over limit, block `rm -rf`, require `get_customer` call earlier in the session.
- PostToolUse hook: normalize, redact PII, log, add context.
- Stop hook: enforce completion checks before the agent ends.
- Rule: **compliance requirement → hook**; style guidance → prompt.

**Escalation design**
- Escalate on explicit request, policy exceptions or gaps, no meaningful progress (e.g., repeated tool failures), high-risk actions. For ambiguous identity (several matches), ask for another identifier first. Sentiment and self-reported confidence are unreliable triggers.
- Don't escalate everything (kills the 80% target); don't make the agent guess past policy.
- Handoff payload: structured summary so the human doesn't restart the conversation.

**Workflows vs agents** (from "Building effective agents"): chaining, routing, parallelization, orchestrator–workers, evaluator–optimizer; prefer the simplest that works.

---

## Domain 2 — Tool Design & MCP Integration (18%)

- **Tool descriptions are the primary lever** for correct tool selection: purpose, when to use and not use, parameter formats (e.g., "order ID like ORD-12345"), return shape, side effects.
- Overlapping tools (e.g., `search_orders` and `find_order`) → misrouting. Merge or differentiate.
- **Distribute tools across agents**: each specialized agent gets only its tools; too many tools degrades selection.
- **Error handling**: `isError: true` (MCP) / `is_error: true` (API) with a message saying whether to retry and what to change. Distinguish transient (retry), validation (fix input) and permission (escalate) errors.
- **MCP config**: project `.mcp.json` committed for the team; user scope for personal servers; **`${ENV_VAR}`** expansion for tokens; never commit secrets.
- MCP primitives: tools (actions), resources (read data, e.g., docs or schemas), prompts (templates).
- Transports: stdio (local), Streamable HTTP (remote, OAuth).
- Prefer an existing official/community MCP server before writing your own; write one when the capability must be shared across clients.

---

## Domain 3 — Claude Code Configuration & Workflows (20%)

**CLAUDE.md hierarchy**
- User `~/.claude/CLAUDE.md` (personal, all projects) → project `./CLAUDE.md` or `.claude/CLAUDE.md` (team, committed) → `CLAUDE.local.md` (personal; add it to `.gitignore` yourself). Files in the directories above the working directory load at launch; subdirectory CLAUDE.md files load on demand when Claude works there. Managed policy CLAUDE.md for the org.
- `@path/to/file` imports; **`.claude/rules/*.md`** with path patterns (e.g., rules for `**/*.test.ts` only).
- `/memory` to see and edit memory files (current docs use `/context all` to list which ones loaded); `/init` to generate a starter CLAUDE.md.

**Commands and skills**
- Project commands `.claude/commands/` and personal `~/.claude/commands/` (still work; now part of skills).
- Skills `.claude/skills/<name>/SKILL.md` with frontmatter: `description` (when to use), **`allowed-tools`** (pre-approved tools while active; the guide describes it as restricting tools, while current docs use `disallowed-tools` to take tools away), **`context: fork`** (runs in a separate subagent context so it doesn't flood the main one), `disable-model-invocation` (manual only), `argument-hint`.

**Plan mode vs direct execution**; Explore subagent; `/compact`; `--resume`; `fork_session` (branch a session).

**Enforced configuration (v1.2)**: permission rules in settings (checked deny, then ask, then allow; deny holds in every mode) and hooks are enforced by Claude Code, while CLAUDE.md is only guidance. Managed settings sit on top and users can't override them; use them for org-wide denies, MCP allowlists and model restrictions.

**CI flags**: `-p`, `--output-format json|stream-json`, `--json-schema`, `--allowedTools`, `--disallowedTools`, `--permission-mode`, `--max-turns`, `--max-budget-usd`, `--system-prompt` (replace), `--append-system-prompt` (extend), `--bare`.

---

## Domain 4 — Prompt Engineering & Structured Output (20%)

- Explicit criteria beat vague instructions ("flag only bugs that cause incorrect behavior; ignore style" reduces false positives).
- **Few-shot examples** for ambiguous cases, showing the reasoning for borderline items.
- XML tags to separate instructions from data.
- **Structured output options:**
  - Guide-era: a tool with `input_schema`, forced with `tool_choice` `any` or named tool (still valid on older models).
  - Current: **JSON outputs** (`output_config.format`) or **strict tool use** (`strict: true`). Forced tool choice returns 400 on the newest models.
- `tool_choice` semantics (for the exam): `auto` = may answer in text; `any` = must call some tool; `tool` = must call the named tool; `none` = no tools.
- Schema design: optional/nullable fields for data that may be missing (prevents hallucinated values), enums for categories, "other" + free-text field, required only when always present.
- **Validation-retry loop**: validate, send back the specific error, retry a bounded number of times.
- **Batches API**: large offline extraction; 50% cheaper; results within 24h; `custom_id`; not for latency-sensitive paths.

---

## Domain 5 — Context Management & Reliability (15%)

- Long conversations: **sliding window** of recent turns + a persistent structured summary of key facts (case ID, customer, decisions); compaction; context editing to clear old tool results.
- **Tool definitions consume context**: keep them concise; load tools on demand (tool search, skills).
- Subagents for verbose exploration, returning short summaries.
- Trim tool outputs to the fields needed.
- Reliability: retries with backoff for 429/529; idempotent tools (avoid double refunds); validation loops; timeouts; graceful degradation and escalation; preserve provenance across agent boundaries.
- Information loss across handoffs: pass structured state, not just prose.

---

## Ruled-out topics
The guide's appendix lists topics that are **out of scope**. Read it before studying so you don't waste time (it typically excludes model training/fine-tuning internals and deep infrastructure details).

## Official prep
Claude Academy (free): **Claude Code in Action**, **Building with the Claude API**, **Introduction to Model Context Protocol**. Plus the exam guide's sample questions.

## Hands-on checklist
1. Agent loop driven by `stop_reason` with two tools and `is_error` handling
2. Coordinator with two parallel subagents; pass context explicitly
3. CLAUDE.md at user, project and subfolder level; `.claude/rules/` scoped rule; check with `/memory` or `/context all`
4. Skill with `context: fork` and `allowed-tools`
5. PreToolUse hook that blocks a destructive command; watch it fire
6. `claude -p ... --output-format json --json-schema "$(cat schema.json)" --permission-mode dontAsk --max-turns 5` (the docs show `--json-schema` taking the schema JSON itself)
7. Extraction with JSON outputs + validation retry; same job through the Batches API
8. `.mcp.json` with an env-var token

## Sources
Checked against public documentation on 29 December 2026.
- Certification FAQ (60 questions, multiple choice, fee): https://anthropic-partners.skilljar.com/page/faq-certifications
- Official CCAR-F exam guide, older version labelled 0.1 (scenarios, task statements, Task tool, escalation triggers): https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/8lsy243ftffjjy1cx9lm3o2bw/public/1773274827/Claude+Certified+Architect+%E2%80%93+Foundations+Certification+Exam+Guide.pdf
- Define tools (forced tool use by model, tool_choice): https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
- Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Message Batches: https://platform.claude.com/docs/en/build-with-claude/batch-processing
- Agent SDK subagents (Agent/Task tool, allowedTools, forks): https://code.claude.com/docs/en/agent-sdk/subagents
- Claude Code tools reference (Grep and Glob defaults): https://code.claude.com/docs/en/tools-reference
- Claude Code subagents (Explore): https://code.claude.com/docs/en/sub-agents
- Claude Code memory (CLAUDE.md, rules, imports): https://code.claude.com/docs/en/memory
- Claude Code commands (/memory, /context, /init): https://code.claude.com/docs/en/commands
- Claude Code skills (frontmatter, commands merged): https://code.claude.com/docs/en/skills
- Claude Code permissions (rule order, enforcement): https://code.claude.com/docs/en/permissions
- Claude Code hooks (exit code 2): https://code.claude.com/docs/en/hooks
- Claude Code CLI reference: https://code.claude.com/docs/en/cli-reference
- Claude Code headless mode (--json-schema): https://code.claude.com/docs/en/headless
- Claude Code MCP (scopes, env expansion): https://code.claude.com/docs/en/mcp
- MCP server primitives: https://modelcontextprotocol.io/specification/latest/server
- Building effective agents: https://www.anthropic.com/engineering/building-effective-agents
- Claude Academy courses: https://academy.claude.com/courses
- Community transcription of the v1.2 guide (preporato on GitHub): https://github.com/preporato/claude-certification-guide
