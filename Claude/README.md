# Claude Certifications — Overview

Anthropic runs five proctored Claude certifications through Pearson VUE. Each folder has **detailed notes** (`Notes.md`) and **quick-revision shorts** (`Shorts.md`) for one exam.

Start with **[00-Platform-Reference.md](00-Platform-Reference.md)**: the shared technical reference for the four technical exams (models, Messages API, stop reasons, errors, effort, tools, structured outputs, caching, context management, Agent SDK vs Managed Agents, Claude Code, MCP), checked against the current docs.

| Exam | Code | Price | Questions | Guide version | Detailed | Short |
|---|---|---|---|---|---|---|
| Claude Certified Associate – Foundations | CCAO-F | $99 | 70 (60 scored) | v1.1, 7 Dec 2026 | [Notes](CCAO-F/Notes.md) | [Shorts](CCAO-F/Shorts.md) |
| Claude Certified Developer – Foundations | CCDV-F | $125 | 70 (60 scored) | v1.1, 7 Dec 2026 | [Notes](CCDV-F/Notes.md) | [Shorts](CCDV-F/Shorts.md) |
| Claude Certified Developer – Professional | CCDV-P | $175 | 70 (60 scored) | v1.0, Nov 2026 | [Notes](CCDV-P/Notes.md) | [Shorts](CCDV-P/Shorts.md) |
| Claude Certified Architect – Foundations | CCAR-F | $125 | 60 | v1.2, Dec 2026 | [Notes](CCAR-F/Notes.md) | [Shorts](CCAR-F/Shorts.md) |
| Claude Certified Architect – Professional | CCAR-P | $175 | 70 (60 scored) | v1.1, 7 Dec 2026 | [Notes](CCAR-P/Notes.md) | [Shorts](CCAR-P/Shorts.md) |

> **Docs moved faster than the exam guides.** Since the guides were written, Claude Code renamed the Task tool to the Agent tool and merged custom commands into skills. On the API, prefill and manual extended thinking were removed from the newest models, and forced `tool_choice` now returns an error on them. The notes flag each change; answer questions in the guide's terms.

## Common facts (all five)

- 120 minutes (plan ~135 min seat time), scenario-based questions, closed book
- Scaled score 100–1,000, **pass at 720**, compensatory (only the total counts)
- English or Japanese; online (OnVUE) or Pearson test centre; government ID
- Valid **12 months**; on-time renewal is a free, non-proctored assessment on Partner Academy
- Retake waits: 14 days → 30 days → 90 days; max 4 attempts per exam per 12 months
- **Eligibility:** only people at **Claude Partner Network** organizations, registering with a recognized company email domain. Personal emails don't work.
- Partner Network tier credit: CCDV-F, CCDV-P, CCAR-F, CCAR-P count; CCAO-F does not.

## Which one?

| You... | Take |
|---|---|
| Use Claude at work, no code | CCAO-F |
| Build apps on the Claude API / SDK / Claude Code | CCDV-F |
| Run Claude systems in production (on-call, evals, cost, security) | CCDV-P (assumes CCDV-F) |
| Build production agent systems (Agent SDK, MCP, Claude Code) | CCAR-F |
| Own the whole solution: design, governance, stakeholders | CCAR-P (assumes CCAR-F) |

Overlap: CCDV-F and CCAR-F share a lot (Messages API, tools, MCP, Claude Code, prompting). Your Bedrock and AgentCore knowledge from SAP-C03 helps with the deployment-surface questions.

## Sources

- Anthropic announcement: https://claude.com/blog/four-role-based-claude-certifications
- Certification FAQ (format, scoring, retakes, validity): https://anthropic-partners.skilljar.com/page/faq-certifications
- Official exam guides: on each certification page in **Anthropic Partner Academy** (partner login). Read the guide for your exam; it is the authoritative scope.
- Domain names and weights here come from the current official guides as transcribed by community study sites (claude.termidy.com, github.com/preporato/claude-certification-guide), because the guide PDFs couldn't be downloaded directly. Confirm them against the official guide.
- Technical facts: Claude Developer Platform docs (https://docs.claude.com) and Claude Code docs.
