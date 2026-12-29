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

> **The docs can be ahead of the exam guides.** Claude Code renamed the Task tool to the Agent tool (v2.1.63) and merged custom commands into skills. On the API, the newest models reject prefill, manual extended thinking and forced `tool_choice` with a 400 error. The notes flag each change; answer questions in the guide's terms.

## Common facts (all five)

- 120 minutes (plan ~135 min seat time), scenario-based multiple-choice questions only, closed book
- Scaled score 100–1,000, **pass at 720** for all five; the score report also shows your percentage correct per section, to guide review
- English or Japanese; online (OnVUE) or Pearson test centre; government ID
- Valid **12 months**; on-time renewal is a free, non-proctored assessment on Partner Academy
- Retake waits: 14 days → 30 days → 90 days; max 4 attempts per exam per rolling 12 months
- **Eligibility:** only people at **Claude Partner Network** organizations, registering with a recognized company email domain. Personal emails don't work.
- Partner Network credit: CCDV-F, CCDV-P, CCAR-F and CCAR-P count toward Claude Partner Network eligibility (tier standing); CCAO-F does not.

## Which one?

| You... | Take |
|---|---|
| Use Claude at work, no code | CCAO-F |
| Build apps on the Claude API / SDK / Claude Code | CCDV-F |
| Run Claude systems in production (on-call, evals, cost, security) | CCDV-P (builds on CCDV-F) |
| Build production agent systems (Agent SDK, MCP, Claude Code) | CCAR-F |
| Own the whole solution: design, governance, stakeholders | CCAR-P (builds on CCAR-F; no formal prerequisite) |

Overlap: CCDV-F and CCAR-F share a lot (Messages API, tools, MCP, Claude Code, prompting). Your Bedrock and AgentCore knowledge from SAP-C03 helps with the deployment-surface questions.

## Sources

Checked against public documentation on 29 December 2026.

- Anthropic announcement (roles, Pearson delivery, Credly badges, Partner Network tiers): https://claude.com/blog/four-role-based-claude-certifications
- Certification FAQ (names, prices, question counts, scored/unscored split, format, duration and seat time, scoring and pass mark, languages, delivery, ID, validity and renewal, retakes, eligibility, Partner Network credit, prerequisites): https://anthropic-partners.skilljar.com/page/faq-certifications
- Official exam guides: on each certification page in **Anthropic Partner Academy** (partner login). Read the guide for your exam; it is the authoritative scope.
- Exam codes and guide versions here, and domain names and weights in the Notes, come from the current official guides as transcribed by community study sites (claude.termidy.com, github.com/preporato/claude-certification-guide), because the guide PDFs couldn't be downloaded directly. Confirm them against the official guide.
- Technical facts: Claude Developer Platform docs (https://platform.claude.com/docs) and Claude Code docs (https://code.claude.com/docs).
