# Cross-Checking Plugin for Claude

Independent, read-only AI cross-checking with two review modes and five dedicated read-only subagents:

- **`/cross-checking` (2-Track Mode — All Topics):**
  - Track A (`track-a-evidence`, default `sonnet`): 4-block original-source and fake-test verification
  - Track B (`track-b-questions`, default `haiku`): independent open questions and counter-questions
- **`/cross-checking-abcd` (4-Track ABCD Mode — Web, Code, Plans & Publishing):**
  - Track A (`track-a-evidence`, default `sonnet`): evidence and original-source fidelity
  - Track B (`track-b-code-risks`, default `opus`): code, logic, edge cases, security, and risks
  - Track C (`track-c-seo-usability-ai`, default `opus`): SEO, Google Search Console, duplicate content, usability, and AI citation visibility
  - Track D (`track-d-open-questions`, default `opus`): at least 5 sharp open questions plus 2 fundamental counter-questions **without** self-written answers (verified by the coordinator against the originals)

## Key Features

- **User Model Override:** Tell Claude at any time which model you want for a specific track or the whole run.
- **Mandatory Side Findings & Side Plan:** Every review ends with a separate `Side Findings` block; out-of-scope observations are saved cleanly for a fresh side chat without modifying project files.
- **Strictly Read-Only Reviewers:** All five bundled subagents only have `["Read", "Grep", "Glob"]` tools — no file edits, no command execution, no network calls, and no access to credentials.
- **Honest Single-Context Fallback:** In Claude environments without isolated subagents, the skill explicitly reports the single-context limitation instead of faking independent instances.

## Privacy & License

See the repository's top-level `PRIVACY.en.md`, `PRIVACY.md`, and `LICENSE` (MIT) files for full details.
