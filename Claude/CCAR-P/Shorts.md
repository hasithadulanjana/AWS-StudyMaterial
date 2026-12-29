# CCAR-P — Claude Certified Architect – Professional: Shorts

**For:** solution architects and tech leads who own a Claude solution end to end (discovery → design → governance → operation → handoff). Typical candidate: 3+ years architecture, 6+ months production Claude.
**Format:** 70 Q (60 scored) · 120 min · pass 720 · $175 · guide v1.1 (7 Dec 2026) · 7 domains, 39 skills
**Assumes CCAR-F knowledge.** Read [CCAR-F Shorts](../CCAR-F/Shorts.md) first.
**Style:** evaluate a design, trace or draft and choose the option the **binding constraint** favors. Several answers are reasonable; one fits every constraint.

| # | Domain | Weight |
|---|---|---|
| 1 | Solution Design and Architecture | 18% |
| 2 | Claude Models, Prompting, and Context Engineering | 13% |
| 3 | Integration | **21%** |
| 4 | Evaluation, Testing, and Optimization | 17% |
| 5 | Governance, Safety, and Risk Management | 16% |
| 6 | Stakeholder Communication and Lifecycle Management | 7% |
| 7 | Developer Productivity and Operational Enablement | 8% |

---

## D1 — Solution design (18%)
- **Delegation:** Claude handles high-volume, reversible, well-defined work; humans keep judgment, accountability and irreversible decisions
- Evaluate an architecture end to end: requirements, load, trust boundaries, **what fails first**
- **Pick the pattern:** augmented LLM (single call + retrieval/tools) → **workflow** (fixed steps) → **agent** (open-ended) → **Skill** (packaged reusable capability). Simplest that meets the requirement
- **Orchestrator/subagent decomposition:** check for context gaps, overlapping scopes, missing synthesis or verification
- **Value-based decisions** under a cost or SLA ceiling (don't build the agent if a workflow meets the SLA)
- **Deployment surface:** Claude API vs **Amazon Bedrock** vs **Google Cloud (Vertex AI)** vs **Microsoft Foundry**, chosen by data residency, existing cloud contracts, IAM, feature availability (betas can lag on cloud platforms) · **agent runtime:** Agent SDK self-hosted vs Claude Managed Agents

## D2 — Models, prompting, context (13%)
- **Model tier:** meet **every** binding constraint (quality, latency, cost, context); be able to say why the others fail
- Diagnose system prompts: conflicting instructions, missing context, vague success criteria
- **Match technique to failure:** format errors → examples or schema · reasoning errors → extended thinking / higher effort · missing facts → retrieval · inconsistent tone → system prompt + examples
- **Token economics:** where the tokens go (tools, system, history, retrieved docs, tool results)
- **Caching:** breakpoints after stable prefixes; package repeated prompts as reusable Skills or templates
- **Reasoning effort and context lifecycle** for long-running agents: context editing (clear old tool results), **memory tool**, **compaction**

## D3 — Integration (21%, biggest)
- **Least-privilege tools:** remove, scope down (read-only, per-tenant) or replace broad tools
- **Auth posture:** find credential exposure (keys in clients, shared static keys) and privilege escalation via tools; use per-user OAuth / delegated identity
- Relieve the **binding constraint**: accuracy (better retrieval, verification step) vs latency (smaller model, parallelism, caching, streaming)
- **Monitoring gaps:** why did a failure go unseen? Add the missing trace, metric or quality alert
- **Retrieval:** RAG pipeline vs **agentic search** (agent greps or queries iteratively) vs **full-corpus in context** (small, stable corpora + caching); **contextual retrieval**, hybrid search, reranking
- **Connection mechanism:** **MCP** (reusable tools across clients and agents) vs direct API/CLI call (simple, one consumer) vs agent-to-agent handoff
- **Progressive discovery** (load tools and docs on demand, Skills) vs monolithic context
- **Reliability controls:** rate-limit handling, retry with backoff, **idempotency**, fallback routing

## D4 — Evaluation, testing, optimization (17%)
- Find the **missing metric** (e.g., accuracy is measured but refusal rate or citation correctness isn't)
- **Derive evals from the business process:** the right slice, success criterion and case mix
- **LLM-as-judge bias:** position, verbosity, self-preference. Read where the judge disagrees with humans, then fix the bias behind it
- **A/B two configurations:** one change at a time, paired cases, multiple trials per case
- **Root cause:** read the trace, name the failing layer (prompt, retrieval, tool, model, orchestration), fix that layer
- **Cost and latency:** find where spend and waiting concentrate before optimizing
- **Model migration:** read the deprecation timeline and the regression results → **pin, re-tune prompts, re-baseline, or defer**

## D5 — Governance, safety, risk (16%)
- **Guardrail placement:** close the misuse path without breaking legitimate use (input filter vs tool permission vs output check vs hook)
- **Prompt injection surface:** user input, **retrieved documents, tool results, MCP responses, third-party Skills**. Controls: least privilege, isolate untrusted content, human approval, block exfiltration paths
- **Risk ranking:** attack surface, failure modes, quotas, supply chain (third-party MCP servers, Skills, plugins)
- **Human-in-the-loop checkpoints** for actions that can't be undone (payments, deletes, external sends)
- **Compliance controls** that evidence the obligation: **zero data retention**, data residency (Region / cloud surface), **tenant isolation**, **audit logging**, access controls
- **Bias:** trace a gap between groups to its source (data, prompt, retrieval, evaluation) and pick the fix that fits

## D6 — Stakeholder communication and lifecycle (7%)
- Spot **commitments the architecture can't meet** (an SLA, accuracy promise or scope beyond what the design supports)
- Write **architecture decision records (ADRs)**: context, options, decision, consequences
- **Handoff package:** runbooks, eval suite, monitoring, owners, known limits. Find the gap before handover

## D7 — Developer productivity and enablement (8%)
- Package Claude Code workflows as **plugins** (commands, skills, agents, hooks, MCP) distributed through a marketplace; enforce with **managed settings**
- **Permission configuration** for teams: allow/deny rules, MCP allowlists, sandboxing
- **AI-assisted code review process:** start in shadow mode, measure precision, keep humans accountable

## How CCAR-P differs from CCAR-F
CCAR-F: *build it right* (exact SDK, Claude Code and MCP details). CCAR-P: *own the solution* (trade-offs, governance, evaluation, stakeholders, lifecycle). Expect scenarios with architectures, configs, logs, eval results or draft documents to critique.
