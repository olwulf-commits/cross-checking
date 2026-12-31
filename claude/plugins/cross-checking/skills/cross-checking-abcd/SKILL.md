---
name: cross-checking-abcd
description: Independent 4-track ABCD cross-checking tailored for web development, websites, web plans, and online publishing. Runs four strictly read-only review subagents (A evidence, B code & risks, C SEO/Search Console/duplicate content/usability/AI visibility, D 5+2 unanswered questions), runs local validation checks, and writes out-of-scope side findings to a separate local side-plan file (or chat block).
---

# Cross-Checking ABCD (4-Track Review Bench with Read-Only Subagents)

Use this skill for high-stakes web development, websites, web plans, online publishing, plugins, and complex deliverables where four distinct specialist perspectives pay off. It is designed for active back-and-forth work between human and AI — not blind approval.

Respond in the same language as the user's request (German or English). Existing local project and storage rules continue to apply.

## Step 1 — Prepare a Neutral Briefing

Create a factual, neutral briefing without self-praise, expected answers, or secrets:
- **Goal:** 1 sentence in everyday language (purpose and audience).
- **Target:** Exact file paths of all deliverables to review.
- **Original Request & Sources:** Verbatim user request (including clarifications) plus all relevant comparison sources (HTML/text files, configs, `robots.txt`, `sitemap.xml`, Search Console exports if available).
- **Creation Trace:**
  - For freshly produced results: honest factual list (attempts, assumptions, open points) — if missing, state `Creation trace not recorded` (results in `OPEN`).
  - For standalone reviews of existing files or fresh chats without prior draft history: explicitly state `Baseline review without prior draft history` (does not block `APPROVED`).
- **Evidence:** Raw logs, diffs, or redacted excerpts stored in the user's designated temporary folder (never inside the project repository; never pass credential or environment files, secret folders, private keys, or unredacted access secrets).

## Step 2 — Model Selection & Environment Check

### User Model Override (Always Takes Precedence)
The bundled subagents default to:
- Track A (`track-a-evidence`): `sonnet`
- Track B (`track-b-code-risks`): `opus`
- Track C (`track-c-seo-usability-ai`): `opus`
- Track D (`track-d-open-questions`): `opus`

If the user explicitly requests a different model for specific tracks or the whole run (for example, "run Track C with Sonnet", "use Haiku for Track A", or any other available model), **always honor the user's choice** by passing that model when invoking the corresponding subagent. If a requested model is unavailable or per-subagent overrides are not supported in the current environment, report this honestly before running instead of silently switching models.

### Environment Gate (Honesty About Separation)
- **If isolated subagents are available (e.g., Claude Code):** Launch all four bundled read-only subagents **in parallel** with fresh, isolated contexts and identical neutral briefings (never share findings across tracks):
  1. `track-a-evidence` — Evidence & original-source fidelity (4 blocks)
  2. `track-b-code-risks` — Code, technical logic, edge cases, security & risks
  3. `track-c-seo-usability-ai` — SEO, Google Search Console, duplicate content, usability & AI citation visibility
  4. `track-d-open-questions` — At least 5 sharp open questions + at least 2 fundamental counter-questions **without** any self-written answers
- **If the current Claude environment cannot spawn isolated subagents (e.g., single-context chat):** Never pretend that four independent instances ran. Explicitly state at the top of your report: `Single-context limitation: This Claude environment does not support isolated subagents; the four ABCD tracks were executed sequentially in one context.` Work through Tracks A, B, C, and D cleanly in order (generating Track D's unanswered questions before checking them), and recommend Claude Code or a fresh second chat for true multi-instance separation.

## Step 3 — Return Gates, Coordinator Verification & Output

1. **Quality Gates (re-prompt once if a mandatory item is missing; otherwise mark `Review incomplete (<track>)`):**
   - **Track A:** All 4 blocks, `Coverage`, individual findings with `file:line`, `Overall Verdict`.
   - **Track B & C:** Independent open questions + counter-questions, concrete anchors (`file:line`), explicit `open` / `not in material` / `not applicable` markers.
   - **Track D:** At least **5 open questions** and at least **2 fundamental counter-questions** with anchors — and **zero** self-written answers.
2. **Coordinator Verification at the Original:**
   - Verify critical findings from Tracks A, B, and C directly against the original files and run practical read-only checks (syntax, JSON/XML validation, grep scans) where appropriate.
   - Check and answer **every single question and counter-question from Track D** directly against the original files with concrete evidence (or honestly mark `open` with reason).
3. **Structured Report (Everyday Language):**
   - **Overall Verdict first:** `REJECTED` (`ABGELEHNT`) if at least 1 proven defect exists, `OPEN` (`OFFEN`) if no defect but at least 1 unresolved `open` item, incomplete track, or single-context limitation, otherwise `APPROVED` (`ABGENOMMEN`). State transparently which model ran on each track.
   - **Errors & Open Points:** Individual items with `file:line` and track (A/B/C/D).
   - **Verified Track D Questions & Counter-Questions:** Each question paired with your evidence-backed short answer.
   - **Side Findings (Looking Beyond the Core Scope — Mandatory Block):** Always include this section cleanly separated from the main verdict (if none exist, explicitly write `No side findings.` / `Keine Nebenbefunde.`).
     - For **on-topic** side findings, decide sensibly whether to fold them in right away or propose them at the end after the main task.
     - For **out-of-scope** side findings, mention them briefly for later AND write them directly into a dedicated side-plan file in the user's designated plan folder (following local storage rules, e.g., `<plan-dir>/side-plan-<date>-<topic>.md` or `nebenplan-<date>-<topic>.md`, never inside the project repository, without secrets and without unasked execution) — structured self-contained with short context, affected file paths, exact locations, and clear next steps so the user can pick them up directly in a fresh side chat — and link the file in chat. If no local plan folder or filesystem write access is available (such as in Claude web or chat apps), output those out-of-scope items as a clearly separated, copy-ready side-plan block directly in chat instead of guessing a path or writing inside the repository. All reviewer subagents remain strictly read-only.
   - **Passed Checks & Next Step:** Bundle passed checks concisely by topic and end with a short recommendation if `REJECTED` or `OPEN`.
