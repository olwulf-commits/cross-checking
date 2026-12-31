---
name: cross-checking
description: Independent 2-track cross-checking for any format (text, plans, configs, code, workflows, docs). Runs two strictly read-only review subagents (Track A evidence, Track B open questions), verifies findings locally, and writes out-of-scope side findings to a separate local side-plan file (or chat block).
---

# Cross-Checking (2-Track Review with Read-Only Subagents)

Use this skill for independent quality cross-checking across any topic or format: texts, plans, configs, code, documentation, workflows, or media specifications. It is not an autopilot for rubber-stamping results, but a tool for genuine human-in-the-loop work.

Respond in the same language as the user's request (German or English). Existing local project and storage rules continue to apply.

## Step 1 — Prepare a Neutral Briefing

Prepare a factual, neutral briefing without self-praise, expected answers, or secrets:
- **Goal:** 1 sentence in everyday language (purpose and audience).
- **Target:** Exact file paths of all deliverables to review.
- **Original Request & Sources:** Verbatim user request (including clarifications) plus paths to reference files. For plans, the verbatim request is mandatory.
- **Creation Trace:**
  - For freshly produced results: honest factual list (attempts, assumptions, open points) — if missing, state `Creation trace not recorded` (results in `OPEN`).
  - For standalone reviews of existing files or fresh chats without prior draft history: explicitly state `Baseline review without prior draft history` (does not block `APPROVED`).
- **Evidence:** Raw logs, diffs, or redacted excerpts (never pass credential or environment files, secret folders, private keys, or unredacted access secrets).

## Step 2 — Model Selection & Environment Check

### User Model Override (Always Takes Precedence)
The bundled subagents default to `sonnet` (Track A) and `haiku` (Track B). If the user explicitly requests a different model for one track or the whole run (for example, "use Opus for Track B" or any other available Claude model), **always honor the user's choice** by passing that model when invoking the subagent. If the requested model is unavailable or the environment does not support per-subagent model overrides, report this honestly before proceeding instead of silently substituting another model.

### Environment Gate (Honesty About Separation)
- **If isolated subagents are available (e.g., Claude Code):** Launch both bundled read-only subagents **in parallel** with fresh, isolated contexts and identical neutral briefings (never pass findings from A to B):
  - Track A: `track-a-evidence` (default `sonnet`)
  - Track B: `track-b-questions` (default `haiku`)
- **If the current Claude environment cannot spawn isolated subagents (e.g., single-context chat):** Never pretend that two independent instances ran. Explicitly state at the top of your report: `Single-context limitation: This Claude environment does not support isolated subagents; the review roles were executed sequentially in one context.` Still work through Track A, Track B, and Side Findings cleanly, and recommend Claude Code or a fresh second chat for full independence.

## Step 3 — Return Gates, Verification & Output

1. **Quality Gates:**
   - Track A must contain all 4 blocks, `Coverage`, individual findings with `file:line`, and an `Overall Verdict`.
   - Track B must contain independent open questions + counter-questions, direct answers with anchors, and explicitly marked open points.
   - If a subagent fails or omits a mandatory section, re-prompt it once; if it remains incomplete, report `Review incomplete (<track>)` (forces `OPEN` or `REJECTED`).
2. **Coordinator Verification:** Personally check critical findings from Track A and relevant questions from Track B against the originals; run suitable read-only/local verification checks where appropriate.
3. **Structured Report (Everyday Language):**
   - **Overall Verdict first:** `REJECTED` (`ABGELEHNT`) if at least 1 proven defect exists, `OPEN` (`OFFEN`) if no defect but at least 1 open item or incomplete track/single-context limitation, otherwise `APPROVED` (`ABGENOMMEN`). Also list the models actually used per track.
   - **Errors & Open Points:** Individual bullet points or compact table with exact location (`file:line`) and track (A/B).
   - **Side Findings (Looking Beyond the Core Scope — Mandatory Block):** Always include this section separated from the main verdict (if none exist, explicitly write `No side findings.` / `Keine Nebenbefunde.`).
     - For **on-topic** side findings, decide sensibly whether to fold them in right away or propose them at the end after the main task.
     - For **out-of-scope** side findings, mention them briefly for later AND write them directly into a dedicated side-plan file in the user's designated plan folder (following local storage rules, e.g., `<plan-dir>/side-plan-<date>-<topic>.md` or `nebenplan-<date>-<topic>.md`, never inside the project repository, without secrets and without executing them unasked) — structured self-contained with short context, affected file paths, exact locations, and clear next steps so the user can pick them up directly in a fresh side chat — and link the file in chat. If no local plan folder or filesystem write access is available (such as in Claude web or chat apps), output those out-of-scope items as a clearly separated, copy-ready side-plan block directly in chat instead of guessing a path or writing inside the repository. Reviewer subagents remain strictly read-only.
   - **Passed Checks:** Bundle passed checks concisely by topic at the end, plus a brief next-step recommendation if `REJECTED` or `OPEN`.
