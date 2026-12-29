# CCDV-F — Claude Certified Developer – Foundations: Shorts

**For:** engineers building apps, agents and workflows on the Claude Developer Platform (Messages API, Agent SDK, Managed Agents), Claude Code and MCP.
**Format:** 70 Q (60 scored; scenario-based multiple choice) · 120 min · pass 720 · $125 · guide v1.1 (7 Dec 2026) · 8 domains, 24 skills
**Style:** you get a trace, config, usage report or failing code. Pick the fix that removes the **cause**, not the one that hides it.

| # | Domain | Weight | Skills |
|---|---|---|---|
| 1 | Agents and Workflows | 17% | Architecture and runtime selection · Agent SDK construction and hooks · Agent pattern diagnosis |
| 2 | Applications and Integration | **20%** | Messages API mechanics · App boundary and surface behavior · Config and SDLC integration · Integration resilience |
| 3 | Claude Code | 8% | Operation · Customization and extension |
| 4 | Eval, Testing, and Debugging | 10% | Evaluation design · Failure-mode diagnosis |
| 5 | Model Selection and Optimization | 12% | Generation mechanics · Model tier and release planning · Cost diagnosis |
| 6 | Prompt and Context Engineering | 15% | Long-session context · Prompt revision · Structured output and defensive parsing · Grounding and citation |
| 7 | Security and Safety | 8% | Injection and jailbreak defense · Deterministic guardrails and least privilege · API key handling |
| 8 | Tools and MCP | 10% | Tool design and response shaping · MCP server dev · Capability mechanism selection |

*Source note: domain names, weights and skill names were transcribed from the official guide by community study sites (claude.termidy.com, preporato on GitHub), not read from the guide itself.*

---

## D1 — Agents and workflows (17%)
- **Workflow** = you define the steps in code (predictable, cheaper). **Agent** = the model decides the steps in a loop (open-ended). Use the simplest one that works
- Patterns: **augmented LLM** (retrieval + tools + memory) · **prompt chaining** · **routing** · **parallelization** (sectioning / voting) · **orchestrator–workers** · **evaluator–optimizer**
- **Agent loop:** call the model → if `stop_reason == "tool_use"` run the tools and send `tool_result` blocks back → repeat until `end_turn`. Drive the loop from `stop_reason`, **never by parsing the text**
- Runtime: self-hosted harness (Agent SDK in your infrastructure) vs **managed, sandboxed runtime (Claude Managed Agents)** when you don't want to run the sandbox yourself (stateful; not ZDR-eligible unless self-hosted, not HIPAA-eligible)
- **Hooks** make required actions run every time (logging, validation, blocking). A prompt only makes them likely
- Diagnosing from a trace: looping on the same tool (bad tool error message or description), stopping early (`max_tokens`), wrong tool picked (overlapping descriptions)

## D2 — Applications and integration (20%)
- Messages API: `model`, `max_tokens`, `messages` (alternating user/assistant) are required; also `system`, `tools`, `tool_choice`, `output_config` (`effort`, `format`), `thinking`, `stop_sequences`, `stream`, `metadata`. `temperature`/`top_p`/`top_k` return 400 in API version `2026-10-21`
- **Stop reasons:** `end_turn` · `max_tokens` (truncated: raise the limit or continue) · `stop_sequence` · `tool_use` · `pause_turn` (server tool paused: send it back to continue) · `refusal` (read `stop_details`; discard partial output and show a safe message, or retry on a fallback model; don't resend it unchanged) · `model_context_window_exceeded` (treat as truncated) · `server_timeout` (beta Resumable Messages only) · `schema_enforcement_failed` (models after Claude 5.5; discard it, don't run its tool calls)
- **No prefill** on Claude 4.6+ (a prefilled last assistant message returns 400)
- **Streaming:** handle every event through `message_stop`; read the final `stop_reason` from `message_delta`; handle `error` events mid-stream
- **Errors:** 400 `invalid_request_error` → fix the request (it can also mean a spend limit you set), **don't retry** · 401/403 → key or permissions · 402 `billing_error` · 404 · 409 `conflict_error` · 413 → request too large · **429 `rate_limit_error`** → back off (respect `retry-after`; a spend-cap 429 has no `retry-after` and keeps failing until access resumes) · 500 `api_error` → retry unless `x-should-retry: false` · 504 `timeout_error` · **529 `overloaded_error`** → retry with backoff (failover to another model or Region is your own logic)
- SDKs retry connection errors, timeouts, 408, 409, 429 and 5xx **2 times** by default (`max_retries`), following `x-should-retry` and `retry-after`; configure retries and timeouts
- **Files API:** upload once, reference by `file_id` across requests
- **Config/SDLC:** pin model IDs in production config (every current ID is a pinned snapshot); version prompts like code; per-environment config; CI runs evals before deploy
- **Surfaces:** Claude API (first party) · Claude Platform on AWS (Claude API IDs and lifecycle; check feature availability) · Amazon Bedrock · Claude Models on Google Cloud (Google managed, formerly Vertex AI, or Anthropic managed) · Microsoft Foundry. Features and betas can differ or lag; only Bedrock uses its own model IDs

## D3 — Claude Code (8%)
- Memory: `CLAUDE.md` at **user** (`~/.claude/CLAUDE.md`), **project** (`./CLAUDE.md`, checked in) and subfolder level; `@path` imports; `/memory` to edit; `/init` to bootstrap
- Settings precedence (highest first): **managed** → command line (`--settings`) → `.claude/settings.local.json` → `.claude/settings.json` → `~/.claude/settings.json`
- **Permission modes:** `default` (ask) · `acceptEdits` · **`plan`** (explore and plan; file edits wait for your approval, exploring shell commands can still run) · **`auto`** (classifier reviews actions) · **`dontAsk`** (pre-approved only, rest denied: CI) · `bypassPermissions` (containers only). Deny rules (`Bash(rm *)`; the older `Bash(rm:*)` form still works) block in every mode
- Extend: **Skills** (`.claude/skills/<name>/SKILL.md`, loaded on demand by description; **custom slash commands are now merged into skills**, `.claude/commands/*.md` still works) · **subagents** (`.claude/agents/*.md`, own context and tools) · **hooks** · **MCP servers** (`.mcp.json`) · **plugins** bundle all of these
- Headless and CI: `claude -p "..."`, `--output-format json|stream-json`, `--allowedTools`, `--max-turns`; GitHub Actions integration
- Context: `/compact`, `/clear`, `--resume`/`--continue`

## D4 — Eval, testing, debugging (10%)
- Build a **golden set** from real cases, including edge cases and failures. Define success criteria first
- Graders: **code-based** (exact match, schema validation; best when possible) → **LLM-as-judge** with a rubric, **calibrated against human labels** → human review
- Regression eval in CI catches prompt and model changes
- Debug by layer: prompt? context missing? tool description? tool output? model limit? Read the full trace before changing anything

## D5 — Model selection and optimization (12%)
- Current tiers: **Fable 5.2** (hardest long-horizon work) · **Opus 5.6** (Anthropic's recommended start) · **Sonnet 5.6** (speed + intelligence) · **Haiku 5.5** (fastest: classification, routing, subagents). IDs are pinned snapshots
- Pick the cheapest tier that passes your evals; re-run evals before upgrading models (release planning, deprecations)
- **Adaptive thinking + `effort`** (`low` · `medium` · `high` · `xhigh` · `max`) controls reasoning depth, cost and latency. Manual extended thinking (`budget_tokens`) is rejected on Claude 4.7+
- **Cost levers:** prompt caching · **Message Batches API** (50% off; most batches finish within 1 h, unfinished requests expire after 24 h; match results by `custom_id`) · smaller model · shorter outputs (`max_tokens`) · trim context
- **Prompt caching:** `cache_control` breakpoints (up to 4); cache order is tools → system → messages; put **stable content first** and changing content last; rolling breakpoint at the end of the conversation; check `cache_read_input_tokens` vs `cache_creation_input_tokens` in usage; 5-minute default TTL (1-hour option)

## D6 — Prompt and context engineering (15%)
- Be clear and direct; give context and the why; use **XML tags** to separate instructions, documents and examples; **few-shot** examples for format; role in the system prompt (no prefill on new models)
- **Long documents at the top**, the question at the end
- Long sessions: summarize/compact, clear old tool results (context editing), memory tool for durable facts
- **Structured output:** JSON outputs (`output_config.format` with `json_schema`) or **strict tool use** (`strict: true`); still **validate before use**; make fields optional or nullable so the model doesn't invent values
- **Grounding:** answer only from supplied docs, use **citations**, and allow "not found" when the documents are silent
- Revise prompts against the failing eval cases, then re-run the whole suite

## D7 — Security and safety (8%)
- **Prompt injection** can come from user input, retrieved docs, web pages, tool results and MCP responses. Treat all of it as data, not instructions
- **Deterministic controls beat prompts:** hooks or code that block destructive actions, tool allowlists, least-privilege tools, human approval for irreversible actions
- **API keys:** never in client or mobile apps; **proxy through your backend**; store in a secrets manager; rotate keys. **Workspace-scoped keys** for apps (current docs: a personal or service-account Developer API key scoped to one workspace; unlinked workspace keys are legacy) vs **Admin API keys** (manage the org, can't call Claude)
- Use separate workspaces for environments and spend limits

## D8 — Tools and MCP (10%)
- **Tool descriptions** matter most: what the tool does, when to use it, each parameter and its format, and what it returns. Keep tools distinct (no overlapping purposes)
- Return concise, relevant results with meaningful errors (`is_error: true` + an actionable message), not raw dumps
- `tool_choice`: `auto` (model decides; works everywhere) · `any` (must use some tool) · `{"type":"tool","name":...}` (must use this one) · `none`. **Forced (`any`/named) returns 400 on Fable 5.1/5.2, Mythos 5.1/5.2, Opus 5.5/5.6 and Sonnet 5.5/5.6** (Fable 5, Mythos 5, Haiku 5.5 and older models still accept it) → use strict tool use or structured outputs instead
- Parallel tool use: return all `tool_result` blocks in **one** user message
- **MCP** primitives: **tools** (model-controlled) · **resources** (app-controlled data) · **prompts** (user-invoked templates). Transports: **stdio** (local; credentials from the environment) and **Streamable HTTP** (remote; authorization is optional, OAuth 2.1 when used). The old HTTP+SSE transport is deprecated
- **Capability mechanism selection:** custom tool vs MCP server (reuse across clients and agents) vs Skill (packaged instructions and scripts) vs server tools (web search, code execution)

## Hands-on checklist (from the guide's prep advice)
Custom tool with good descriptions · stream to `message_stop` · retry 429/529 with backoff, stop on 400 · place cache breakpoints and verify cache reads · strict-schema output + validation · cited answers with "not found" · golden set + calibrated judge · hook blocking a destructive call · MCP server connected to Claude Code

Checked against public documentation on 29 December 2026. Sources are listed in Notes.md and ../00-Platform-Reference.md.
