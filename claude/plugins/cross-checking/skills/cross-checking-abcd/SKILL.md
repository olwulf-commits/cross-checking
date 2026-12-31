---
name: cross-checking-abcd
description: Independent 4-track ABCD cross-checking tailored for web development, websites, web plans, and online publishing. Runs four strictly read-only review subagents (A evidence, B code & risks, C SEO/Search Console/duplicate content/usability/AI visibility, D at least 5 open questions — 3 for small or delta checks — plus 2 unanswered counter-questions), runs local validation checks, and writes out-of-scope side findings to a separate local side-plan file (or chat block).
---

# Cross-Checking ABCD (4-Track Review Bench with Read-Only Subagents)

Use this skill for high-stakes web development, websites, web plans, online publishing, plugins, and complex deliverables where four distinct specialist perspectives pay off. It is designed for active back-and-forth work between human and AI — not blind approval.

Respond in the same language as the user's request (German or English). Existing local project and storage rules continue to apply. Recommended dosing: use `planpass-check` for fast 4-question checks, 2-track `cross-checking` for standard deliverables, and this 4-track `cross-checking-abcd` once before release on complex/web work. For follow-up reviews (Round 2), run a focused **delta re-check** covering only fixed blockers/defects and their direct interfaces.

**Mandatory 4-Level Severity Scale (all tracks):** `Blocker` (functional/security/legal/threshold break -> `REJECTED`), `Defect` (`Mangel`, clear requirement/logic/factual error -> `REJECTED`), `Note` (`Hinweis`, minor uncritical variance within limits -> does NOT block `APPROVED`), `Review Limit / not in material` (`Prüfgrenze`, external data or non-executable check -> does NOT block `APPROVED` if no mandatory proof is missing).

## Step 0 — Deterministic Pre-Checks & Impact Caller List (Before Spawning Reviewers)

Before launching the four read-only reviewers, the coordinator gathers hard facts for the briefing:
- **Impact & Caller List (for code, CSS, templates, configs, plugins):** Run a quick project-wide search (`Grep`/`Glob`) listing which other files, templates, pages, plugins, or cross-cutting areas (SEO, mobile, print, tracking, security) reference modified functions, classes, or keys, and include that list in the briefing so Tracks B and C check real cross-file side effects instead of guessing.
- **Measurable Pre-Checks:** Save syntax checks, SHA256 hashes, contrast math, link/sitemap checks, or unit-test outputs as raw evidence files in the designated temporary folder (never inside the project repository).

## Step 1 — Prepare a Neutral Briefing

Create a factual, neutral briefing without self-praise, expected answers, or secrets:
- **Goal:** 1 sentence in everyday language (purpose and audience).
- **Target:** Exact file paths of all deliverables to review.
- **Original Request & Sources:** Verbatim user request (including clarifications) plus all relevant comparison sources (HTML/text files, configs, `robots.txt`, `sitemap.xml`, Search Console exports if available).
- **Creation Trace:**
  - For freshly produced results: honest factual list (attempts, assumptions, open points) — if missing, state `Creation trace not recorded` (results in `OPEN`).
  - For standalone reviews of existing files or fresh chats without prior draft history: explicitly state `Baseline review without prior draft history` (does not block `APPROVED`).
- **Impact List (Step 0) & Evidence:** Project-wide caller/impact list (for code/CSS/config), raw logs, diffs, or redacted excerpts stored in the user's designated temporary folder (never inside the project repository; never pass credential or environment files, secret folders, private keys, or unredacted access secrets).
- **Mandatory 4-Level Severity Explanation (in every briefing for all 4 tracks):** Always include not just the level names, but the one-sentence definition of each level inside every briefing: `Blocker` = functional, security, data-integrity, or legal bug or hard threshold breach (forces `REJECTED`); `Defect` (`Mangel`) = clear requirement, logic, structure, or factual error (forces `REJECTED`); `Note` (`Hinweis`) = minor uncritical variance staying within all limits (does NOT block `APPROVED`); `Review Limit / not in material` (`Prüfgrenze`) = external data or non-executable check (does NOT block `APPROVED` if no mandatory proof is missing).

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
  3. `track-c-seo-usability-ai` — SEO, Google Search Console, duplicate content, usability, cross-area impact (using Step 0 list) & AI citation visibility (for isolated mini-snippets without full pages/configs: bundle missing site-wide context in **1 summary line**; for non-web local tools/plugins: mark web SEO `not applicable`)
  4. `track-d-open-questions` — At least 5 sharp open questions (at least 3 for small/delta checks) + at least 2 fundamental counter-questions **without** any self-written answers
- **If the current Claude environment cannot spawn isolated subagents (e.g., single-context chat):** Never pretend that four independent instances ran. Explicitly state at the top of your report: `Single-context limitation: This Claude environment does not support isolated subagents; the four ABCD tracks were executed sequentially in one context.` Work through Tracks A, B, C, and D cleanly in order (generating Track D's unanswered questions before checking them), and recommend Claude Code or a fresh second chat for true multi-instance separation.

## Step 3 — Return Gates, Coordinator Verification & Output

1. **Quality Gates (re-prompt once if a mandatory item is missing; otherwise mark `Review incomplete (<track>)`):**
   - **Track A:** All 4 blocks, `Coverage`, individual findings with `file:line` and severity (`Blocker` / `Defect` / `Note` / `Review Limit`), `Overall Verdict`.
   - **Track B & C:** Independent open questions, a clearly separated **`Counter-Questions`** (`Gegenfragen`) section before `Side Findings`, concrete anchors (`file:line`), cross-file impact analysis (using Step 0 list), and explicit `Review Limit / not in material` (bundled as 1 summary line for isolated mini-snippets in Track C) or `not applicable` markers. Re-prompt once if the `Counter-Questions` section is missing.
   - **Track D:** At least **5 open questions** (at least **3** for small, focused changes or delta re-checks) and at least **2 fundamental counter-questions** with anchors — and **zero** self-written answers.
2. **Coordinator Verification at the Original:**
   - Verify critical findings (`Blocker`/`Defect`) from Tracks A, B, and C directly against the original files and run practical read-only checks (syntax, JSON/XML validation, grep scans) where appropriate.
   - Check and answer **every single question and counter-question from Track D** directly against the original files with concrete evidence (or honestly mark `Review Limit / not in material` or `open` with reason).
3. **Structured Report (Everyday Language, 4-Level Severity Scale):**
   - **Overall Verdict first:**
     - `REJECTED` (`ABGELEHNT`) if at least 1 proven `Blocker` or `Defect` (`Mangel`) exists.
     - `OPEN` (`OFFEN`) if 0 blockers/defects exist, but at least 1 mandatory proof is missing (`open`), a track failed, or a single-context limitation applies.
     - `APPROVED` (`ABGENOMMEN`) otherwise — pure `Notes` (`Hinweise` within all limits) and clearly labeled `Review Limits / not in material` (`Prüfgrenzen`) are reported transparently and do **not** block `APPROVED`.
     - State transparently which model ran on each track **together with its model family**. Whenever all tracks ran within the same model family (which is the default in Claude across `sonnet` and `opus`, or after a fallback/user choice), automatically add one short sentence: `Note on independence: All tracks ran in isolated contexts, but within the same model family; shared blind spots remain possible, so consider a second check from another AI family for high-stakes decisions.`
   - **Blockers, Defects & Mandatory Open Points:** Individual items with `file:line`, severity, and track (A/B/C/D) — cleanly separated from harmless `Notes` and `Review Limits`.
   - **Cross-File Impact Overview (for code/CSS/templates):** Concise summary of which other files or areas are affected (from Step 0 + Tracks B/C).
   - **Verified Track D Questions & Counter-Questions:** Each question paired with your evidence-backed short answer.
   - **Side Findings (Looking Beyond the Core Scope — Mandatory Block):** Always include this section cleanly separated from the main verdict (if none exist, explicitly write `No side findings.` / `Keine Nebenbefunde.`). Keep legacy technical debt strictly out of small tasks:
     - For **out-of-scope or legacy** side findings, mention them briefly for later AND write them directly into a dedicated side-plan file in the user's designated plan folder (following local storage rules, e.g., `<plan-dir>/side-plan-<date>-<topic>.md` or `nebenplan-<date>-<topic>.md`, never inside the project repository, without secrets and without unasked execution) — structured self-contained with short context, affected file paths, exact locations, and clear next steps so the user can pick them up directly in a fresh side chat — and link the file in chat. If no local plan folder or filesystem write access is available (such as in Claude web or chat apps), output those out-of-scope items as a clearly separated, copy-ready side-plan block directly in chat instead of guessing a path or writing inside the repository. All reviewer subagents remain strictly read-only.
   - **Passed Checks & Next Step:** Bundle passed checks concisely by topic and end with a short recommendation (delta re-check) if `REJECTED` or `OPEN`.
