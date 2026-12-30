# Cross-Checking Plugin for Claude (`Claude Code · Cowork · Claude apps`)

Independent, read-only AI cross-checking with two review modes and dedicated read-only subagents:

- **`/cross-checking` (2-Track Mode — All Topics):**
  - Track A (`track-a-evidence`, default `sonnet`): 4-block original-source & fake-test verification
  - Track B (`track-b-questions`, default `haiku`): independent open questions & counter-questions
- **`/cross-checking-abcd` (4-Track ABCD Mode — Web, Code, Plans & Publishing):**
  - Track A (`track-a-evidence`, default `sonnet`): evidence & original-source fidelity
  - Track B (`track-b-code-risks`, default `opus`): code, logic, edge cases, security & risks
  - Track C (`track-c-seo-usability-ai`, default `opus`): SEO, Google Search Console, duplicate content, usability & AI citation visibility
  - Track D (`track-d-open-questions`, default `opus`): at least 5 sharp open questions + 2 fundamental counter-questions **without** self-written answers (verified by the coordinator against the originals)

## Key Features

- **User Model Override:** Tell Claude at any time which model you want for a specific track or the whole run (e.g., "use Sonnet for Track C" or any other available Claude model).
- **Mandatory Side Findings & Side Plan:** Every review ends with a separate `Side Findings` block; out-of-scope observations are saved to a dedicated local side-plan file without modifying project files.
- **Strictly Read-Only Reviewers:** All five bundled subagents only have `["Read", "Grep", "Glob"]` tools — no `Bash`, no `Write`, no `Edit`, no network calls, and no secrets access.
- **Honest Single-Context Fallback:** In Claude environments without isolated subagents, the skill explicitly reports the single-context limitation instead of faking independent instances.

## Installation (Claude Code)

```bash
claude plugin marketplace add olwulf-commits/cross-checking
claude plugin install cross-checking@cross-checking
```

## Privacy & License

- Privacy Notice: [PRIVACY.en.md](https://github.com/olwulf-commits/cross-checking/blob/main/PRIVACY.en.md) | [PRIVACY.md](https://github.com/olwulf-commits/cross-checking/blob/main/PRIVACY.md)
- License: MIT
- Homepage: https://olwulf-commits.github.io/
