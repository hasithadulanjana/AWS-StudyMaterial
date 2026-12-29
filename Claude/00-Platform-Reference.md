# Claude Platform Reference (verified against current docs)

Shared technical reference for CCDV-F, CCDV-P, CCAR-F and CCAR-P. Every fact here was checked against the live docs at **platform.claude.com/docs**, **code.claude.com/docs** and **modelcontextprotocol.io** when these notes were written (December 2026).

> **Exam guides vs current docs.** The exam guides can lag behind the current docs, so they can use older terms (for example the **Task** tool, now the **Agent** tool in Claude Code; forced `tool_choice`, which the newest models reject; extended thinking with `budget_tokens`, now replaced by adaptive thinking). Learn both. When a question uses the guide's term, answer in the guide's terms.

---

## 1. Models

| Model | Positioning | API ID | Default effort | Context | Max output |
|---|---|---|---|---|---|
| **Claude Fable 5.2** | Demanding reasoning, long-horizon agentic work | `claude-fable-5-2` | `high` | 1M | 128K |
| **Claude Opus 5.6** | Recommended starting point for most workloads; long-running agentic coding and knowledge work | `claude-opus-5-6` | `medium` | 1M | 128K |
| **Claude Sonnet 5.6** | Best balance of speed and intelligence | `claude-sonnet-5-6` | `medium` | 1M | 128K |
| **Claude Haiku 5.5** | Fastest; high-volume, latency-sensitive work (classification, extraction, routing, subagents) | `claude-haiku-5-5` | `medium` | 1M | 128K |
| Claude Mythos 5.x | Limited availability (verified organizations only, e.g. Cyber Verification Program) | — | — | 1M | 128K |

Facts to remember:
- **Every model ID is a pinned snapshot.** From the 4.6 generation on, IDs are dateless (`claude-opus-5-6`) but still pinned. Older models used dated IDs plus aliases.
- **Thinking:** current models use **adaptive thinking** (the model decides how much to think, steered by **effort**). Fable 5.2, Opus 5.6 and Sonnet 5.6 have thinking **always on**. Manual extended thinking (`thinking: {type: "enabled", budget_tokens: N}`) is deprecated on Opus/Sonnet 4.6 and **rejected with a 400 on Claude 4.7 and later**. Claude 4.5 and earlier reject `adaptive`, and always-on models reject `disabled`.
- **Pricing pattern** (don't memorize numbers for CCAO-F; CCDV/CCAR may use relative costs): Fable > Opus > Sonnet > Haiku. Batch = **50% off**. Cache reads ≈ 10% of base input (lower on some newer models).
- **Retirement:** each model has a "not sooner than" retirement date. Plan migrations ahead; check the deprecations page.
- **Models API** (`GET /v1/models`) reports `max_input_tokens`, `max_tokens` and `capabilities` (thinking types, server tools, async tools). Read capabilities from the API instead of hard-coding them.

### Deployment surfaces
| Surface | Notes |
|---|---|
| **Claude API** (first party) | Newest features first, beta headers |
| **Claude Platform on AWS** | Anthropic's platform billed through AWS Marketplace; uses Claude API model IDs and Anthropic's model lifecycle |
| **Amazon Bedrock** | Bedrock IDs (`global.anthropic.claude-opus-5-6`); global (dynamic routing) and Regional (guaranteed data routing) endpoints; Bedrock sets its own lifecycle; some features differ (e.g., top-level automatic caching isn't supported on `bedrock-runtime`) |
| **Claude Models on Google Cloud** | Google managed (formerly Claude on Vertex AI, now part of Google's Agent Platform; global, multi-Region and Regional endpoints) or Anthropic managed (Claude API endpoints, `global` location) |
| **Microsoft Foundry** | Deployment name is what you send; follows the Claude API lifecycle |

Exam angle: choose by **data residency** (Regional endpoints), existing cloud commitments and IAM, and **feature availability** (betas often arrive on the Claude API first).

---

## 2. Messages API essentials

Request: `model`, `max_tokens` (required; a hard cap on thinking + text), `messages` (alternating user/assistant), `system`, `tools`, `tool_choice`, `output_config` (`effort`, `format`), `thinking`, `stop_sequences`, `stream`, `metadata`, `cache_control`, and `context_management` (beta Messages API).

**Prefill is gone on new models.** Claude 4.6 and later reject a prefilled final assistant message with a 400. Use structured outputs or instructions instead.

### Stop reasons (`stop_reason`)
| Value | Meaning | What to do |
|---|---|---|
| `end_turn` | Finished naturally | Done |
| `max_tokens` | Hit `max_tokens` | Raise the limit or continue; output is truncated |
| `stop_sequence` | Hit one of your stop sequences | Expected |
| `tool_use` | Claude wants tools run | Run them, return `tool_result` blocks, call again |
| `pause_turn` | A long server-tool turn was paused | Send the response back as-is to let Claude continue |
| `refusal` | Claude declined (safety classifier; still an HTTP 200) | Read `stop_details` for the category, then retry on a fallback model (usually works) |
| `model_context_window_exceeded` | The response filled the context window | Treat the output as truncated; compact, clear or trim context before continuing |
| `server_timeout` | Request hit the server time limit with **Resumable Messages** (beta) | Treat as truncated; resume the turn if `stop_details.resumption` is `available` |
| `schema_enforcement_failed` | Rarely, output didn't match your schema (structured outputs or strict tools, models after 5.5) | Discard the response and don't run its tool calls |

When streaming, read the final `stop_reason` from the **`message_delta`** event and handle events through `message_stop`. Errors can also arrive mid-stream as an `error` event.

### Errors (HTTP)
| Code | Type | Retry? |
|---|---|---|
| 400 | `invalid_request_error` | **No**, fix the request (also returned for prefill on new models, unsupported thinking type, unsupported `tool_choice`, and a spend limit you set yourself) |
| 401 | `authentication_error` | No: bad, revoked or expired key |
| 402 | `billing_error` | No: fix billing |
| 403 | `permission_error` | No: key or workspace lacks access |
| 404 | `not_found_error` | No: wrong path, ID or no model access |
| 409 | `conflict_error` | Resolve the conflict, then retry |
| 413 | `request_too_large` | No: shrink the request (or use the Files API) |
| 429 | `rate_limit_error` | **Yes, with backoff**, honor `retry-after`. A spend-cap 429 has **no** `retry-after` and won't clear by retrying |
| 500 | `api_error` | Yes, unless `x-should-retry: false` |
| 504 | `timeout_error` | Yes / use streaming or Resumable Messages for long requests |
| 529 | `overloaded_error` | **Yes, with backoff**. Failing over to another model or Region is your own logic (server-side fallback covers refusals only) |

SDKs retry connection errors, timeouts, 408, 409, 429 and 5xx up to **2 times** by default (`max_retries`). They follow `x-should-retry` and `retry-after` when present, otherwise exponential backoff. Every response carries a **request ID** for support.

---

## 3. Effort and thinking

- Set `output_config.effort`: **`low`** (cheapest, e.g. subagents) · **`medium`** · **`high`** (complex reasoning, agentic) · **`xhigh`** (long-horizon work over ~30 min; Claude 4.7+) · **`max`** (no constraint except `max_tokens`; Claude 4.7+, plus Opus/Sonnet 4.6 and Mythos Preview).
- Defaults: `medium` on Opus 5.6, Opus 5.5, Sonnet 5.6 and Haiku 5.5; `high` on Fable 5.2 and every other model that supports effort.
- Effort affects all output tokens: thinking, tool calls (lower effort means fewer, terser calls) and text. On some newer models (e.g. Fable 5.2, Opus 5) it barely changes reply length, so prompt for length. Run an **effort sweep on your own evals** instead of assuming the highest level is best.
- At `high` and above, set a **large `max_tokens`** (thinking counts against it).
- You can change effort per request, or per message mid-conversation on supported platforms.

---

## 4. Tools

- Client tools: `name`, `description`, `input_schema` (JSON Schema), optional `input_examples`, `strict`, `cache_control`, `defer_loading`.
- **Descriptions matter most:** what it does, when to use it (and when not), each parameter with format and units, what it returns, limitations. Aim for at least 3–4 sentences.
- **`tool_choice`:** `auto` (default; works on every model) · `any` · `tool` (named) · `none`.
  - **Forced tool use (`any` / named `tool`) returns a 400 on Fable 5.1/5.2, Mythos 5.1/5.2, Opus 5.5/5.6 and Sonnet 5.5/5.6.** Other models (including Fable 5 and Mythos 5) still accept it, but not with manual extended thinking.
  - Alternatives: keep `auto` and ask for the tool in the user message, use **strict tool use** (`strict: true`) for schema-valid inputs, or **structured outputs** for a fixed JSON response.
- Parallel tool calls: return **all `tool_result` blocks in one user message**, tool results first in the content.
- Errors from your tool: return a `tool_result` with `is_error: true` and an actionable message.
- **Server tools** run on Anthropic's side and include web search, web fetch, code execution (programmatic tool calling lets code call your other tools), plus tool search for large tool sets.
- **Async tools:** answer a slow tool call immediately and send the result later (supported models only).
- SDK **tool runner** can manage the loop, result formatting and retries for you.

---

## 5. Structured outputs

- **JSON outputs:** `output_config.format = {type: "json_schema", schema: {...}}`. The response text follows your schema. SDK helpers (Pydantic/Zod) set this and parse the result.
- **Strict tool use:** `strict: true` on a tool guarantees valid tool names and schema-valid inputs.
- Still validate business rules; handle `schema_enforcement_failed`; design schemas with optional/nullable fields and enums so the model isn't forced to invent values.

---

## 6. Prompt caching

- **Automatic caching:** one top-level `cache_control` field; the breakpoint moves forward as the conversation grows. Not available on Bedrock `bedrock-runtime`.
- **Explicit breakpoints:** `cache_control: {type: "ephemeral"}` on content blocks; **up to 4** breakpoints (automatic caching uses one slot).
- **Prefix order:** `tools` → `system` → `messages`. Changing anything at or before a breakpoint changes the hash.
- **Writes happen only at breakpoints; reads look back up to 20 blocks** for an earlier write. Put the breakpoint on the **last block that's identical across requests**, never on a block that changes every request (timestamps, the new user message).
- **TTL:** 5 minutes default (writes cost **1.25×** base input); **1 hour** option (`"ttl": "1h"`, writes cost **2×**). Reads cost 0.1× base input on most models (0.05× on Opus/Sonnet 5.5–5.6, 0.025× on Fable/Mythos 5.1–5.2).
- **Minimum cacheable length** varies by model (512 tokens on current 5.x models, up to 4,096 on some older ones). Below it, nothing is cached and **no error** is returned.
- Check `usage.cache_creation_input_tokens` and `usage.cache_read_input_tokens`. Both zero = not cached.
- A cache entry is usable only after the first response starts: **wait for the first response before firing parallel requests**.
- **Pre-warming** the cache is supported.

---

## 7. Context management

- **Context editing** (beta header `context-management-2025-06-27`, request field `context_management`): server-side strategies such as **tool result clearing** (`clear_tool_uses_20250919`: clear old tool results after a threshold) and **thinking block clearing** (`clear_thinking_20251015`). Applied in real time; interacts with caching (clearing invalidates cached prefixes).
- **Compaction** (`compact_20260112` edit, beta): summarize earlier context server-side when input reaches a token threshold. The docs now prefer on-demand compaction (top-level `compaction` parameter) where it's available.
- **Memory tool:** a client-side file-like store Claude reads and writes across sessions for durable facts.
- **Token counting** endpoint to measure prompts before sending.
- Long documents first, question last; keep tool outputs concise.

---

## 8. Other API features
- **Message Batches API:** asynchronous, **50% cheaper**, most batches finish within 1 hour and requests not done within 24 hours expire, match results by **`custom_id`**. Not for interactive or real-time flows.
- **Files API:** upload once, reference by `file_id`.
- **Citations:** answers grounded in supplied documents with source spans.
- **Streaming:** server-sent events; lower time-to-first-token for users.
- **Rate limits:** set per organization (requests, input tokens and output tokens per minute, per model class), with optional lower workspace limits; spend limits per organization (monthly tier cap) and per workspace.
- **API keys:** **Developer API keys** (personal or service-account keys, scoped to one workspace or the organization; workspace keys are legacy) call Claude; **Admin API keys** manage the organization and can't call Claude. Keys can expire (you choose the expiration when you create the key; an expired key returns 401). Never ship keys in client apps; proxy through your backend.
- **Data retention:** zero data retention (ZDR) is available for eligible features; some newer models (Covered Models: Fable 5.x, Mythos 5.x, Opus 5.6) require 30-day retention unless the organization qualifies for ZDR on them; stateful features (Managed Agents sessions) aren't ZDR-eligible.

---

## 9. Agents: SDK vs Managed Agents

| | **Claude Agent SDK** (Python/TypeScript) | **Claude Managed Agents** (beta, header `managed-agents-2026-04-01`) |
|---|---|---|
| What | The Claude Code harness as a library: agent loop, built-in tools, hooks, subagents, MCP, permissions | Pre-built harness **running in Anthropic-managed infrastructure** (or self-hosted sandbox) |
| You run | The process and sandbox | API calls only (plus the sandbox, if self-hosted) |
| Concepts | Options: `allowedTools`, `permissionMode`, hooks, `agents`, `mcpServers`, `canUseTool` | **Agent** (model, prompt, tools, MCP, skills) · **Environment** (cloud or self-hosted sandbox) · **Session** (running instance, stateful) · **Events** (SSE stream) |
| Best for | Custom agent loops, fine control, embedding in your app | Long-running, asynchronous tasks; scheduled runs (cron); minimal infrastructure |
| Data | Your infrastructure | Sessions persist server-side; **not ZDR-eligible** (except self-hosted under Legacy ZDR) and **not HIPAA-eligible** |

Agent design principles (Anthropic's "Building effective agents"):
- **Workflows** (code-defined paths): prompt chaining · routing · parallelization (sectioning or voting) · orchestrator–workers · evaluator–optimizer.
- **Agents** (model-directed loop) only when steps can't be predicted.
- The **augmented LLM** (retrieval + tools + memory) is the building block. Start simple; add complexity only when evals show it helps.

---

## 10. Claude Code

### Settings precedence (highest first)
1. **Managed settings** (`managed-settings.json`, MDM, server-managed from the claude.ai console); no settings file or `--settings` overrides a managed key
2. **Command line** (`--settings <file-or-json>`)
3. **Project local** `.claude/settings.local.json` (personal; Claude Code adds it to your global git excludes when it creates the file, so add it to `.gitignore` yourself only if you create it by hand)
4. **Shared project** `.claude/settings.json` (committed)
5. **User** `~/.claude/settings.json`

**List keys merge** across files (e.g., `permissions.allow`). Run `/status` to see setting sources.

### Memory (CLAUDE.md)
| Level | Location |
|---|---|
| Managed policy | e.g. `/Library/Application Support/ClaudeCode/CLAUDE.md` (macOS), `/etc/claude-code/CLAUDE.md` (Linux) |
| User | `~/.claude/CLAUDE.md` |
| Project | `./CLAUDE.md` or `./.claude/CLAUDE.md` (or `AGENTS.md`) |
| Local | `./CLAUDE.local.md` (personal; add it to `.gitignore`) |
| Rules | `.claude/rules/*.md`, optionally scoped to file paths |

- Files above the working directory load at launch; subdirectory CLAUDE.md files load **on demand**. `@path` imports. `/memory` to view and edit.
- **Auto memory:** Claude writes its own learnings (`MEMORY.md`, first ~200 lines or 25 KB loaded).
- **CLAUDE.md is context, not enforcement.** To block an action regardless of what Claude decides, use a **PreToolUse hook** or a deny rule.

### Permission modes
| Mode | Runs without asking | Use |
|---|---|---|
| `default` (alias `manual`) | Reads, starting subagents | Sensitive work |
| `acceptEdits` | Reads, file edits, common filesystem commands | Iterating on code you review |
| `plan` | Reads (+ classifier-approved commands); no edits | Explore and plan before changing |
| `auto` | Everything, with a classifier reviewing actions | Long tasks; the built-in default in recent interactive versions |
| `dontAsk` | Reads + pre-approved tools; everything else **denied** | **Locked-down CI and scripts** |
| `bypassPermissions` | Everything (few exceptions) | Isolated containers/VMs only |

- **Deny rules block in every mode**, including `bypassPermissions`. Rules look like `Bash(npm test *)` (the older `:*` suffix form still works), `Read(./src/**)`, `mcp__server__tool`.
- `claude -p` and the Agent SDK start in `default`: calls needing approval are **denied** unless allowed by rules, hooks, `canUseTool` or `--permission-prompt-tool`.

### Extending Claude Code
- **Skills** (`.claude/skills/<name>/SKILL.md`, or `~/.claude/skills/`): instructions + supporting files loaded on demand. **Custom slash commands have been merged into skills** (`.claude/commands/*.md` still works). Frontmatter: `name`, `description` (how Claude decides to use it), `argument-hint`, `disable-model-invocation`, `user-invocable`, `allowed-tools`, `disallowed-tools`, `model`, `effort`, **`context: fork`** (run in a forked subagent), `agent`, `hooks`, `paths`.
- **Subagents** (`.claude/agents/*.md`, `~/.claude/agents/`): Markdown + YAML frontmatter: `name`, `description`, `tools`, `disallowedTools`, `model` (`sonnet`/`opus`/`haiku`/`fable`/ID/`inherit`), `permissionMode`, `mcpServers`, `hooks`, `maxTurns`, `skills`, `memory`, `background`. Started with the **Agent tool** (formerly called Task). Each has its **own context window** and doesn't see the parent's conversation (a fork is the exception). Built-in: general-purpose, **Explore** (codebase search; no Edit or Write tools), Plan.
- **Hooks:** events include `SessionStart`, `UserPromptSubmit`, **`PreToolUse`**, `PermissionRequest`, **`PostToolUse`**, `PostToolUseFailure`, `Notification`, `SubagentStart`, `SubagentStop`, **`Stop`**, `PreCompact`, `PostCompact`, `SessionEnd` and more. A command hook that **exits 2 blocks** the action on events that can block, such as PreToolUse (stderr becomes the reason Claude sees); on events like PostToolUse it can't block. JSON output can return `permissionDecision: "allow" | "deny" | "ask" | "defer"` for PreToolUse (`defer` only with `-p`). Hook types: command, HTTP, MCP tool, prompt and agent.
- **MCP servers:** `.mcp.json` (project, committed), user or local scope; `${ENV_VAR}` expansion for secrets; `claude mcp add`.
- **Plugins:** bundle skills, agents, hooks, MCP servers; distributed via **marketplaces**; plugin subagents can't set `hooks`, `mcpServers` or `permissionMode`.

### Headless / CI
- `claude -p "<prompt>"` (`--print`), `--output-format text|json|stream-json`, **`--json-schema`** (structured result), `--allowedTools`, `--disallowedTools`, `--permission-mode`, `--max-turns`, `--max-budget-usd`, `--append-system-prompt`, `--mcp-config`, `--resume` / `--continue`, `--bare` (skip auto-discovery of hooks, skills, subagents, MCP servers, auto memory and CLAUDE.md for faster scripted runs; settings files still load).
- GitHub Actions and GitLab CI integrations use the Agent SDK.
- Context commands: `/compact`, `/clear`, `/context`, `/memory`, `/status`, `/doctor`.

---

## 11. Model Context Protocol (MCP)

- Primitives: **tools** (model-controlled actions), **resources** (application-controlled data), **prompts** (user-invoked templates).
- Transports: **stdio** (client launches a local subprocess; newline-delimited JSON-RPC) and **Streamable HTTP** (each message is an HTTP POST to one endpoint; replies as JSON or a request-scoped SSE stream). The old HTTP+SSE transport (2024-11-05) is deprecated.
- Current spec revision **2026-07-28**: protocol metadata travels in each request's `_meta`; earlier revisions used a connection-scoped `initialize` handshake, and clients fall back when talking to older servers.
- Authorization is optional. HTTP servers that use it follow **OAuth 2.1**; stdio servers take credentials from the environment. Tool results can set `isError: true`.
- Choose MCP when a capability should be **reusable across clients and agents**; a direct API call when there's one consumer; a Skill for packaged instructions and scripts.

---

## Sources

Checked against public documentation on 29 December 2026.

- Models: https://platform.claude.com/docs/en/about-claude/models/overview and https://platform.claude.com/docs/en/about-claude/models/choosing-a-model
- Google Cloud offerings: https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/overview
- Messages API: https://platform.claude.com/docs/en/api/messages/create and https://platform.claude.com/docs/en/api/beta/messages/create
- Streaming: https://platform.claude.com/docs/en/build-with-claude/streaming
- Errors and SDK retries: https://platform.claude.com/docs/en/api/errors
- Stop reasons: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons
- Server-side fallback (refusals only): https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting
- Effort: https://platform.claude.com/docs/en/build-with-claude/effort
- Tools: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools, https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls, https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use, https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools, https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-reference
- Structured outputs: https://platform.claude.com/docs/en/build-with-claude/structured-outputs
- Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Context editing and compaction: https://platform.claude.com/docs/en/build-with-claude/context-editing, https://platform.claude.com/docs/en/build-with-claude/compaction, https://platform.claude.com/docs/en/build-with-claude/compaction-threshold
- Long-context prompting: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- Message Batches: https://platform.claude.com/docs/en/build-with-claude/batch-processing
- Files API: https://platform.claude.com/docs/en/build-with-claude/files
- Rate and spend limits: https://platform.claude.com/docs/en/api/rate-limits
- API keys: https://platform.claude.com/docs/en/manage-claude/api-keys and https://platform.claude.com/docs/en/manage-claude/admin-api-keys
- Data retention, ZDR and HIPAA: https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- Managed Agents: https://platform.claude.com/docs/en/managed-agents/overview
- Agent SDK: https://code.claude.com/docs/en/agent-sdk/overview and https://code.claude.com/docs/en/agent-sdk/typescript
- Building effective agents: https://www.anthropic.com/engineering/building-effective-agents
- Claude Code: https://code.claude.com/docs/en/settings, https://code.claude.com/docs/en/memory, https://code.claude.com/docs/en/permission-modes, https://code.claude.com/docs/en/permissions, https://code.claude.com/docs/en/skills, https://code.claude.com/docs/en/sub-agents, https://code.claude.com/docs/en/hooks, https://code.claude.com/docs/en/mcp, https://code.claude.com/docs/en/plugins, https://code.claude.com/docs/en/cli-reference, https://code.claude.com/docs/en/headless, https://code.claude.com/docs/en/commands, https://code.claude.com/docs/en/github-actions, https://code.claude.com/docs/en/gitlab-ci-cd
- MCP (revision 2026-07-28): https://modelcontextprotocol.io/specification/latest/basic/transports, https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http, https://modelcontextprotocol.io/specification/2026-07-28/server, https://modelcontextprotocol.io/specification/2026-07-28/server/tools, https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization
