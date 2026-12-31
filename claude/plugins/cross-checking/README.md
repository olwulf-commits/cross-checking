# Cross-Checking Plugin for Claude

AI cross-checking with two review modes and five dedicated strictly read-only review subagents:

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
- **Main Assistant — Pre-Checks, Local Validation & Separate Local Files:** Neither mode edits or deletes project files, publishes changes, sends external data, or spends money. Before launching reviewers, the main assistant compiles a Step-0 caller/impact list and runs non-destructive local validation checks (syntax, structured file checks, text search), optionally saving redacted evidence excerpts in the user's designated temporary folder. When out-of-scope side findings arise and a local plans folder is configured, the main assistant writes them directly to a separate local side-plan markdown file (never inside the project repository); without a local plans folder or write access, it prints them as a copy-ready block in chat.

## Key Features

- **4-Level Severity Scale:** Distinguishes `Blocker` and `Defect` (`REJECTED`) cleanly from minor `Note` items and clearly marked `Review Limits / not in material` (which do not falsely block `APPROVED`).
- **Focused Delta Re-Checks:** Follow-up reviews target only fixed items and their direct interfaces instead of re-running everything from scratch.
- **User Model Override:** Tell Claude at any time which model you want for a specific track or the whole run.
- **Mandatory Side Findings & Side Plan:** Every review ends with a separate `Side Findings` block so out-of-scope observations can continue cleanly in a fresh side chat.
- **Honest Single-Context Fallback:** In Claude environments without isolated subagents, the skill explicitly reports the single-context limitation instead of faking independent instances.

## Privacy & License

See the repository's top-level `PRIVACY.en.md`, `PRIVACY.md`, and `LICENSE` (MIT) files for full details.
