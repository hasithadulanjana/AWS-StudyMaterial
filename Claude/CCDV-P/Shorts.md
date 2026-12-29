# CCDV-P — Claude Certified Developer – Professional: Shorts

**For:** senior/staff, platform and SRE engineers who **run** Claude systems in production (uptime, quality, cost, incidents, coding-agent fleets).
**Format:** 70 Q (60 scored, multiple choice + multiple response) · 120 min · pass 720 · $175 · guide v1.0 (Nov 2026) · 8 domains, 25 skills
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

---

## D1 — Advanced agent architecture (17%)
- **Multi-agent:** a supervisor/orchestrator assigns work to parallel workers; subagents get **only the context you pass** (no parent history); add **approval gates** before risky steps
- **Durable execution:** checkpoint state after each step, make steps **idempotent** (idempotency keys), resume sessions after crashes instead of restarting
- **Evolve architecture from data:** move agent steps that turn out predictable into workflow code; turn rigid workflows into agents only where variability needs it
- **Memory architecture:** short-term (context window, compaction) vs long-term (memory tool or store) with a policy for what to keep, expire or scope per user/tenant

## D2 — Production integration, reliability, grounding (20%, biggest)
- **Classify failures first:**
  - 429 rate limit / 529 overloaded / 5xx → retry with **exponential backoff + jitter**, honor `retry-after`
  - 400 invalid request → **don't retry**, fix it
  - `refusal` → don't retry blindly; review the content or policy
  - `max_tokens` or context-window stop → continue or trim, not a retry
- **Circuit breakers** and **fallbacks** (another model, Region or cloud platform), but only to targets that support the same features
- **Throughput:** rate limits per org or workspace; client-side token buckets, **backpressure** (queues), **per-tenant quotas**, Batches API for bulk work
- **MCP in production:** remote servers with OAuth, **versioned tools**, change management, rollback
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
- **Latency:** stream for TTFT; parallel tool calls; caching; smaller model or lower effort; trim context; keep requests close to the model's Region

## D7 — Runtime guardrails and security (11%)
- **Layered guardrails** matched to what an agent can break: input checks → tool allowlists and scoped permissions → **hooks blocking irreversible actions** → output checks → human approval
- Threats: **prompt injection** (direct and indirect via docs, web, tool and MCP results), data **exfiltration** (block untrusted URLs and outbound calls), tool misuse
- **Red-team** regularly; frameworks named: **OWASP Top 10 for LLM Applications**, **NIST AI RMF** and its Generative AI Profile
- **Identity:** one identity per agent, **no static keys** (short-lived credentials), secrets in a vault, **audit logs** of every tool action

## D8 — Agent fleet operations (coding agents) (10%)
- **Parallel agents on isolated git worktrees**, then merge and resolve conflicts; handle fleet failures (one agent breaking main)
- **AI code review:** start in **shadow mode** (comments only, measure precision), then make it a merge gate once it's trusted; humans still approve
- **Unattended / event-driven runs** (CI, issue triggers): headless `claude -p`, checkpoints, **budgets** (turns, tokens, time), escalation to humans
- **Org-wide config:** **managed settings** (enforced, highest precedence), **MCP server allowlists**, telemetry export, model routing, governance

## Hands-on (from the guide's prep list)
Retry policy that treats 429, 529 and refusals differently · OTel traces + token dashboard · judge calibrated on ~20 human-labeled cases · raise the cache hit rate by moving a breakpoint · hook blocking an irreversible action, then red-team it · two Claude Code sessions on separate worktrees, merged
