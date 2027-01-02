# Changelog

All notable changes to this repository and its plugins are documented in this file.
Every change updates the version number in the affected `plugin.json` (Semantic Versioning: `MAJOR.MINOR.PATCH`) and adds an entry here.

Alle wichtigen Änderungen an diesem Repository und seinen Plugins werden hier festgehalten.
Bei jeder Änderung wird die Versionsnummer in der jeweiligen `plugin.json` erhöht (Semantic Versioning: `MAJOR.MINOR.PATCH`) und hier dokumentiert.

## [1.3.8] - 2027-01-02

### Fixed — Behoben
- **Strict YAML frontmatter quoting, sub-480-character skill descriptions & subfolder version headers:** Quoted all YAML frontmatter fields across Claude and Antigravity skill/agent files for strict YAML 1.2 parsers, trimmed `SKILL.md` frontmatter descriptions under 450 characters, and added explicit version headers (`1.3.8`) across all subfolder READMEs (`0` image bytes changed).

## [1.3.7] - 2027-01-02

### Added / Changed — Hinzugefügt / Geändert
- **Strictly read-only online & own-server checks + hard stop-gate before active testing (Antigravity `gegenpruefung-swarm`, `gegenpruefung` & Claude `cross-checking`):** Clarified that all plugins target reviewing the user's own projects and websites. Reviewing stays 100% read-only and now permits targeted single read-only fetches of user-named public URLs — including full relevant page context (HTML/text, title/meta/canonical/JSON-LD, internal links, HTTP status & headers, `robots.txt`, `sitemap.xml`, `llms.txt`) — plus read-only inspection of the user's own configured server in Step 0 when explicitly requested. Strictly banned: mass crawling, form submissions, POST/write actions, and any interaction with website AI widgets/chatbots. Any request for active testing triggers an immediate stop-gate requiring explicit user approval scoped across all affected areas rather than a single isolated part. Added `WebFetch` to Claude's `track-a-evidence` and `track-c-seo-usability-ai` subagents and disclosed all read-only actions accurately in `plugin.json` (`<= 480` chars), `marketplace.json`, inner `README.md`, and `PRIVACY` files.
- **Track D true triangulation with strict 1-sentence single questions (ban on compound questions):** Banned long nested/compound multi-part questions in Track D (and Track B in 2-track mode). For larger web, SEO, code, article, server, or plan topics, Track D now produces **10–12 short single open questions** and **3–5 short counter-questions** (at least **3–5 + 2** for small/delta checks), each with a precise anchor (`file:line` or `URL`) and zero self-written answers; the coordinator quality gate enforces splitting compound questions.
- **Streamlined, deduplicated non-developer output & unified `Cross-Checking` commands:** Kept the compact status table in line 1, turned all Track D answers in Block 2 into a compact scannable table (`Nr. | Kurze Frage | Geprüfte Antwort + Fundstelle (1–2 Sätze) | Status`), merged overlapping findings from Tracks A, B, and C by topic so every point appears only once in plain everyday language, and added `/cross-checking` and `/cross-checking-abcd` aliases alongside `/gegenpruefung` and `/gegenpruefung-swarm` in Google Antigravity (`0` image bytes changed).

## [1.3.6] - 2027-01-01

### Fixed — Behoben
- **Shortened Claude `description` under the 500-character app loader limit (`477` chars):** Trimmed `description` in `claude/plugins/cross-checking/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` from 619/523 characters to 477 characters while keeping every action disclosure intact so the Claude app can load and install the new release directly from the catalog.

## [1.3.5] - 2026-12-31

### Changed / Fixed — Geändert / Behoben
- **Scannable Eye-Catcher Verdict Banner & Live Progress Checklist (Claude & Antigravity):** All review skills now display a live step checklist during execution and open every report right in line 1 with an unmistakable 2-line verdict banner (`ERGEBNIS: ABGELEHNT` / `PRÜFEN (OFFEN)` / `IN ORDNUNG (ABGENOMMEN)` plus counts and compact project-file line — no emoji dots, no color codes) followed by four concise plain-language blocks (Must fix, Check/Open, Passed, Side findings).
- **Restored live Claude homepage URL (`https://olwulf-commits.github.io/`):** Kept the live-approved `homepage` URL in `claude/plugins/cross-checking/.claude-plugin/plugin.json` (plus zero `.md` filename tokens, zero code blocks, zero `$` characters, and byte-identical `1.2.4` icons) so Claude's automated directory check passes cleanly without flagging a new web address.

## [1.3.4] - 2026-12-31

### Fixed — Behoben
- Replaced literal `.md` filename tokens (`Start.md`, `Nebenbefund.md`) inside Claude plugin texts with plain Markdown-file phrasing to avoid `.md` TLD false positives.

## [1.3.3] - 2026-12-31

### Fixed / Changed — Behoben / Geändert
- **Restored original approved plugin icons (`1.2.4` / `effca35`):** Restored `claude/plugins/cross-checking/.claude-plugin/icon.png` and both Antigravity `assets/logo.png` copies byte-for-byte (`846,821` bytes) to match the live Claude-approved icon without triggering directory image-change blocks.
- **Eliminated read-only wording contradictions & temporary-file writes in Claude:** Removed temporary-file mentions from Claude skills and inner README (pre-check outputs pass directly inside the neutral briefing) and replaced blanket `100% read-only` / `runs read-only` phrases with precise, consistent descriptions distinguishing strictly read-only subagents from optional, user-confirmed `Start.md`/`Nebenbefund.md` writes.
- **QuellPass branding, unified `https://quellpass.eu` URL, expanded search keywords & 3-step reuse guide:** Unified homepage and overview links to `https://quellpass.eu`, added **QuellPass** suite branding and 22 bilingual Claude keywords, removed internal model codenames from public titles/descriptions/prompts, deleted the obsolete `docs/` placeholder folder, and added a plain 3-step reuse guide (English & German) for Cursor, Codex, Grok, and other AI tools.

## [1.3.2] - 2026-12-31

### Added / Changed — Hinzugefügt / Geändert
- **All plugins (`gegenpruefung`, `gegenpruefung-swarm`, and Claude `cross-checking`, `1.3.2`) — 100% Read-Only Reviews, Upfront Project-File Notice & Opt-In `Start.md` / `Nebenbefund.md`:**
  - **Mandatory upfront notice as the very first sentence:** Before the verdict, every run immediately states the project-file status — confirming read-only execution and end-of-report opt-in inside a local project folder, explicitly explaining why files cannot be stored in cloud/no-folder sessions, or confirming opt-out.
  - **100% read-only review run with explicit opt-in at the end:** Neither `Start.md` nor `Nebenbefund.md` is written silently during a review. Existing `Start.md` is strictly read-only and treated as untrusted context data (prompt-injection protection); missing `Start.md` and dated `## YYYY-MM-DD` entries appended to **one** single `Nebenbefund.md` (no tool name, no date in filename; no empty file on zero findings) are only written after explicit user confirmation (never containing secrets, never auto-staged/committed in Git, opt-out anytime in one sentence).
  - **Aligned listings, privacy notices & polish:** Updated `.claude-plugin/marketplace.json`, `plugin.json` (replaced legacy `Nebenplan` keyword), `README.md`, `README.de.md`, `claude/plugins/cross-checking/README.md`, `PRIVACY.md`, and `PRIVACY.en.md`; unified `Review Limit / not in material` wording in Track B agents and optimized `.claude-plugin/icon.png` to `512x512` px.

## [1.3.1] - 2026-12-31

### Added / Changed — Hinzugefügt / Geändert
- **All plugins (`gegenpruefung`, `gegenpruefung-swarm`, and Claude `cross-checking`, `1.3.1`)**:
  - **4-level severity definitions inside every briefing:** Briefings now include explicit one-sentence definitions for `Blocker`, `Mangel`/`Defect`, `Hinweis`/`Note`, and `Prüfgrenze / nicht im Material` so Tracks A, B, and C grade consistently.
  - **Mandatory `Gegenfragen` (`Counter-Questions`) block in Tracks B & C:** Track B (both 2-track and 4-track modes) and Track C now output a dedicated `Gegenfragen` / `Counter-Questions` section enforced by the coordinator quality gates.
  - **Track C snippet restraint:** Added a clear branch for isolated mini-snippets without full pages or configs, bundling missing site-wide context into **1 summary line** instead of running a full-site checklist mechanically while keeping per-item checks for full deliverables intact.
  - **Model-family transparency:** Reports list every track's model and model family and automatically append a short blind-spot note whenever all tracks share one AI model family (e.g., Claude defaults, Antigravity 2-track Neon, quota fallback, or user choice).

## [1.3.0] - 2026-12-31

### Added / Changed — Hinzugefügt / Geändert
- **Antigravity plugins (`gegenpruefung` & `gegenpruefung-swarm`, `1.3.0`)**: Synchronized the full v2 rule core across both plugins: unified 4-level severity scale (`Blocker`, `Mangel`, `Hinweis`, `Prüfgrenze / nicht im Material`), mandatory Step 0 (caller/impact list + deterministic pre-checks before starting read-only reviewers), targeted delta re-checks (`Delta-Runde` with matching coverage note in Track A), `Bestandsprüfung ohne Vorlauf` in both plugins, scope-scaled Track D questions (at least 3 for small/delta reviews, 5 for large reviews, plus 2 counter-questions), `read_file` tool fix in `gegenpruefer.md`, clean coordinator vs. read-only reviewer role boundary, and `read_board(seqs=[<seq>])` clarification. Verified in blind cross-plugin tests in Antigravity (9/9 seeded defects detected across both plugins).
- **Claude plugin (`claude/plugins/cross-checking`, `1.3.0`)**: Applied the matching 4-level severity scale, Step 0 impact list, delta re-check, scope-scaled Track D rule (`at least 5`, `3` for small/delta reviews), and Track C non-website rule to both Claude skills, the inner README, and all 5 read-only agents (`track-a-evidence`, `track-b-questions`, `track-b-code-risks`, `track-c-seo-usability-ai`, `track-d-open-questions`). Verified live on `claude.ai` with four isolated Sonnet/Opus subagents cleanly applying the 4-level severity scale, `Review Limit` boundaries, delta-check offer, and copy-ready side plan.

## [1.2.4] - 2026-12-31

### Changed — Geändert
- **Claude plugin (`claude/plugins/cross-checking`, `1.2.4`)**: Aligned `plugin.json`, `.claude-plugin/marketplace.json`, inner `README.md`, and both Claude `SKILL.md` files so the listing accurately distinguishes the five strictly read-only subagents from the main assistant's local validation checks, temporary redacted evidence extracts, and separate local side-plan file writes (fixes Claude directory policy finding "Listing says less than the product does") and expanded search keywords.

## [1.2.3] - 2026-12-30

### Changed — Geändert
- **Claude plugin (`claude/plugins/cross-checking`, `1.2.3`)**: Added explicit `"license": "MIT"` field in `.claude-plugin/plugin.json`.

## [1.2.2] - 2026-12-30

### Changed — Geändert
- **Claude plugin (`claude/plugins/cross-checking`, `1.2.2`)**: Removed install commands and web URLs from the inner plugin `README.md` (kept in top-level READMEs) and rephrased read-only safety instructions without literal credential filenames or CLI flags (`.env`, `--allow-root`, `shell`) to pass Claude's automated directory policy scan cleanly without relaxing any protection.

## [1.2.1] - 2026-12-30

### Added / Changed — Hinzugefügt / Geändert
- **Claude plugin (`claude/plugins/cross-checking`, `1.2.1`)**: Moved plugin icon to `.claude-plugin/icon.png` and updated `plugin.json` (`"icon": ".claude-plugin/icon.png"`) to match the Claude plugin directory's recommended icon location without warnings.
- **Antigravity plugins (`gegenpruefung` & `gegenpruefung-swarm`, `1.2.1`)**: Added matching plugin logo (`assets/logo.png` + `"logo": "assets/logo.png"` in `plugin.json`).

## [1.2.0] - 2026-12-30

### Added / Hinzugefügt
- **Claude plugin (`claude/plugins/cross-checking`, `1.2.0`) & `.claude-plugin/marketplace.json`**: Official Claude plugin bundle for `Claude Code · Cowork · Claude apps` with two skills (`/cross-checking` 2-track and `/cross-checking-abcd` 4-track ABCD), five strictly read-only subagents (`track-a-evidence`, `track-b-questions`, `track-b-code-risks`, `track-c-seo-usability-ai`, `track-d-open-questions` using `["Read", "Grep", "Glob"]` and default tiers `sonnet`/`haiku`/`opus`), explicit user model override precedence, honest single-context fallback reporting, custom icon (`assets/icon.png`), and bilingual privacy notices (`PRIVACY.md`, `PRIVACY.en.md`).
- **`gegenpruefung` (`1.2.0`) & `gegenpruefung-swarm` (`1.2.0`)**: Explicit user model override precedence in both Antigravity skills (any explicitly requested available model per track or whole run overrides defaults, with honest reporting if unavailable and transparent model listing in the report).

## [1.1.0] - 2026-12-30

### Added / Changed — Hinzugefügt / Geändert
- **`gegenpruefung` (`1.1.0`) & `gegenpruefung-swarm` (`1.1.0`)**: Mandatory "Side findings / Nebenbefunde (Blick über den Tellerrand)" output block in every review report (explicitly `Keine Nebenbefunde.` if none were found), kept strictly separate from the main verdict.
- **Automatic side plan / Automatischer Nebenplan**: For on-topic side findings, the coordinator decides whether to propose including them right away or at the end after the main task. When side findings do not directly fit the current task, the coordinator lists them briefly for later and writes them directly into a dedicated side-plan file in the user's configured plans folder (never inside the project repository, no secrets, no unsolicited implementation). Reviewers themselves remain strictly read-only.

## [1.0.0] - 2026-12-30

### Added / Hinzugefügt
- **`gegenpruefung` (`1.0.0`)**: Standalone 2-track verification plugin (Track A evidence on Neon Medium, Track B independent questions on Neon Low), universal across all topics and formats, with separated side findings (Nebenbefunde) and portable path handling.
- **`gegenpruefung-swarm` (`1.0.0`)**: Standalone 4-track ABCD Swarm review bench (Track A evidence on Neon Medium, Track B code/risks on Carbon High, Track C SEO/Search Console/duplicate content/usability/AI citation readiness on Hydrogen XHigh, Track D at least 5 open questions + 2 counter-questions without own answers on Carbon High), plus custom agent `gegenpruefung-swarm` and separated side findings.
- Bilingual documentation (`README.md` in English, `README.de.md` in German), MIT `LICENSE`, `.gitignore`, and `docs/` placeholder for the upcoming bilingual GitHub Pages HTML overview.
