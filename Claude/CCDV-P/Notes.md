# CCDV-P — Claude Certified Developer – Professional: Detailed Notes

Exam guide v1.0 (November 2026) · 70 questions (60 scored; scenario-based multiple choice) · 120 min · pass 720/1000 · $175 · 8 domains, 25 skills.
Source note: the domains, weights, skill names and other v1.0 guide details (audience, question style, prep list) were transcribed from the official guide by community study sites (claude.termidy.com, preporato on GitHub), not read from the guide itself. Format, scoring and fee come from the official certification FAQ.
**Assumes CCDV-F knowledge** ([../CCDV-F/Notes.md](../CCDV-F/Notes.md)). Verified facts: [../00-Platform-Reference.md](../00-Platform-Reference.md).

## Who it's for
Senior/staff engineers, platform engineers and SREs who **operate** Claude systems: accountable for uptime and quality targets, incident response, spend across apps and tenants, and fleets of coding agents. Expected: daily work with the Messages API, Agent SDK, Managed Agents, Claude Code and MCP; first-party vs cloud-platform differences; observability stacks; CI/CD with eval gates; multi-tenant environments; at least one tool-using agent in production.

## Question style
A production situation with evidence (trace, metric, red-team finding) → best response. **Classify before acting.** Wrong answers: retry harder, switch to a bigger model, log what should be blocked, rely on a prompt for a control.

| # | Domain | Weight | ≈ Qs |
|---|---|---|---|
| 1 | Advanced Agent Architecture and Orchestration | 17% | 10 |
| 2 | Production Integration, Reliability, and Knowledge Grounding | 20% | 12 |
| 3 | Observability and Production Monitoring | 12% | 7 |
| 4 | Advanced Debugging and Incident Response | 10% | 6 |
| 5 | Evaluation Engineering and Quality Assurance | 12% | 7 |
| 6 | Cost and Latency Optimization at Scale | 8% | 5 |
| 7 | Runtime Guardrails and Production Security | 11% | 7 |
| 8 | Agent Fleet Operations for Software Delivery | 10% | 6 |

---

## Domain 1 — Advanced Agent Architecture (17%)

### 1.1 Multi-agent orchestration
- **Supervisor/orchestrator** decomposes and assigns; **parallel workers** for independent subtasks; **approval gates** (human or automated checks) before risky or irreversible steps.
- Workers receive only what you pass (isolated context). Define contracts: input, scope, output schema.
- Failure isolation: a failing worker shouldn't sink the run; retry or reassign; aggregate partial results with clear gaps.
- Limit fan-out (cost, rate limits); use cheaper models/effort for workers.

### 1.2 Durable execution
- Long runs crash, time out or get preempted. **Checkpoint** state after each step (task list, completed steps, artifacts).
- **Idempotent steps** with idempotency keys so a resumed run doesn't repeat side effects (payments, emails, PRs).
- **Resumable sessions** (Agent SDK resume, Managed Agents sessions persist; Resumable Messages, in beta, for long API calls).
- Use a durable orchestrator (e.g., workflow engine / Step Functions) around agent steps when exactly-once semantics matter.

### 1.3 Architecture selection at scale
- Use production data to evolve: steps that are always the same → move into **workflow code** (cheaper, predictable); rigid workflows that keep failing on variation → introduce an **agent** step there.
- Measure per-step success, cost and latency before changing architecture.

### 1.4 Context and memory architecture
- Short-term: context window, compaction, context editing.
- Long-term: memory tool / external store with a **policy**: what to store, scope per user/tenant (isolation), expiry, correction, PII rules.
- Avoid memory poisoning (don't persist untrusted content as facts).

---

## Domain 2 — Production Integration, Reliability, Knowledge Grounding (20%)

### 2.1 Reliability engineering: classify → retry → break → fall back
| Signal | Class | Response |
|---|---|---|
| 429 `rate_limit_error` with `retry-after` | Transient capacity | Backoff + jitter, honor header; reduce concurrency |
| 429 spend cap (no `retry-after`) | Budget | Don't retry; alert, raise limit or shed load |
| 529 `overloaded_error`, 500, 504 | Transient service | Backoff; **circuit breaker**; fallback model/Region/platform |
| 400 `invalid_request_error` | Client bug (or a spend limit you set) | Don't retry; fix or raise the limit, alert |
| `stop_reason: refusal` | Safety | Don't loop; discard partial output, show a safe message or fall back to another model |
| `max_tokens` / `model_context_window_exceeded` | Size | Continue, compact or trim; not a retry |
| `pause_turn` | Normal for server tools | Send back to continue |

- Fallbacks only to targets that **support the same features** (betas, tools, context size); keep prompts compatible; test fallbacks.
- Timeouts per call and per run; streaming for long outputs.

### 2.2 Scale and throughput
- Rate limits per organization/workspace (requests and tokens per minute); spend limits per workspace.
- Client-side **token bucket**, concurrency limits, **backpressure** via queues, **per-tenant quotas** to stop one tenant starving others.
- **Batches API** for bulk/offline (50% off, separate limits).
- Prompt caching also reduces effective input load.

### 2.3 Production MCP and change management
- Remote MCP servers over Streamable HTTP with OAuth; health checks; timeouts.
- **Version tools**; never change a tool's semantics silently (breaks agents); deprecate gradually.
- **Model migrations**: pinned snapshot IDs; eval on the new model; migrate prompts (newer models are more literal; prefill and manual thinking removed; forced tool_choice rejected on newest models); canary; rollback plan before the old model's retirement date.

### 2.4 Retrieval and grounding at scale
- Hybrid retrieval (embeddings + BM25), **contextual retrieval** (prepend chunk context before embedding/indexing), reranking, metadata filters, freshness/re-indexing pipelines.
- **Permission-aware retrieval** (filter by user/tenant before results reach the model).
- Citations; "not found" behavior; monitor groundedness.
- Choose RAG vs agentic search vs full-corpus-in-context by corpus size, change rate and cost (caching makes full-context viable for small stable corpora).

---

## Domain 3 — Observability (12%)

### 3.1 Telemetry and instrumentation
- **OpenTelemetry** traces: request → agent turns → model calls → tool calls (spans with tool name, latency, error).
- Metrics: input/output/cache tokens, cost, **TTFT**, total latency, stop-reason distribution, error class counts, tool error rates, turns per task.
- Correlate with request IDs; redact sensitive content in logs.
- Claude Code exports OTel telemetry for fleets.

### 3.2 Monitoring and alerting
- **SLIs/SLOs** (availability, latency p95, task success rate); **burn-rate alerts** (fast and slow windows).
- Cost dashboards per app/tenant/model; anomaly alerts.
- **Quality drift**: eval scores on sampled live traffic, groundedness, refusal rates, user feedback — quality can drop while error rate stays flat (e.g., after a retrieval index change).

### 3.3 Trace analysis at scale
- Sampling strategies (keep all errors, sample successes), aggregation, **failure cohorts** (group by prompt version, model, tool, tenant, document source) to find the common cause.

---

## Domain 4 — Debugging and Incident Response (10%)

### 4.1 Complex failure diagnosis
- In multi-agent/multi-turn failures, find **where it started**: first wrong tool result, a subagent that lacked context, a truncated message, a stale retrieved doc — not the final symptom.
- Replay traces deterministically where possible; diff against a known-good run.

### 4.2 Incident response and learning loops
1. **Triage**: scope (tenants, features), severity, recent changes (prompt, model, tool, index, config).
2. **Mitigate**: roll back the change, disable a tool, switch to fallback, shed load.
3. **Communicate**: status, impact, ETA.
4. **Learn**: blameless postmortem → **add an eval case and an alert** that would have caught it; fix the root cause.

---

## Domain 5 — Evaluation Engineering (12%)

### 5.1 Evaluation system design
- Golden sets that stay valid: refresh with real failures, avoid contamination, version them.
- **CI gates**: block merges/releases on score regressions beyond a threshold; separate fast smoke evals from full suites.
- Cover each slice that matters (tenant types, languages, edge cases).

### 5.2 LLM-as-judge engineering
- Clear rubric with anchored score levels; ask for reasoning before the score.
- **Calibrate on human-labeled cases** (agreement) before gating anything; re-check periodically (judge drift, model upgrades).
- Control **position bias** (randomize or swap order in pairwise comparisons) and **verbosity bias** (don't reward length); avoid self-preference (different model as judge when possible).

### 5.3 Online quality measurement
- Sample live traffic for evaluation; **A/B tests** with enough volume; user feedback (thumbs, edits, escalations) as signals; shadow deployments for new prompts/models.

---

## Domain 6 — Cost and Latency at Scale (8%)

### 6.1 Cost architecture
- Cost model per feature and tenant; **model routing** (cheap model first, escalate on difficulty); **effort** tuning; prompt caching (layered + rolling breakpoints, 1-hour TTL for infrequent but repeated prefixes); **Batches** for async; trim context and outputs; tenant budgets and alerts.
- Diagnose with usage data: cache read ratio, tokens per task, retries, turns per task.

### 6.2 Latency engineering
- **TTFT**: streaming, caching (cached prefixes process faster), shorter prompts.
- Total latency: lower effort, smaller model, parallel tool calls, parallel subagents, fewer turns, async tools for slow backends.

---

## Domain 7 — Runtime Guardrails and Security (11%)

### 7.1 Layered guardrails
Match layers to what the agent can break: input screening → scoped tools and permissions → **hooks/code checks blocking irreversible actions** → output checks (PII, policy) → human approval for high-impact actions → monitoring.

### 7.2 Threat defense and adversarial testing
- Threats: direct and **indirect prompt injection** (docs, web, email, tool/MCP results), **data exfiltration** (agent sends secrets to attacker URLs — restrict outbound fetch domains), tool misuse, excessive agency, supply chain (third-party MCP servers, skills, plugins).
- Frameworks named in the guide: **OWASP Top 10 for LLM Applications**, **NIST AI Risk Management Framework** and its **Generative AI Profile**.
- **Red-team** regularly, including injected instructions in retrieved content; turn findings into eval cases.

### 7.3 Identity, secrets and audit
- **One identity per agent** (separate credentials, least privilege); **no static long-lived keys** — short-lived credentials, workload identity, vault-issued secrets; per-user delegated OAuth for third-party actions.
- **Audit logs** of every tool action (who/what/when/inputs) for forensics and compliance.

---

## Domain 8 — Agent Fleet Operations for Software Delivery (10%)

### 8.1 Parallel agent orchestration
- Fan out coding agents on **isolated git worktrees** (no file collisions), then merge; resolve conflicts; detect fleet failures (one agent's bad change, shared dependency breakage).

### 8.2 Verification and AI code review
- Introduce AI review in **shadow mode** (comments only; measure precision/recall against human reviewers) → advisory → **merge gate** once trusted. Tests and CI still verify; humans remain accountable.
- Reduce false positives with explicit criteria and confidence thresholds.

### 8.3 Unattended and event-driven agents
- Triggers: CI events, issues, schedules (headless `claude -p`, GitHub Actions, Managed Agents scheduled deployments).
- **Budgets** (`--max-turns`, `--max-budget-usd`, time limits), checkpoints, `dontAsk` permission mode with explicit allowlists, escalation to humans when stuck.

### 8.4 Organization-wide configuration
- **Managed settings** (highest precedence; enforce denies, model restrictions, MCP **allowlists**, telemetry export).
- Plugin marketplaces for approved skills/agents/hooks; model routing for cost; governance reviews.

---

## Study plan (6 weeks)
1. Review CCDV-F notes; Domain 2
2. Domains 1 + 3
3. Domains 5 + 4
4. Domain 7
5. Domains 8 + 6
6. Practice questions; fill gaps

## Hands-on (from the guide's prep list)
- Retry policy that treats 429 (with/without `retry-after`), 529 and `refusal` differently
- OTel traces + token/cost dashboard
- LLM judge calibrated on ~20 human-labeled cases; check position bias by swapping order
- Raise cache hit rate by moving a breakpoint; confirm in usage fields
- Hook blocking an irreversible action; red-team it with an injected instruction in a retrieved document
- Two Claude Code sessions on separate worktrees; merge the results

## Sources
Checked against public documentation on 29 December 2026.
- Certification FAQ (all exams are scenario-based multiple choice): https://anthropic-partners.skilljar.com/page/faq-certifications
- API errors and retries: https://platform.claude.com/docs/en/api/errors
- Rate limits and spend limits: https://platform.claude.com/docs/en/api/rate-limits
- Stop reasons: https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons
- Refusals and fallback: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback
- Models overview (pinned IDs, surfaces): https://platform.claude.com/docs/en/about-claude/models/overview
- Opus 5.6 migration guide (prefill, budgets, forced tool use): https://platform.claude.com/docs/en/models/opus-5-6/migration-guide
- Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Message Batches: https://platform.claude.com/docs/en/build-with-claude/batch-processing
- Managed Agents overview (scheduled deployments): https://platform.claude.com/docs/en/managed-agents/overview
- Contextual retrieval: https://www.anthropic.com/news/contextual-retrieval
- Claude Code monitoring (OpenTelemetry): https://code.claude.com/docs/en/monitoring-usage
- Claude Code CLI reference: https://code.claude.com/docs/en/cli-reference
- Claude Code settings precedence: https://code.claude.com/docs/en/settings
- MCP transports: https://modelcontextprotocol.io/specification/latest/basic/transports
- OWASP Top 10 for LLM Applications: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- NIST AI RMF Generative AI Profile (AI 600-1): https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence
- Community transcription of the v1.0 guide (claude.termidy.com): https://claude.termidy.com/ccdv-p/
- Community study guide, skill list (claude.termidy.com): https://claude.termidy.com/learn/ccdv-p/
- Community study guides (preporato on GitHub): https://github.com/preporato/claude-certification-guide
