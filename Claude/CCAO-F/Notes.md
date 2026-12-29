# CCAO-F — Claude Certified Associate – Foundations: Detailed Notes

Exam guide v1.1 (effective 7 December 2026) · 70 questions (60 scored) · 120 min · pass 720/1000 · $99 · 6 domains, 21 skills.
Source note: the domains, weights, skill names and other v1.1 guide details (audience, question style, sample questions) were transcribed from the official guide by community study sites (claude.termidy.com, preporato on GitHub), not read from the guide itself. Format, scoring, fee and policies come from the official certification FAQ.
Quick version: [Shorts.md](Shorts.md).

## Who it's for
People who use Claude (claude.ai on web, desktop or mobile) as a core work tool and build Claude Projects: business analysts, project managers, operations leads, marketing, communications, HR, education, consultants and team leads helping departments adopt AI. **No coding.** Doesn't count toward Claude Partner Network eligibility.

## Important rules of the exam
- Questions assess **judgment in work scenarios**. The guide says they **don't** ask you to recall figures like pricing, context-window sizes or rate limits.
- The right answer is usually the **proportionate** one: it deals with the actual risk and lets the work continue. The official sample questions show the wrong options doing too little (send the draft as is), the wrong thing (ask Claude to confirm its own work; switch to a more capable model; rewrite instructions that never changed) or too much (strip every figure), or acting too late (privacy control after the data was shared).

| # | Domain | Weight | ≈ Qs |
|---|---|---|---|
| 1 | Task Definition and Prompting | 15% | 9 |
| 2 | Output Evaluation and Quality Control | **20%** | 12 |
| 3 | Capability, Model, and Context Selection | 15% | 9 |
| 4 | Workflow Design and Integration | 18% | 11 |
| 5 | Configuration and Knowledge Management | 15% | 9 |
| 6 | Responsible Use, Data Protection, and Governance | 17% | 10 |

## The AI Fluency 4Ds (in every domain)
From Anthropic's AI Fluency framework:
- **Delegation** — deciding what work to give Claude, what to keep, and how to split it
- **Description** — communicating clearly: goal, context, constraints, format, examples
- **Discernment** — evaluating Claude's output and process critically
- **Diligence** — taking responsibility: accuracy, ethics, transparency, policy compliance

---

## Domain 1 — Task Definition and Prompting (15%)

### 1.1 Prompt construction
A strong prompt includes:
| Part | Example |
|---|---|
| **Role/perspective** | "You're helping a project manager prepare a steering committee update." |
| **Context** | Audience, background, why it matters, what's already decided |
| **Task** | One clear ask with a verb: draft, summarize, compare, extract, critique |
| **Constraints** | Length, tone, what to avoid, must-include points |
| **Output format** | Bullets, table, email, slide outline, sections |
| **Examples** | A sample of the style or structure you want |
| **Source material** | Paste or attach the documents to work from |

Tips: explain the **why**; be specific about the audience; ask Claude to ask clarifying questions when the task is ambiguous.

### 1.2 Task decomposition and sequencing
- Large deliverables: break into stages (research → outline → draft sections → review → polish) with **checkpoints** where you approve before continuing.
- Different task types need different prompts: generative (drafting), analytical (comparing, evaluating), extractive (pulling data), transformational (rewriting for a new audience).
- Keep each step's output as the next step's input.

### 1.3 Diagnosing an underperforming prompt
- Identify what's missing: context (Claude doesn't know the audience), constraint (too long), format (unstructured), example (wrong style), source (making things up).
- Give targeted feedback in the same conversation ("make it half the length, use a table for the costs") instead of restarting or rewriting everything.
- A more capable model is rarely the fix for an unclear prompt.

---

## Domain 2 — Output Evaluation and Quality Control (20%, largest)

### 2.1 Fitness for purpose
Ask: Does it answer the actual question? Right audience and tone? Complete? Accurate enough for how it'll be used? Correct format?

### 2.2 Hallucination detection and verification
- Claude can produce confident, plausible but wrong **facts, figures, names, dates, quotes, URLs and citations**.
- Verify against the **primary source** (the document, database, official site). Check that cited sources exist and say what's claimed.
- Asking Claude "are you sure?" or "double-check this" is **not** verification.
- Warning signs: very specific numbers without a source, quotes, references to recent events, legal or medical claims.
- Use **Research** with citations or attach the source documents to reduce hallucination, then still check.

### 2.3 Review depth and escalation
| Stakes | Review |
|---|---|
| Internal brainstorm, personal notes | Light skim |
| Internal team document | Check facts and figures |
| Client deliverable, public content | Full review of every claim, figure and citation |
| Legal, financial, medical, HR decisions | Full review **plus** qualified expert sign-off |

Escalate to a human expert when the output drives a consequential decision, falls outside your expertise, or affects people's rights or wellbeing.

### 2.4 Adapting outputs and choosing format
- Reshape for the audience: executive summary vs detailed analysis; plain language for non-experts.
- Choose the format: table for comparisons, bullets for actions, prose for narrative, Artifact for a reusable document or visual.

---

## Domain 3 — Capability, Model, and Context Selection (15%)

### 3.1 Capability selection
| Task | Best capability |
|---|---|
| Quick question, one-off draft | Chat |
| Recurring work needing the same instructions and reference files | **Project** |
| A document, code, diagram or small app you'll iterate on and share | **Artifact** |
| Current, multi-source information with sources | **Research** (verify citations) |
| Analyze CSV/Excel, calculate, chart | **Code execution / analysis** (the "code execution and file creation" setting; Claude runs code rather than estimating) |
| A repeatable procedure or house style (report template, brand voice, checklist) | **Skill** |
| Work from live files and mail (Google Drive, Gmail, Calendar and others) | **Connectors** |
| Claude remembering your preferences across chats | **Memory** (review, edit, delete) |
| Sensitive one-off chat that shouldn't be remembered | **Incognito chat** |

### 3.2 Model and effort
- More capable models (top tiers) for complex reasoning, nuanced writing, high-stakes analysis.
- Faster, cheaper models for simple, high-volume tasks (reformatting, short summaries).
- **Effort level** next to the model tier: more effort for hard multi-step analysis; less for routine work. Faster/cheaper is the right choice when quality holds.
- Switching models doesn't fix missing context or a vague request.

### 3.3 Context and memory
- Long conversations degrade (earlier details get lost, responses slow).
- Options: **summarize and restart** (carry a summary into a new chat), **move to a Project** (persistent instructions and files), **rely on memory** for durable preferences.
- Start a new chat when the topic changes.

---

## Domain 4 — Workflow Design and Integration (18%)

### 4.1 End-to-end deliverable workflows
Map the full process (input → drafting → review → approval → delivery) and place Claude where it adds value.

### 4.2 Delegation and workflow redesign
- Claude: research synthesis, first drafts, data analysis, reformatting, summarizing.
- People: decisions, approvals, relationships, sensitive conversations, final accountability.
- Redesign the workflow rather than adding Claude to every old step.

### 4.3 Repeatable workflows
- Package recurring tasks: a Project with instructions and knowledge, a Skill, documented steps and an **owner** who maintains it.
- Anyone on the team should be able to run it and get consistent results.

### 4.4 Explaining Claude to newcomers
- What it's good at, where it fails (hallucination, knowledge cutoff, no access to systems unless connected), and that **the user stays accountable**.
- Set realistic expectations; show a good prompt and a verification habit.

---

## Domain 5 — Configuration and Knowledge Management (15%)

### 5.1 Configuring a Project
- **Instructions**: role, audience, output standards, what to avoid, how to handle uncertainty.
- **Knowledge**: curated, current reference files (style guides, templates, product facts).
- **Skills** for repeatable procedures; **memory** for preferences.

### 5.2 Uploads vs connectors
- **Upload** stable reference documents (policy manual, brand guide).
- **Connect** sources that change often (shared drive, inbox, calendar) so Claude sees current versions.
- Remove outdated files; duplicate or conflicting versions confuse answers.

### 5.3 Persistent instructions
- Specific, testable, non-conflicting ("Use British English; max 300 words; cite the source file for every figure").
- Avoid vague ("be professional") or contradictory rules.

### 5.4 Configuration lifecycle (drift)
- A Project that worked starts producing worse output → find **which layer changed**: an outdated or newly added knowledge file, an edited instruction, a new Skill, memory, a model change.
- Fix **that** layer. Don't rewrite instructions that didn't change.
- Review Projects periodically; assign an owner.

---

## Domain 6 — Responsible Use, Data Protection, and Governance (17%)

### 6.1 Use-case appropriateness
- Appropriate: drafting, analysis support, summarizing, brainstorming with human review.
- Needs strong human oversight or isn't appropriate: decisions about people (hiring, firing, performance, credit, medical, legal) made by AI alone; anything violating the organization's policy or Anthropic's Usage Policy.

### 6.2 Data protection in practice
**Order: classify → de-identify → then upload.**
- Know your organization's data classification and which Claude plan is approved for which data (enterprise plans with organizational controls vs personal accounts).
- Remove or mask names, IDs, contact details and confidential figures before uploading when policy requires.
- A privacy step **after** sharing is too late.
- Third-party **Skills and connectors** can access your data: use only vetted ones approved by your organization.

### 6.3 Policy, ethics and Diligence
- **Policy gap** (no rule exists → create or update policy) vs **training gap** (rule exists, people don't follow it → train).
- Disclose AI use where required; credit sources; you own anything you send.
- Watch for bias in outputs affecting people.

---

## Preparation
1. Claude Academy (free): **Claude 101** and **AI Fluency: Framework & Foundations**.
2. Official CCAO-F prep course on Anthropic Partner Academy; read the exam guide's sample questions.
3. Hands-on:
   - Build a Project for a recurring task with instructions, knowledge files and a Skill
   - Connect Google Drive or Gmail; decide what to upload instead
   - Review, edit and delete memories; try an incognito chat
   - Run one task on two models and two effort levels; compare
   - Run Research and check every citation
   - De-identify a spreadsheet, then analyze it with code execution
4. ~3 weeks of study if you use Claude at work regularly.

## Sources
Checked against public documentation on 29 December 2026.
- Certification FAQ (format, scoring, fee, partner eligibility): https://anthropic-partners.skilljar.com/page/faq-certifications
- Official CCAO-F exam guide v1.0, July 2026 (older version, used only for unchanged content): https://everpath-course-content.s3-accelerate.amazonaws.com/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1783542847/Claude+Certified+Associate+%E2%80%93+Foundations+Exam+Guide.pdf
- AI Fluency course (4D framework): https://www.anthropic.com/ai-fluency
- Claude Academy courses: https://academy.claude.com/courses
- Use research on Claude: https://support.claude.com/en/articles/11088861-use-research-on-claude
- Use skills in Claude: https://support.claude.com/en/articles/12512180-using-skills-in-claude
- Use connectors: https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities
- Google Workspace connectors: https://support.claude.com/en/articles/10166901-use-google-workspace-connectors
- Chat search and memory: https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context
- Incognito chats: https://support.claude.com/en/articles/12260368-use-incognito-chats
- Models overview: https://platform.claude.com/docs/en/about-claude/models/overview
- Community transcription of the v1.1 guide (claude.termidy.com): https://claude.termidy.com/ccao-f/
- Community study guide, skill list (claude.termidy.com): https://claude.termidy.com/learn/ccao-f/
- Community study guides (preporato on GitHub): https://github.com/preporato/claude-certification-guide
