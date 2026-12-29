# Claude Certifications — Overview

Anthropic runs five proctored Claude certifications through Pearson VUE. Each folder has short notes for one exam.

| Folder | Exam | Code | Price | Questions | Guide version |
|---|---|---|---|---|---|
| [CCAO-F](CCAO-F/Shorts.md) | Claude Certified Associate – Foundations | CCAO-F | $99 | 70 (60 scored) | v1.1, 7 Dec 2026 |
| [CCDV-F](CCDV-F/Shorts.md) | Claude Certified Developer – Foundations | CCDV-F | $125 | 70 (60 scored) | v1.1, 7 Dec 2026 |
| [CCDV-P](CCDV-P/Shorts.md) | Claude Certified Developer – Professional | CCDV-P | $175 | 70 (60 scored) | v1.0, Nov 2026 |
| [CCAR-F](CCAR-F/Shorts.md) | Claude Certified Architect – Foundations | CCAR-F | $125 | 60 | v1.2, Dec 2026 |
| [CCAR-P](CCAR-P/Shorts.md) | Claude Certified Architect – Professional | CCAR-P | $175 | 70 (60 scored) | v1.1, 7 Dec 2026 |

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
