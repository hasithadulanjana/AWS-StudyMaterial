# CCDV-F — Claude Certified Developer – Foundations: Detailed Notes

Exam guide v1.1 (effective 7 December 2026) · 70 questions (60 scored) · 120 min · pass 720/1000 · $125 · 8 domains, 24 skills.
Source note: the domains, weights, skill names and other v1.1 guide details (audience, question style) were transcribed from the official guide by community study sites (claude.termidy.com, preporato on GitHub), not read from the guide itself. Format, scoring and fee come from the official certification FAQ.
Technical facts are verified in [../00-Platform-Reference.md](../00-Platform-Reference.md). Quick version: [Shorts.md](Shorts.md).

## Who the exam is for
Engineers who build applications, agents and workflows on the Claude Developer Platform (Messages API, Claude Agent SDK, Claude Managed Agents), with Claude Code (CLI, desktop, IDE, web) and MCP. The guide assumes 1–5 years of software engineering, 6+ months of hands-on Claude work, Python or TypeScript, REST/JSON, Git and CI/CD, and enterprise environments with restrictive IT policies.

## Question style
Each question is a short scenario, often with a trace, configuration, usage report or failing code. The right answer **removes the cause**; distractors hide the symptom (retry harder, bigger model, longer prompt, "ask the model to be careful").

| # | Domain | Weight | ≈ scored Qs |
|---|---|---|---|
| 1 | Agents and Workflows | 17% | 10 |
| 2 | Applications and Integration | 20% | 12 |
| 3 | Claude Code | 8% | 5 |
| 4 | Eval, Testing, and Debugging | 10% | 6 |
| 5 | Model Selection and Optimization | 12% | 7 |
| 6 | Prompt and Context Engineering | 15% | 9 |
| 7 | Security and Safety | 8% | 5 |
| 8 | Tools and MCP | 10% | 6 |

---

## Domain 1 — Agents and Workflows (17%)

### Skill 1.1 Architecture and runtime selection
**Decide between a single call, a workflow and an agent**, and where the agent runs.

| Requirement | Choice |
|---|---|
| One well-defined transformation (classify, extract, summarize) | **Single call** (augmented with retrieval/tools if needed) |
| Known steps in a known order | **Workflow** (code controls the path) |
| Steps depend on what is discovered; open-ended | **Agent** (model controls the loop) |
| Need predictability, auditability, low cost | Prefer workflow |
| Need flexibility over many unknown paths | Agent, with guardrails and limits |

Workflow patterns:
- **Prompt chaining:** fixed sequence, each call uses the previous output; add programmatic **gates** between steps.
- **Routing:** classify input, send to a specialized prompt or model (e.g., cheap model for FAQs, strong model for complex cases).
- **Parallelization:** *sectioning* (independent subtasks at once) or *voting* (same task several times, aggregate for reliability).
- **Orchestrator–workers:** a lead model splits work dynamically and synthesizes worker results.
- **Evaluator–optimizer:** one call generates, another critiques against criteria, loop until it passes.

**Runtime selection:**
| Option | When |
|---|---|
| Messages API + your own loop | Full control, custom tools, simple agents |
| **Claude Agent SDK** in your infrastructure | You want Claude Code's harness (tools, hooks, subagents, permissions, MCP) inside your app or CI |
| **Claude Managed Agents** | Long-running or asynchronous tasks, you don't want to operate sandboxes; cloud or self-hosted sandbox environments; scheduled runs. Note: stateful, not ZDR-eligible (except self-hosted Managed Agents) |

### Skill 1.2 Agent SDK construction and hooks
- Agent loop: send messages → if `stop_reason == "tool_use"`, run each requested tool, append the assistant message and a user message with all `tool_result` blocks → call again → stop on `end_turn` (or limits).
- **Drive the loop from `stop_reason`**, never from text like "I'm done".
- Handle `pause_turn` (send back to continue) and `max_tokens` (raise or continue).
- Set limits: max turns, budget, timeouts.
- **Hooks make required behavior deterministic.** Use them for things that must happen every time: validate tool inputs (PreToolUse), block destructive commands, log or redact tool outputs (PostToolUse), enforce checks before stopping (Stop).
- SDK options to know: allowed/disallowed tools, permission mode, `canUseTool` callback, subagent definitions, MCP servers, system prompt, setting sources.

### Skill 1.3 Agent pattern diagnosis
Read the trace and name the failure:

| Symptom | Likely cause | Fix |
|---|---|---|
| Agent calls the same tool repeatedly with the same input | Tool error message isn't actionable, or result is ambiguous | Return `is_error: true` with what to change; improve the result format |
| Agent picks the wrong tool | Overlapping or vague tool descriptions | Make descriptions distinct; say when *not* to use each |
| Agent stops early mid-task | `max_tokens` too low or turn limit | Raise limits; check `stop_reason` |
| Subagent produces irrelevant work | Didn't get needed context (subagents other than forks don't see parent history) | Pass full task context and output format |
| Agent "says" it did something it didn't | Loop trusting text instead of tool results | Verify via tool results; add verification step |
| Endless loop | No exit criteria | Turn/budget limits, explicit success criteria |
| Costs explode | Large tool outputs re-sent every turn | Trim outputs, context editing, caching |

---

## Domain 2 — Applications and Integration (20%, largest)

### Skill 2.1 Messages API mechanics
- Required: `model`, `max_tokens`, `messages`. Messages alternate user/assistant; `system` is a top-level field (supported models also accept a mid-conversation `"role": "system"` message).
- Content blocks: `text`, `image`, `document` (PDF, with citations), `tool_use`, `tool_result`, `thinking`.
- **Prefill is rejected on Claude 4.6+**; get formatting from structured outputs or instructions.
- `max_tokens` is a hard cap on thinking + response. Set it high for `high`/`xhigh` effort.
- `usage` fields: `input_tokens`, `output_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`.
- Stop reasons (know all): `end_turn`, `max_tokens`, `stop_sequence`, `tool_use`, `pause_turn`, `refusal`, `model_context_window_exceeded`, `server_timeout` (beta Resumable Messages only), `schema_enforcement_failed` (models later than Claude 5.5).

### Skill 2.2 Application boundary and surface behavior
- Where Claude sits in the app: backend service calling the API; the client never holds the API key.
- **Surface differences:** Claude API vs Claude Platform on AWS vs Amazon Bedrock vs Claude Models on Google Cloud vs Microsoft Foundry — model IDs can differ (Bedrock uses IDs like `global.anthropic.claude-opus-5-6`; the other surfaces use Claude API IDs), feature and beta availability differ, lifecycles can differ (Bedrock and the Google-managed Google Cloud option set their own dates), auth differs (IAM vs API key). Code that works on the Claude API can fail on another surface if it uses a beta feature that surface lacks.
- Claude Code surfaces (CLI, desktop, IDE, web, mobile) share settings concepts but differ in what's available (e.g., cloud sessions ignore some settings).

### Skill 2.3 Configuration and SDLC integration
- **Pin model IDs** in config; current IDs are pinned snapshots. Upgrade deliberately with evals.
- **Version prompts** like code (in the repo, reviewed, tested).
- Per-environment config (dev/staging/prod): model, effort, limits, keys (workspace per environment), feature flags.
- CI: lint, unit tests with mocked API, **eval suite** on prompt/model changes, deploy gates.
- Plugins and dependencies: pin plugin versions; know how a change in a shared plugin or prompt affects every environment.

### Skill 2.4 Integration resilience
- **Streaming:** handle `message_start` → `content_block_start/delta/stop` → `message_delta` (final `stop_reason`, usage) → `message_stop`. Handle `error` events mid-stream (e.g., overloaded) and partial output.
- **Error classes:** retry 429/500/504/529 with **exponential backoff + jitter**, honor `retry-after` and `x-should-retry`; do **not** retry 400/401/403/404/413; note that a spend-cap 429 has no `retry-after` and keeps failing until access resumes.
- Use idempotent operations around tool side effects so retries don't double-execute.
- **Files API** for large or repeated documents: upload once, reference by `file_id`; avoids re-sending base64 on every call and hitting 413.
- Timeouts: stream long responses; Resumable Messages (beta) for very long requests.

---

## Domain 3 — Claude Code (8%)

### Skill 3.1 Operating Claude Code
- Sessions, `/clear`, `/compact`, `--continue`, `--resume`, `/context` to see what's using context.
- **Permission modes:** `default` (labelled Manual in the UI), `acceptEdits`, `plan`, `auto`, `dontAsk` (CI: deny anything not pre-approved), `bypassPermissions` (containers only). Deny rules always win.
- **Plan mode** for large/unfamiliar changes: Claude explores and proposes a plan for approval; file edits wait for your approval (shell commands used to explore can still run).
- Headless: `claude -p`, `--output-format json|stream-json`, `--json-schema`, `--allowedTools`, `--permission-mode dontAsk`, `--max-turns`, `--max-budget-usd`.
- Enterprise IT: proxies/LLM gateways, cloud provider auth (Bedrock, Google Cloud), managed settings.

### Skill 3.2 Customization and extension
- **CLAUDE.md** levels: managed → user `~/.claude/CLAUDE.md` → project `./CLAUDE.md` → local `CLAUDE.local.md`; `.claude/rules/` with path scoping; `@imports`. It's context, not enforcement.
- **Settings precedence:** managed → `--settings` → `.claude/settings.local.json` → `.claude/settings.json` → `~/.claude/settings.json`; most lists merge.
- **Skills** (`.claude/skills/<name>/SKILL.md`): custom commands are now skills; `description` drives auto-invocation; `allowed-tools`, `context: fork`, `disable-model-invocation`.
- **Subagents** (`.claude/agents/*.md`): own context, tools, model.
- **Hooks** (PreToolUse exit 2 blocks).
- **MCP** (`.mcp.json`) and **plugins** (bundle everything; marketplaces).

---

## Domain 4 — Eval, Testing, and Debugging (10%)

### Skill 4.1 Evaluation design
1. Define success criteria per task (accuracy, format validity, groundedness, tone, latency, cost).
2. Build a **golden set** from real inputs: typical cases, edge cases, adversarial cases, known past failures.
3. Choose graders: **code** (exact match, schema validation, regex, unit tests — best when possible) → **LLM-as-judge** with a specific rubric → **human** review for subjective or high-stakes items.
4. **Calibrate the LLM judge against human labels** before trusting it (agreement rate); fix bias (position, verbosity).
5. Run the suite in CI on every prompt, model or tool change (**regression eval**). Track scores over time.
6. Outputs are non-deterministic: run several trials per case for important comparisons.

### Skill 4.2 Failure-mode diagnosis
- Separate the layer: **input/context** (missing or wrong retrieved docs) · **prompt** (ambiguous instruction) · **tool** (bad description, bad output) · **model** (capability limit) · **integration** (truncation, parsing, retries).
- Find defects in failing integration code: not checking `stop_reason`, dropping `tool_result` blocks, sending tool results in separate messages, not handling `max_tokens` truncation, parsing JSON without validation, retrying 400s.
- Revise the prompt against the failing eval case, then **re-run the whole suite** to catch regressions elsewhere.

---

## Domain 5 — Model Selection and Optimization (12%)

### Skill 5.1 Generation mechanics and model options
- **Adaptive thinking** + **effort** (`low`/`medium`/`high`/`xhigh`/`max`) control reasoning depth, cost and latency. Manual `budget_tokens` thinking is gone on 4.7+.
- `max_tokens` caps output (incl. thinking); `stop_sequences`; `temperature`/`top_p`/`top_k` return 400 in API version `2026-10-21` (with `2023-06-01`, 4.7+ models allow only fixed values).
- Context window 1M on current models; long context costs tokens and latency.

### Skill 5.2 Model tier selection and release planning
- Start with **Opus 5.6** (Anthropic's recommended default), step up to **Fable 5.2** for the hardest long-horizon work, down to **Sonnet 5.6** or **Haiku 5.5** where evals show quality holds (high-volume, latency-sensitive, subagents, routing).
- Choose the **cheapest tier that passes evals** for each step; mix tiers (Haiku router + Opus worker).
- Release planning: watch deprecation dates, run evals on the new model, migrate prompts (newer models may follow instructions more literally), canary, keep a rollback.

### Skill 5.3 Cost diagnosis and optimization
Read a usage report and find where spend goes:

| Finding | Fix |
|---|---|
| Same long system prompt/tools every call, `cache_read_input_tokens` = 0 | Add or **move cache breakpoint** to the end of the stable prefix |
| Breakpoint on a block containing a timestamp | Move it to the last unchanging block |
| Cache writes but no reads on parallel requests | Wait for the first response before sending the rest |
| Huge tool outputs re-sent each turn | Trim results, context editing (clear old tool results) |
| Non-urgent bulk jobs on real-time API | **Batches API** (50% off) |
| Output much longer than needed | Lower effort, tighter instructions, lower `max_tokens` |
| Expensive model for simple classification | Route to Haiku/Sonnet |

**Caching mechanics:** up to 4 breakpoints, order tools → system → messages, 5-min (1.25× write) or 1-hour (2× write) TTL, reads 0.1× base input on most models (0.05× on Opus/Sonnet 5.5–5.6, 0.025× on Fable 5.1–5.2), 20-block lookback, model-specific minimum length (512 tokens on current models), "layered and rolling" breakpoints (one on stable tools/system, one rolling at the end of the conversation).

---

## Domain 6 — Prompt and Context Engineering (15%)

### Skill 6.1 Context management for long-running sessions
- Symptoms of context overload: forgetting earlier instructions, slower and more expensive turns, `model_context_window_exceeded`.
- Tools: **compaction** (server-side summarization), **context editing** (clear old tool results / thinking), **memory tool** (durable facts outside the window), subagents (isolate verbose exploration), summaries with key decisions and IDs.

### Skill 6.2 Prompt revision
- Be clear and direct; explain **why** (context and motivation improve compliance); specify audience, format, length and constraints.
- Separate sections with **XML tags** (`<instructions>`, `<document>`, `<example>`).
- **Examples** (few-shot) for format and judgment calls; make them diverse.
- Put long documents **before** the question.
- Newer models follow instructions precisely: say exactly what you want (e.g., "make the changes" rather than "can you suggest changes"); remove aggressive ALL-CAPS emphasis written for older models.
- Revise against a failing eval case, not by intuition.

### Skill 6.3 Structured output and defensive parsing
- **JSON outputs** (`output_config.format` with `json_schema`) or **strict tool use** (`strict: true`).
- Prefill and forced `tool_choice` are not options on the newest models.
- Still **validate** (schema + business rules), handle `max_tokens` truncation (incomplete JSON), `refusal` and `schema_enforcement_failed`; use optional/nullable fields and enums with an "unknown" value.

### Skill 6.4 Grounding and source citation
- Supply sources in the prompt (documents, retrieved chunks) and instruct: answer **only** from them; cite; say "not found" when they don't contain the answer.
- Use the **Citations** feature for verifiable source spans.
- Retrieval quality first: if the right chunk isn't retrieved, prompting can't fix it.

---

## Domain 7 — Security and Safety (8%)

### Skill 7.1 Prompt injection and jailbreak defense
- Injection sources: user input, uploaded files, web pages, retrieved docs, tool results, MCP responses, third-party skills.
- Defenses: treat external content as **data** (tag it, tell the model it's untrusted), **least-privilege tools**, **deterministic checks** in code/hooks, human approval for sensitive actions, output filtering, block exfiltration (no arbitrary URL fetching with secrets), monitor and red-team.
- A stronger system prompt alone is **not** a control.

### Skill 7.2 Deterministic guardrails and least privilege
- Give each agent only the tools it needs; scope tools (read-only, specific paths/tables); deny rules for dangerous commands.
- **Hooks** (PreToolUse) to block destructive actions (e.g., `rm -rf`, `DROP TABLE`, refunds over a limit) regardless of what the model decides.
- Permission mode `dontAsk` in CI; `bypassPermissions` only inside an isolated container.

### Skill 7.3 API key and credential handling
- Never embed keys in client, mobile or front-end code; **proxy through your server**.
- Store keys in a secrets manager; rotate; use expiring keys.
- **Workspace-scoped keys** for apps (separate workspaces per environment with spend limits; in current docs this is a service account or personal key scoped to one workspace, and unlinked "workspace keys" are legacy); **Admin API keys** only for organization administration.
- MCP configs reference secrets via `${ENV_VAR}`, never literal values in committed files.

---

## Domain 8 — Tools and MCP (10%)

### Skill 8.1 Tool design and response shaping
- One clear purpose per tool; name and description say what it does and when to use it; parameters with types, formats, units and enums; `input_examples` for complex inputs.
- **Shape responses**: return only what the model needs (IDs, key fields), paginate, summarize large results, include actionable errors (`is_error: true`).
- Fewer, well-designed tools beat many overlapping ones; consolidate related operations.

### Skill 8.2 MCP server development and integration
- Expose **tools**, **resources**, **prompts**. Transports: **stdio** (local) and **Streamable HTTP** (remote, OAuth).
- Configure in Claude Code via `.mcp.json` (project) or `claude mcp add`; secrets through env vars; organization allowlists.
- Version tools; keep descriptions accurate; handle errors with `isError`.

### Skill 8.3 Capability mechanism selection
| Need | Mechanism |
|---|---|
| App-specific action used by one app | Client tool in your code |
| Capability reused across many clients/agents (Claude Code, Desktop, your agents) | **MCP server** |
| Packaged instructions + scripts + reference files for a recurring task | **Skill** |
| Web search, fetching URLs, sandboxed code | **Server tools** |
| Deterministic enforcement | **Hook** |
| Delegating a self-contained subtask with its own context | **Subagent** |

---

## Study plan (4 weeks)
| Week | Focus |
|---|---|
| 1 | Domain 2 + Domain 8: Messages API, streaming, errors, tools, MCP. Build a tool-using app |
| 2 | Domain 1 + Domain 7: agent loop with the Agent SDK, hooks, security |
| 3 | Domains 5 + 6: caching, effort, models, prompting, structured output, grounding |
| 4 | Domains 3 + 4: Claude Code customization, eval suite with calibrated judge; practice questions |

## Hands-on project (covers every domain)
A support assistant that: uses 2–3 custom tools with good descriptions · streams responses and handles every event · retries 429/529 with backoff and stops on 400 · caches the system prompt and tools (verify `cache_read_input_tokens`) · returns strict JSON for ticket classification · answers from a docs folder with citations and "not found" · has a 20-case golden set and an LLM judge calibrated against your labels · blocks a destructive tool call with a hook · exposes the ticket lookup as an MCP server used from Claude Code.

## Sources
Checked against public documentation on 29 December 2026.
- Certification FAQ: https://anthropic-partners.skilljar.com/page/faq-certifications
- Official CCDV-F exam guide v1.0, July 2026 (older version, used only for unchanged content): https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1783542875/Claude+Certified+Developer+%E2%80%93+Foundations+Exam+Guide.pdf
- Models overview: https://platform.claude.com/docs/en/about-claude/models/overview
- Pricing (cache multipliers): https://platform.claude.com/docs/en/about-claude/pricing
- Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Stop reasons: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons
- API errors and retries: https://platform.claude.com/docs/en/api/errors
- Working with messages (system role, prefill, sampling parameters): https://platform.claude.com/docs/en/build-with-claude/working-with-messages
- Effort: https://platform.claude.com/docs/en/build-with-claude/effort
- Define tools (forced tool use, input_examples): https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
- Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Developer API keys: https://platform.claude.com/docs/en/manage-claude/api-keys
- Managed Agents overview: https://platform.claude.com/docs/en/managed-agents/overview
- Claude Code CLI reference: https://code.claude.com/docs/en/cli-reference
- Claude Code permission modes: https://code.claude.com/docs/en/permission-modes
- Claude Code settings precedence: https://code.claude.com/docs/en/settings
- Agent SDK subagents: https://code.claude.com/docs/en/agent-sdk/subagents
- MCP transports: https://modelcontextprotocol.io/specification/latest/basic/transports
- Community transcription of the v1.1 guide (claude.termidy.com): https://claude.termidy.com/ccdv-f/
- Community study guides (preporato on GitHub): https://github.com/preporato/claude-certification-guide
