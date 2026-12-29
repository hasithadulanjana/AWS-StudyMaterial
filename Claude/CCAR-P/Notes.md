# CCAR-P — Claude Certified Architect – Professional: Detailed Notes

Exam guide v1.1 (effective 7 December 2026) · 70 questions (60 scored) · 120 min · pass 720/1000 · $175 · 7 domains, 39 skills.
Source note: the v1.1 domains, weights, skill names, change list and other guide details (audience, question style) were transcribed from the official guide by community study sites (claude.termidy.com, preporato on GitHub), not read from the v1.1 guide itself. The older official v1.0 guide (July 2026) was read directly and confirms the "was" figures below. Format, scoring and fee come from the official certification FAQ.
**Builds on CCAR-F** ([../CCAR-F/Notes.md](../CCAR-F/Notes.md)). Verified facts: [../00-Platform-Reference.md](../00-Platform-Reference.md).

## Who it's for
Mid-level to senior solution architects, AI/ML engineers, tech leads: 3+ years systems architecture, 6+ months production Claude. Owns a Claude solution from discovery to operation; advises clients; discusses risk with security, legal and executives; reviews code and architecture. Works with the Claude Developer Platform, Agent Skills, Claude Code, Agent SDK, MCP, Managed Agents, and knows how the Anthropic API differs from **Amazon Bedrock, Google Cloud and Microsoft Foundry**. Comfortable in regulated enterprises (data residency, audit), multi-tenant SaaS, enterprise identity and secrets.

## Question style
Judgment, not implementation: **evaluate, analyze, select, identify**. You get an architecture, config, logs/traces, eval results or a draft document. Several options are reasonable; pick the one that satisfies **every binding constraint** (cost ceiling, SLA, compliance, accuracy).

| # | Domain | Weight | ≈ Qs |
|---|---|---|---|
| 1 | Solution Design and Architecture | 18% | 11 |
| 2 | Claude Models, Prompting, and Context Engineering | 13% | 8 |
| 3 | Integration | 21% | 13 |
| 4 | Evaluation, Testing, and Optimization | 17% | 10 |
| 5 | Governance, Safety, and Risk Management | 16% | 10 |
| 6 | Stakeholder Communication and Lifecycle Management | 7% | 4 |
| 7 | Developer Productivity and Operational Enablement | 8% | 5 |

**v1.1 changes:** 70 questions (was 63); Domain 6 halved to 7%; Integration 21%, Governance 16%; 39 named skills; new: deployment surface and agent runtime choice, reasoning effort and context lifecycle, reliability controls (retry, idempotency, fallback), LLM-judge bias, model migration, injection via retrieved docs/tool results/MCP/third-party Skills, Agent SDK and Claude Code configuration, plugins with managed settings, Skills-based architecture, agentic search, contextual retrieval, ZDR, tenant isolation, audit logging. GDPR/HIPAA/FedRAMP are no longer named; the compliance skill is about **choosing controls that evidence an obligation**.

---

## Domain 1 — Solution Design and Architecture (18%)

**1.1 Task delegation between Claude and humans**
- Claude: high-volume, well-defined, reversible, verifiable work. Humans: accountability, judgment calls, irreversible or high-impact decisions, exceptions.
- Design explicit handoff points and what the human receives.

**1.2 End-to-end architecture evaluation**
- Check requirements coverage, expected load (rate limits, concurrency), trust boundaries (where untrusted content enters), data flows, and **what fails first** (usually rate limits, context size, retrieval quality or a single tool dependency).

**1.3 Pattern choice**
| Pattern | Use |
|---|---|
| Augmented LLM (single call + retrieval/tools/memory) | Bounded tasks |
| Workflow (chaining, routing, parallelization, evaluator–optimizer) | Predictable steps; auditability |
| Agent (model-directed loop) | Open-ended, unpredictable steps |
| **Skill** | Packaged, reusable capability (instructions + scripts + references) loaded on demand; reduces prompt bloat |

**1.4 Orchestrator/subagent decomposition: where it fails**
- Missing context to subagents; overlapping scopes (duplicate work, contradictions); no synthesis/verification step; too much fan-out for rate limits/budget; lost provenance.

**1.5 Value-based decisions**
- Under a cost or SLA ceiling, pick the simplest design meeting it: e.g., a routed workflow with Haiku/Sonnet instead of a Fable agent; batch instead of real time when latency allows.

**1.6 Deployment surface and agent runtime**
| Factor | Points to |
|---|---|
| Newest features/betas first | Claude API (Claude Platform on AWS uses the same model IDs and lifecycle, but check feature availability) |
| Existing AWS commitment, IAM, VPC, Regional data routing | Amazon Bedrock (Regional endpoints for guaranteed data routing) or Claude Platform on AWS |
| Google Cloud estate | Claude Models on Google Cloud |
| Azure estate | Microsoft Foundry |
| Self-run agent harness, full control | Agent SDK |
| Managed long-running async agents, no sandbox ops | Claude Managed Agents (not ZDR-eligible, except self-hosted Managed Agents) |

---

## Domain 2 — Models, Prompting, Context Engineering (13%)

**2.1 Model tier**: meet every binding constraint and say why the others fail (e.g., Haiku fails accuracy; Fable fails cost ceiling; Opus 5.6 meets both at `medium` effort).
**2.2 Diagnose a system prompt**: conflicting rules, missing context/audience, vague success criteria, instructions written for older models (aggressive emphasis, prefill reliance).
**2.3 Technique ↔ failure**
| Failure | Technique |
|---|---|
| Wrong format | Structured outputs / schema / examples |
| Shallow reasoning | Higher effort (adaptive thinking) |
| Missing facts / hallucination | Retrieval + grounding + citations |
| Inconsistent judgment | Few-shot examples with rationale; rubric |
| Ignores long-document details | Documents first, question last; quote-then-answer |
**2.4 Token economics**: find where tokens go — tool definitions, system prompt, conversation history, retrieved chunks, tool results, thinking.
**2.5 Caching and packaging**: breakpoints after stable prefixes (tools → system → messages), 1-hour TTL for repeated-but-infrequent prefixes; package repeated instructions as **Skills** (loaded only when relevant).
**2.6 Effort and context lifecycle**: effort levels (`low`…`max`); long-running agents use **context editing** (clear old tool results/thinking), **memory tool**, **compaction**.

---

## Domain 3 — Integration (21%, largest)

**3.1 Least-privilege tools**: remove unused tools, scope down (read-only, per-tenant, row limits), or replace a broad tool (raw SQL, shell) with narrow ones.
**3.2 Auth posture**: find credential exposure (keys in clients, shared keys, keys in prompts or MCP configs) and privilege escalation (agent tool with admin rights acting for any user). Fix: per-user delegated OAuth, workload identity, vault secrets, scoped workspace keys.
**3.3 Accuracy vs latency**: identify the binding constraint, then relieve it (accuracy: better retrieval, verification step, higher effort; latency: streaming, caching, smaller model, parallel calls).
**3.4 Monitoring gaps**: why did a failure go unseen? Missing trace spans, no quality metric, no per-tenant view, no alert on refusals or groundedness. Add the specific signal.
**3.5 Retrieval architecture**
| Option | Fits |
|---|---|
| RAG pipeline (chunk, embed, hybrid search, rerank; **contextual retrieval**) | Large corpora, precise lookups |
| **Agentic search** (agent iteratively greps/queries/navigates) | Code bases, structured stores, multi-hop questions |
| **Full-corpus in context** (1M window + caching) | Small, stable corpora where retrieval misses hurt |
**3.6 Connection mechanism**: **MCP** (reuse across clients/agents, standard auth) · direct API/CLI (one consumer, simple) · agent-to-agent handoff (separate ownership/trust domain).
**3.7 Progressive discovery vs monolithic context**: load tools/docs/skills on demand (tool search, Skills) when the catalog is large; monolithic only when small.
**3.8 Reliability controls**: rate-limit handling, retries with backoff + jitter, **idempotency keys**, circuit breakers, **fallback routing** (model/Region/platform with feature parity).

---

## Domain 4 — Evaluation, Testing, Optimization (17%)

**4.1 Coverage gaps**: the suite measures accuracy but not refusal rate, citation correctness, tenant leakage, latency or cost → add the missing metric.
**4.2 Evals from the business process**: right slice (customer segment, document type), success criterion tied to business outcome, realistic mix of cases.
**4.3 LLM-as-judge bias**: position, verbosity, self-preference, leniency. Read where judge and humans disagree; fix the rubric, order randomization or judge model.
**4.4 Comparing configurations**: change **one** variable, paired cases, multiple trials per case, enough cases for significance.
**4.5 Root-cause isolation**: read the trace; name the failing layer (retrieval, prompt, tool, model, orchestration); fix that layer only.
**4.6 Cost/latency optimization**: find concentration (one tool's huge outputs, a chatty subagent, cache misses) before optimizing.
**4.7 Model version migration**: read the retirement timeline and regression results → **pin** (stay), **re-tune** prompts, **re-baseline** evals, or **defer** — with a dated plan before retirement.

---

## Domain 5 — Governance, Safety, Risk (16%)

**5.1 Guardrail placement**: close the misuse path without breaking legitimate use — choose between input filter, tool permission, output check, hook, human approval.
**5.2 Prompt injection surface**: user input, **retrieved documents**, **tool results**, **MCP responses**, **third-party Skills/plugins**. Controls: least privilege, isolate/label untrusted content, block exfiltration channels, deterministic checks, human approval, red-teaming.
**5.3 Risk ranking**: attack surface × impact; failure modes; quota/rate exhaustion; supply chain (third-party MCP servers, skills, packages).
**5.4 Human-in-the-loop**: gate actions that can't be undone (payments, deletions, external communications, production deploys).
**5.5 Architectural controls for compliance**: **zero data retention** (check feature/model eligibility; some newest models require 30-day retention; Managed Agents aren't ZDR-eligible unless self-hosted), **data residency** (`inference_geo` on the Claude API, Regional endpoints, surface choice), **tenant isolation** (separate indexes, keys, memory scopes), **audit logging**, access controls, encryption. Pick the control that **produces evidence** for the obligation.
**5.6 Bias**: trace a quality gap between groups to its source (data, retrieval coverage, prompt, eval set) and pick the matching fix.

---

## Domain 6 — Stakeholder Communication and Lifecycle (7%)

- **Commitments the architecture can't meet**: spot SLAs, accuracy promises or scope a draft proposal makes that the design can't support; correct them before signing.
- **Architecture decision records**: context, options considered, decision, consequences/trade-offs, status.
- **Handoff package**: architecture docs, runbooks, eval suite and baselines, dashboards/alerts, owners, known limitations, model migration plan. Find the missing piece.

---

## Domain 7 — Developer Productivity and Operational Enablement (8%)

- Package Claude Code workflows as **plugins** (skills, agents, hooks, MCP servers) distributed via **marketplaces**; enforce org policy with **managed settings** (highest precedence).
- **Permission configuration** for teams: deny rules (apply in every mode), allowlists, MCP server allowlists, `dontAsk` for CI, sandboxing.
- **AI code review process**: shadow mode → measure precision → gate; humans accountable; explicit criteria to cut noise.

---

## How to prepare
1. Master CCAR-F material first (assumed).
2. For every skill, practice the verb: given a design/trace/eval/draft, say what fails, what's missing, or which option the constraints favor.
3. Know surface differences (Claude API vs Claude Platform on AWS vs Bedrock vs Google Cloud vs Foundry) and data-retention eligibility.
4. Write one ADR, one handoff package and one risk register for a sample Claude solution.
5. Study plan: ~6 weeks — Integration (2 weeks), Design + Governance (2 weeks), Evaluation + Models (1 week), Domains 6–7 + practice (1 week).

## Sources
Checked against public documentation on 29 December 2026.
- Certification FAQ: https://anthropic-partners.skilljar.com/page/faq-certifications
- Official CCAR-P exam guide v1.0, July 2026 (older version: 63 items, old weights, GDPR/HIPAA/FedRAMP named): https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1783542810/Claude+Certified+Architect+%E2%80%93+Professional+Exam+Guide.pdf
- Models overview (surfaces, IDs, lifecycles, Bedrock regional endpoints): https://platform.claude.com/docs/en/about-claude/models/overview
- Pricing (data residency, inference_geo): https://platform.claude.com/docs/en/about-claude/pricing
- API and data retention (ZDR, 30-day covered models): https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
- Managed Agents overview: https://platform.claude.com/docs/en/managed-agents/overview
- Rate limits: https://platform.claude.com/docs/en/api/rate-limits
- Prompt caching: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Effort: https://platform.claude.com/docs/en/build-with-claude/effort
- Context editing: https://platform.claude.com/docs/en/build-with-claude/context-editing
- Compaction: https://platform.claude.com/docs/en/build-with-claude/compaction
- Memory tool: https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool
- Developer API keys: https://platform.claude.com/docs/en/manage-claude/api-keys
- Claude Code plugins: https://code.claude.com/docs/en/plugins
- Claude Code permissions: https://code.claude.com/docs/en/permissions
- Building effective agents: https://www.anthropic.com/engineering/building-effective-agents
- Contextual retrieval: https://www.anthropic.com/news/contextual-retrieval
- Community transcription of the v1.1 guide (claude.termidy.com): https://claude.termidy.com/ccar-p/
- Community study guide, skill list (claude.termidy.com): https://claude.termidy.com/learn/ccar-p/
- Community study guides (preporato on GitHub): https://github.com/preporato/claude-certification-guide
