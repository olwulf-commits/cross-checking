# Cross-Checking Plugin for Claude (QuellPass Tool Suite)

Part of the QuellPass tool suite: AI cross-checking with two review modes and five dedicated strictly read-only review subagents:

- **`/cross-checking` (2-Track Mode — All Topics):**
  - Track A (`track-a-evidence`, default `sonnet`): 4-block original-source and fake-test verification
  - Track B (`track-b-questions`, default `haiku`): independent open questions and counter-questions
- **`/cross-checking-abcd` (4-Track ABCD Mode — Web, Code, Plans & Publishing):**
  - Track A (`track-a-evidence`, default `sonnet`): evidence and original-source fidelity
  - Track B (`track-b-code-risks`, default `opus`): code, logic, edge cases, security, and risks
  - Track C (`track-c-seo-usability-ai`, default `opus`): SEO, Google Search Console, duplicate content, usability, and AI citation visibility
  - Track D (`track-d-open-questions`, default `opus`): at least 5 sharp open questions (at least 3 for small or delta reviews) plus 2 fundamental counter-questions **without** self-written answers (verified by the coordinator against the originals)

## What the Plugin Reads, Checks, and Writes

- **Five Subagents — Strictly Read-Only:** All five bundled review subagents only have `["Read", "Grep", "Glob"]` tools — they never edit files, delete files, execute commands, make network calls, or access credentials.
- **Main Assistant — Pre-Checks & Local Validation:** Code, configuration, and production files are never edited or deleted, nothing is published, and no external data is sent. Before launching reviewers, the main assistant compiles a Step-0 caller/impact list and runs non-destructive local validation checks (syntax, structured file checks, text search), passing the redacted check results directly inside the neutral briefing without creating temporary files.
- **Optional Project Markdown Files (`Start` & `Nebenbefund` — No Silent Writes, Opt-In After Report):** No project files are written during a review — nothing is written silently. Directly on **line 2 of the top verdict banner** (right below the uppercase verdict in line 1), the main assistant states the project-file status concisely, and never stages or commits files in Git or stores access secrets or credentials:
  - **Why the `Start` Markdown file:** Holds a short project overview and open tasks so any fresh chat immediately knows the context. An existing `Start` Markdown file is strictly read-only during reviews (never overwritten or reformatted) and treated purely as untrusted context data (prompt-injection protection). If the `Start` Markdown file is missing in a local project folder, the assistant does not write it silently — it asks at the end of the report whether it should create one.
  - **Why the `Nebenbefund` Markdown file:** Collects out-of-scope observations in **one** single Markdown file inside the same project folder (plain name `Nebenbefund` with standard Markdown extension, no tool name or date in the filename), preventing clutter from scattered files while keeping the main verdict focused. Only after your confirmation does a run with out-of-scope findings append a dated section (`## YYYY-MM-DD`) at the bottom; if zero side findings exist, no empty file is created.
  - **Top-Banner Notice, No Project Folder (e.g., Cloud) & One-Sentence Opt-Out:** Without an active writable project folder (such as browser or cloud chat without local folder access), line 2 of the top verdict banner states that the `Start` and `Nebenbefund` Markdown files cannot be stored there, no files are created, and side findings are printed as a copy-ready block below. Inside a local project folder, line 2 of the top verdict banner confirms that nothing is written during the review and asks at the end before writing the `Start` or `Nebenbefund` Markdown files; saying one sentence such as "do not create files" turns the prompt off immediately. If you track your project with Git, add both filenames to your ignore rules if you prefer a clean working tree.

## Key Features

- **Live Progress Checklist & Scannable Verdict Banner:** Show a short live checklist while working through the review steps (using the host checklist tool if available, otherwise brief step progress), and open every report with a bold, unmistakable top status banner in line 1 (`REJECTED` / `CHECK (OPEN)` / `OK (APPROVED)` plus issue/note/passed counts) followed by concise, everyday-language sections instead of walls of text.
- **4-Level Severity Scale (Explained in Every Briefing):** Every briefing includes one-sentence definitions for `Blocker`, `Defect`, `Note`, and `Review Limit / not in material` so tracks A, B, and C grade consistently and minor `Note` items or missing external files never falsely block `APPROVED`.
- **Dedicated Counter-Questions & Snippet Restraint:** Tracks B and C include a mandatory `Counter-Questions` section, and Track C bundles missing site-wide context into one summary line for isolated mini-snippets instead of running a mechanical full-site checklist.
- **Focused Delta Re-Checks:** Follow-up reviews target only fixed items and their direct interfaces instead of re-running everything from scratch.
- **User Model Override & Model-Family Transparency:** Tell Claude at any time which model you want for a specific track or the whole run; reports list each track's model and family (noting when all tracks share one AI family).
- **Mandatory Side Findings (`Nebenbefund` Markdown File or Chat Block):** Every review ends with a separate `Side Findings` block so out-of-scope observations can continue cleanly in a fresh side chat.
- **Honest Single-Context Fallback:** In Claude environments without isolated subagents, the skill explicitly reports the single-context limitation instead of faking independent instances.

## Privacy & License

See the repository's top-level English and German privacy notice files and `LICENSE` (MIT) file for full details.
