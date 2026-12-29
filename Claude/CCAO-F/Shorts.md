# CCAO-F — Claude Certified Associate – Foundations: Shorts

**For:** business users of claude.ai (ops, marketing, PM, HR, education, comms, consultants). No code.
**Format:** 70 Q (60 scored; scenario-based multiple choice) · 120 min · pass 720 · $99 · guide v1.1 (7 Dec 2026) · 6 domains, 21 skills
**The exam tests judgment, not recall.** The guide says you won't be asked to recall figures such as pricing, context-window sizes or rate limits.

| # | Domain | Weight |
|---|---|---|
| 1 | Task Definition and Prompting | 15% |
| 2 | Output Evaluation and Quality Control | **20%** |
| 3 | Capability, Model, and Context Selection | 15% |
| 4 | Workflow Design and Integration | 18% |
| 5 | Configuration and Knowledge Management | 15% |
| 6 | Responsible Use, Data Protection, and Governance | 17% |

*Source note: domain names and weights were transcribed from the official guide by community study sites (claude.termidy.com, preporato on GitHub), not read from the guide itself.*

**Golden rule:** the right answer is the **proportionate** one. It deals with the real risk and lets the work continue. Wrong options do too little (send as is), the wrong thing (ask Claude to check its own work, switch to a bigger model, rewrite instructions that never changed), too much (strip every figure) or act too late (a privacy step after the data was shared).

**AI Fluency 4Ds (appear in every domain):** **Delegation** (what to give Claude) · **Description** (say clearly what you need) · **Discernment** (judge the output) · **Diligence** (own the result).

---

## D1 — Task definition and prompting (15%)
- A good prompt has **role, context, task, constraints and output format**, plus examples when the format matters
- Give the **why** and the audience. Claude can't read your mind or the meeting you just had
- Big work → **stage it**: outline → approve → draft sections → review. Add checkpoints between stages
- Different task types need different prompts (generate, analyze, extract, transform)
- Weak output → find the missing piece (context? format? constraint? example?) before rewriting everything
- Iterate in the same chat with specific feedback ("shorter, cut section 3, use a table") instead of starting over

## D2 — Output evaluation and quality control (20%, biggest)
- **Fitness for purpose:** does it answer the real question, for this audience, at this accuracy level?
- **Hallucinations:** check names, figures, dates, quotes and **citations against the source**. Don't trust a confident tone
- Asking Claude "are you sure?" is **not** verification. Check the primary source
- **Review depth scales with stakes:** internal brainstorm = light skim · client deliverable = check every claim, figure and citation · legal, financial, medical, HR = full review plus an expert sign-off
- Escalate to a human when the output drives a consequential decision or falls outside your expertise
- Adapt the format to the reader: exec summary vs detail, table vs prose, slide vs email

## D3 — Capability, model and context selection (15%)
| Need | Use |
|---|---|
| Quick one-off question or draft | **Chat** |
| Recurring work with the same instructions and files | **Project** (instructions + knowledge) |
| A standalone document, code, diagram or app to iterate on | **Artifact** |
| Up-to-date multi-source findings with citations | **Research** (check every citation) |
| Numbers, CSV/Excel analysis, charts | **Code execution / analysis** (the "code execution and file creation" setting; Claude runs code instead of guessing maths) |
| Reusable packaged procedure or format (brand style, report template) | **Skill** |
| Live data from Drive, Gmail, Calendar and similar | **Connectors** |
| Claude remembering preferences across chats | **Memory** (review and edit it) · sensitive one-off → **incognito chat** |

- **Model tier:** the most capable model for complex reasoning and high stakes; faster, cheaper models for simple, high-volume tasks. A bigger model doesn't fix a bad prompt or missing context
- **Effort level:** more effort for hard analysis, less for routine work (faster and cheaper is right when quality holds)
- **Long chats** degrade (too much context): **summarize and restart**, move the work into a Project, or rely on memory for preferences

## D4 — Workflow design and integration (18%)
- Map the end-to-end deliverable, then decide **which steps Claude runs and which a person keeps** (judgment, approvals, client contact)
- Redesign the workflow rather than bolting Claude onto the old one
- **Repeatable workflows:** a Project or Skill plus written steps that anyone can run and someone owns
- Explaining Claude to newcomers: what it's good at, where it fails (hallucination, stale knowledge), and that the user stays accountable

## D5 — Configuration and knowledge management (15%)
- **Project setup:** clear instructions (role, audience, format, dos and don'ts) + curated knowledge files + Skills
- **Uploads vs connectors:** upload stable reference docs; connect sources that change often. Remove outdated files (stale knowledge = wrong answers)
- Persistent instructions should be specific and testable. Avoid conflicting instructions
- **Drift:** a Project that used to work starts slipping → trace it to the layer that changed (new or outdated knowledge file, edited instruction, model change, memory) and fix **that layer**

## D6 — Responsible use, data protection and governance (17%)
- **Appropriateness:** don't use Claude as the decision-maker for high-stakes decisions about people (hiring, medical, legal, credit) without human judgment. Follow your org's acceptable-use policy and Anthropic's Usage Policy
- **Data protection order: classify → de-identify → then upload.** A privacy step after sharing is too late
- Don't paste confidential or personal data your policy doesn't allow. Use approved (enterprise) plans for company data
- Third-party Skills and connectors: trust only vetted sources; they can read your data
- **Policy gap vs training gap:** no rule exists → policy fix · rule exists but people don't follow it → training fix
- Diligence: disclose AI use where required; you're accountable for anything you send

## Prep
1. Claude 101 and **AI Fluency** courses (Claude Academy, free)
2. Hands-on: build one Project with instructions, files and a Skill; use a connector; edit memory; try incognito; compare two models and effort levels; verify a research report's citations; de-identify then analyze a spreadsheet
3. Official CCAO-F prep course (Partner Academy) and the guide's sample questions: look for the proportionate option

Checked against public documentation on 29 December 2026. Sources are listed in Notes.md and ../00-Platform-Reference.md.
