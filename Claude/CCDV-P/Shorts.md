# CCDV-P — Claude Certified Developer – Professional: Shorts

**For:** senior/staff, platform and SRE engineers who **run** Claude systems in production (uptime, quality, cost, incidents, coding-agent fleets).
**Format:** 70 Q (60 scored; scenario-based multiple choice) · 120 min · pass 720 · $175 · guide v1.0 (Nov 2026) · 8 domains, 25 skills
**Assumes CCDV-F knowledge.** Read [CCDV-F Shorts](../CCDV-F/Shorts.md) first.
**Pattern:** classify before you act. Wrong answers retry harder, switch to a bigger model, or only log what should have been blocked.

| # | Domain | Weight |
|---|---|---|
| 1 | Advanced Agent Architecture and Orchestration | 17% |
| 2 | Production Integration, Reliability, and Knowledge Grounding | **20%** |
| 3 | Observability and Production Monitoring | 12% |
| 4 | Advanced Debugging and Incident Response | 10% |
| 5 | Evaluation Engineering and Quality Assurance | 12% |
| 6 | Cost and Latency Optimization at Scale | 8% |
| 7 | Runtime Guardrails and Production Security | 11% |
| 8 | Agent Fleet Operations for Software Delivery | 10% |

*Source note: domain names and weights were transcribed from the official guide by community study sites (claude.termidy.com, preporato on GitHub), not read from the guide itself.*

---

## D1 — Advanced agent architecture (17%)
- **Multi-agent:** a supervisor/orchestrator assigns work to parallel workers; subagents get **only the context you pass** (no parent history; Claude Code forks are the exception); add **approval gates** before risky steps
- **Durable execution:** checkpoint state after each step, make steps **idempotent** (idempotency keys), resume sessions after crashes instead of restarting
- **Evolve architecture from data:** move agent steps that turn out predictable into workflow code; turn rigid workflows into agents only where variability needs it
- **Memory architecture:** short-term (context window, compaction) vs long-term (memory tool or store) with a policy for what to keep, expire or scope per user/tenant

## D2 — Production integration, reliability, grounding (20%, biggest)
- **Classify failures first:**
  - 429 rate limit (with `retry-after`) / 529 overloaded / 5xx → retry with **exponential backoff + jitter**, honor `retry-after`
  - Spend-cap 429 (no `retry-after`) → don't retry; it keeps failing until access resumes (alert, raise the limit or shed load)
  - 400 invalid request (or a spend limit you set) → **don't retry**, fix it
  - `refusal` → read `stop_details`; discard partial output and show a safe message, or retry on a fallback model (that usually works). Don't blindly resend it to the same model
  - `max_tokens` or `model_context_window_exceeded` → output is truncated: continue, compact or trim, not a retry
- **Circuit breakers** and **fallbacks** for 429/529/5xx (another model, Region or cloud platform) are your own logic (server-side fallback covers refusals only); fall back only to targets that support the same features
- **Throughput:** rate limits per org or workspace; client-side token buckets, **backpressure** (queues), **per-tenant quotas**, Batches API for bulk work
- **MCP in production:** remote Streamable HTTP servers (OAuth 2.1 when they use authorization), health checks, **versioned tools**, no silent change to a tool's meaning, gradual deprecation
- **Model migrations:** pin versions, run evals on the new model, canary, then roll back if regressions appear
- **Retrieval at scale:** hybrid search (embeddings + BM25), **contextual retrieval** (chunk context added before embedding), reranking, freshness and re-indexing, permission-aware retrieval, citations

## D3 — Observability (12%)
- Instrument with **OpenTelemetry**: traces per request and agent step, tool spans, **token metrics** (input, output, cache read/write), latency (**TTFT**, total), errors by class, cost per request/tenant
- **SLIs and SLOs** + **burn-rate alerts**; cost dashboards; **quality drift alerts** (eval scores on sampled traffic). Quality can drop while the error rate stays flat
- Trace analysis at scale: sampling, aggregation, **failure cohorts** (group failures by prompt version, tool, tenant, model)

## D4 — Debugging and incident response (10%)
- Multi-agent failure → find **where it started** (the first bad step, often a subagent with missing context or a bad tool result), not where it surfaced
- **Incidents:** triage → mitigate (roll back prompt or model, disable a tool, fall back) → communicate → postmortem → **add an eval and an alert** so it can't recur unseen

## D5 — Evaluation engineering (12%)
- Golden sets that stay valid (refresh them, avoid contamination); **CI gates** that block releases on regressions
- **LLM-as-judge:** clear rubric, **calibrate against human labels** before it gates anything; control **position bias** (swap order) and **verbosity bias**; watch for judge drift
- **Online quality:** sample live traffic, A/B tests, user feedback signals
- Compare configurations: change one thing, use paired cases and enough trials (outputs are non-deterministic)

## D6 — Cost and latency (8%)
- **Cost model** per feature/tenant; **model routing** (cheap model first, escalate when needed); **prompt caching**; **Batches** for async work; tenant budgets and alerts
- **Latency:** stream for TTFT; caching; shorter prompts; smaller model or lower effort; parallel tool calls and subagents; fewer turns; async tools for slow backends

## D7 — Runtime guardrails and security (11%)
- **Layered guardrails** matched to what an agent can break: input checks → tool allowlists and scoped permissions → **hooks blocking irreversible actions** → output checks → human approval
- Threats: **prompt injection** (direct and indirect via docs, web, tool and MCP results), data **exfiltration** (block untrusted URLs and outbound calls), tool misuse
- **Red-team** regularly; frameworks named: **OWASP Top 10 for LLM Applications**, **NIST AI RMF** and its Generative AI Profile
- **Identity:** one identity per agent, **no static keys** (short-lived credentials), secrets in a vault, **audit logs** of every tool action

## D8 — Agent fleet operations (coding agents) (10%)
- **Parallel agents on isolated git worktrees**, then merge and resolve conflicts; handle fleet failures (one agent breaking main)
- **AI code review:** start in **shadow mode** (comments only, measure precision), then make it a merge gate once it's trusted; humans stay accountable
- **Unattended / event-driven runs** (CI, issue triggers, schedules): headless `claude -p`, checkpoints, **budgets** (`--max-turns`, `--max-budget-usd`, time limits), escalation to humans
- **Org-wide config:** **managed settings** (enforced, highest precedence), **MCP server allowlists**, telemetry export, model routing, governance

## Hands-on (from the guide's prep list)
Retry policy that treats 429 (with and without `retry-after`), 529 and refusals differently · OTel traces + token dashboard · judge calibrated on ~20 human-labeled cases · raise the cache hit rate by moving a breakpoint · hook blocking an irreversible action, then red-team it · two Claude Code sessions on separate worktrees, merged

Checked against public documentation on 29 December 2026. Sources are listed in Notes.md and ../00-Platform-Reference.md.
