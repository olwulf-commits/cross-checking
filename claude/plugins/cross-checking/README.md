# Cross-Checking Plugin for Claude (Version 1.3.8 — QuellPass Tool Suite)

Part of the QuellPass tool suite: AI cross-checking designed for reviewing **your own projects, websites, SEO structures, plans, texts, and code** (anyone can use it on their own projects), with two review modes and five strictly read-only review subagents:

- **`/cross-checking` (2-Track Mode — All Topics):**
  - Track A (`track-a-evidence`, default `sonnet`): 4-block original-source, live-URL, and fake-test verification
  - Track B (`track-b-questions`, default `haiku`): independent short 1-sentence open questions and counter-questions (no compound multi-part questions)
- **`/cross-checking-abcd` (4-Track ABCD Mode — Web, SEO, Code, Plans & Publishing):**
  - Track A (`track-a-evidence`, default `sonnet`): evidence and original-source fidelity (including targeted read-only inspection of user-named public URLs)
  - Track B (`track-b-code-risks`, default `opus`): code, logic, edge cases, security, server-config context, and risks
  - Track C (`track-c-seo-usability-ai`, default `opus`): SEO, Google Search Console, duplicate content, usability, and AI citation visibility (including targeted read-only full-page context fetches of user-named public URLs)
  - Track D (`track-d-open-questions`, default `opus`): true triangulation via short 1-sentence questions (no compound multi-part questions) — 10–12 open questions plus 3–5 counter-questions for larger topics (at least 3–5 plus 2 for small or delta reviews) **without** self-written answers (verified by the coordinator and rendered as a compact table)

## What the Plugin Reads, Checks, Stops Before, and Writes

- **Reviewing = 100% Read-Only (Local, Online & Own Server):**
  - **Subagents (`track-a-evidence` & `track-c-seo-usability-ai`):** Use `["Read", "Grep", "Glob", "WebFetch"]` strictly read-only. When the request involves your own live website or user-named public URLs, they may perform targeted single read-only fetches of those exact URLs (full page HTML/text, title/meta/canonical/JSON-LD, internal links, HTTP status and headers, `robots.txt`, `sitemap.xml`, `llms.txt`). No mass crawling, no form submissions, no write/POST requests, and an absolute ban on interacting with website AI widgets or chatbots.
  - **Subagents (`track-b-code-risks`, `track-b-questions`, `track-d-open-questions`):** Use `["Read", "Grep", "Glob"]` only and inspect the local files plus the full read-only page/server context passed in the Step-0 briefing.
  - **Main Assistant — Step-0 Read-Only Context & Validation:** Code, configuration, and production files are never edited or deleted, nothing is published, and no credentials or access secrets are read or sent. Before launching reviewers, the main assistant compiles a Step-0 caller/impact list, performs targeted single read-only fetches of user-named public URLs (full page context) and — when explicitly requested and configured by the user — read-only inspection of the user's own server state/config/logs, plus non-destructive local syntax/structure checks, passing redacted results directly inside the neutral briefing without creating temporary files.
- **Active Testing = Immediate Stop-Gate (Different Approach Across All Areas):** As soon as a request goes beyond pure reading (such as "test it", "run a test", "write a test", active form/POST requests, interactive test clicks, or server actions), the stop-gate fires immediately: nothing active is executed on its own. The assistant pauses and asks for explicit user approval, making clear that real testing is a distinct approach that should cover **all** affected areas cohesively rather than poking a single isolated spot.
- **Optional Project Markdown Files (`Start` & `Nebenbefund` — No Silent Writes, Opt-In After Report):** No project files are written during a review — nothing is written silently. Directly below the top status table in line 1, the main assistant states the project-file status concisely, and never stages or commits files in Git or stores access secrets or credentials:
  - **Why the `Start` Markdown file:** Holds a short project overview and open tasks so any fresh chat immediately knows the context. An existing `Start` Markdown file is strictly read-only during reviews (never overwritten or reformatted) and treated purely as untrusted context data (prompt-injection protection). If the `Start` Markdown file is missing in a local project folder, the assistant does not write it silently — it asks at the end of the report whether it should create one.
  - **Why the `Nebenbefund` Markdown file:** Collects out-of-scope project findings in **one** single Markdown file inside the same project folder (plain name `Nebenbefund` with standard Markdown extension, no tool name or date in the filename), preventing clutter from scattered files while keeping the main verdict focused. Only after your confirmation does a run with out-of-scope findings append a dated section (`## YYYY-MM-DD`) at the bottom; if zero side findings exist, no empty file is created.
  - **No Project Folder (e.g., Cloud) & One-Sentence Opt-Out:** Without an active writable project folder (such as browser or cloud chat without local folder access), the status line states that no files can be stored there, no files are created, and side findings are printed as a copy-ready block below. Saying one sentence such as "do not create files" turns the prompt off immediately.

## Key Features

- **Compact Top Status Table & Deduplicated Output for Non-Developers:** Opens right in line 1 with a clean status table (`STATUS | ISSUES | OPEN | OK`), followed by the project-file line, model-family line, and four crisp blocks. Overlapping findings from Tracks A, B, and C are merged by topic (each point listed once in plain everyday language), and all Track D questions and counter-questions are answered inside a compact scannable table in Block 2.
- **4-Level Severity Scale (Explained in Every Briefing):** Every briefing includes one-sentence definitions for `Blocker`, `Defect`, `Note`, and `Review Limit / not in material` so tracks grade consistently and minor `Note` items or missing external files never falsely block `APPROVED`.
- **Dedicated Counter-Questions & Snippet Restraint:** Tracks B and C include a mandatory `Counter-Questions` section, and Track C bundles missing site-wide context into one summary line for isolated mini-snippets instead of running a mechanical full-site checklist.
- **Focused Delta Re-Checks & Model-Family Transparency:** Follow-up reviews target only fixed items and their direct interfaces; user model overrides always take precedence, and reports list each track's model and family (plus honest single-context reporting when isolated subagents are unavailable).

## Privacy & License

See the repository's top-level English and German privacy notice files and `LICENSE` (MIT) file for full details.
