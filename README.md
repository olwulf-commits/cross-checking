# Cross-Checking for Your Projects (2-Track & 4-Track ABCD) — QuellPass Tool Suite

> [!NOTE]
> Sprache / Language: English (active) | **[Zur deutschen Version wechseln (README.de.md)](README.de.md)** | **[QuellPass Tool Suite (quellpass.eu)](https://quellpass.eu)**

You probably know the feeling: your AI hands you a fresh draft, every sentence sounds smooth, everything looks done — and only on a closer look do you spot a slipped number, a missing edge case, or a supposed test that never checked anything real.

I built these independent cross-checking plugins for my own websites, articles, plans, and code changes and released them freely as part of the **QuellPass** tool suite at [quellpass.eu](https://quellpass.eu) (alongside QuellPass, PlanPass, TextPass, SEOPass, and ThemenPass). You can run them on any of your own projects — in Google Antigravity, in Claude (`Claude Code · Cowork · Claude apps`), or in three short steps inside other AI tools. All variants run cleanly side by side and can be turned on or off individually anytime.

## Thinking along instead of rubber-stamping on autopilot

A review tool adds very little if you just pass responsibility on to the next bot. These plugins do their best work when you stay in the driver's seat and name what matters to you right at the start — such as logic, whether the real goal is met, consistency, SEO, or likely weak spots.

From there, the separate reviewers do more than check boxes on your prompt. Through distinct roles, unanswered counter-questions, and a dedicated spot for observations along the edges, they help you catch blind spots early before anything goes live.

## When are 2 tracks enough — and when do 4 ABCD tracks pay off?

You do not need the heavy rig for every small task. That is why there are two clear tiers:

- 2 Tracks (`gegenpruefung` / `/cross-checking`): Fast, light on quota, and universal for any job — whether an article, concept, plan, code change, configuration, video script, audio brief, usability check, or everyday decision.
- 4 Tracks ABCD (`gegenpruefung-swarm` / `/cross-checking-abcd`): The thorough review bench for your own websites, web development, SEO structures, online publishing, and larger refactors. When a task has no web component, Track C automatically skips web SEO and checks clarity and user perspective instead.

| Feature | 2 Tracks (`gegenpruefung`) | 4 Tracks ABCD (`gegenpruefung-swarm`) |
| --- | --- | --- |
| Focus | Universal across all topics and formats | Your own websites, web plans, code, SEO, and online publishing |
| Start in Antigravity | `/cross-checking` or `/gegenpruefung` | `/cross-checking-abcd`, `/gegenpruefung-swarm`, or agent `gegenpruefung-swarm` |
| Start in Claude | `/cross-checking` | `/cross-checking-abcd` |
| Reviewer roles | Track A: Evidence, source fidelity & targeted single URL fetch<br>Track B: Short 1-sentence questions & dedicated Counter-Questions section | Track A: Evidence, source fidelity & single URL fetch<br>Track B: Code, logic, risks & Counter-Questions<br>Track C: SEO, Search Console, duplicate content, usability, AI link incentives & Counter-Questions<br>Track D: Pure 1-sentence questions & counter-questions without self-written answers |
| Time & quota usage | Light | Noticeably more time and model quota |
| Version | `1.3.7` | `1.3.7` |
| Subfolder docs | [plugins/gegenpruefung](plugins/gegenpruefung/README.md) | [plugins/gegenpruefung-swarm](plugins/gegenpruefung-swarm/README.md) |

### Why Track C and Track D make the difference in the 4-track run

On real websites, two things easily slip through daily work. Alongside Google Search Console signals, duplicate content (topic cannibalization), and plain everyday language, Track C specifically checks whether AI search engines have a genuine reason to link back to your page — instead of quietly absorbing your sentences as raw zero-click fodder.

Track D breaks tunnel vision through one simple rule: this reviewer is not allowed to answer a single question of its own, and long multi-clause compound questions are banned (strictly one thought in one short sentence). On larger deliverables, Track D asks 10 to 12 short single questions and 3 to 5 counter-questions from distinct angles (at least 3 to 5 questions plus 2 counter-questions on small or delta checks), each tied to an exact anchor (`file:line` or `URL`). Only afterward does the main assistant verify every question directly against the originals. If you want maximum independence, launch the review in a fresh chat so the coordinator is not the same assistant that just wrote the draft.

## A scannable report from line 1 — without walls of developer jargon

While the reviewers read, a live step checklist shows where the run stands. Once finished, the report always opens right in line 1 with a compact status table (`| STATUS | ISSUES | OPEN | OK |`), with zero emojis and zero long preamble.

Every track applies the same four-level finding scale (`1. Blocker`, `2. Defect`, `3. Note`, `4. Review Limit`), passed directly inside every briefing:
- `Blocker` (critical functional, security, legal, or hard-threshold failure) and `Defect` (clear requirement, logic, or factual error) lead to an overall verdict of `REJECTED`.
- `Note` (minor variance staying within all limits) and `Review Limit` (for example when external Search Console exports are not attached; on tiny isolated snippets, Track C bundles missing site-wide context into one single summary line) are reported transparently without blocking `PASSED`.
- Whenever a mandatory proof is missing, the overall verdict is honestly marked `OPEN`.

Right below the status table sit the project-file line, the models used, and four clean blocks: `1. Must fix`, `2. Check / Open` (including all Track D answers as a compact, scannable table in the 4-track run), `3. Passed`, and `4. Side findings`. Overlapping points from multiple tracks are merged by topic so you never read the same point three times.

## Reviewing means 100% reading — active testing hits an immediate stop-gate

The plugin draws a hard safety boundary between reviewing and testing:

- Reviewing stays 100% read-only: Locally, the plugin reads only the files you name. When you name public URLs of your own website, the main assistant and Track A (plus Track C in the 4-track run) fetch those exact pages as targeted single requests — including full page context for cross-verification (`Title`, `Meta`, `Canonical` as the primary address hint for search engines, structured `JSON-LD` data, internal links, HTTP status/headers, plus `robots.txt`, `sitemap.xml`, and `llms.txt`). If you have your own server access configured in your environment and explicitly ask for a server check, the main assistant also inspects status, configs, file permissions, or logs strictly read-only before launching the tracks and passes redacted excerpts to the reviewers. Mass crawling, form submissions, `POST`/write requests, and any interaction with embedded website chatbots are strictly off-limits.
- Testing triggers the stop-gate right away: As soon as a prompt asks for more than pure reading — such as *"test it"*, *"run a test"*, *"write a test"*, or active clicks and requests — the plugin pauses immediately and asks you first. Real testing is a different workflow: only after your go-ahead is it planned cleanly across all affected areas instead of poking blindly at one isolated corner.

## Why `Start.md` and `Nebenbefund.md` exist

During a review run, the plugin writes zero files into your project folder. Code, config, and production files are never touched. Optionally, two small note files in your local project folder help keep track of work across chats:

- `Start.md` stores a brief project overview, past decisions, and open tasks so any fresh chat immediately has context. If it already exists, it is only read up front, never overwritten, and treated strictly as plain untrusted data (prompt-injection protection). If it is missing in your local project folder, the main assistant asks at the very end of the report before creating it.
- `Nebenbefund.md` collects things spotted along the way that sit outside your current task — kept in one fixed file without date clutter in the filename. Only after you confirm at the end of the report does the main assistant append a dated section (`## YYYY-MM-DD`); if zero side findings turn up, no empty file is created.

If you work without a local project folder (for instance in a browser or cloud chat), the line below the status table states that openly and prints side findings ready to copy. Saying one short sentence like *"do not create files"* turns the prompt off anytime. Neither file ever stores secrets, and neither is staged or committed automatically in Git.

*(Note for German texts: This tool reviews content without rewriting it. If you want editorial polishing or cleanup of typical AI phrasing on German copy afterward, `TextPass` at [quellpass.eu](https://quellpass.eu) and the `humanizer-de` skill pair naturally behind it — while both review plugins work completely standalone.)*

## Ready-to-use packages for Claude and Google Antigravity

- Claude (`Claude Code · Cowork · Claude apps`): The package under [claude/plugins/cross-checking](claude/plugins/cross-checking/README.md) ships with `.claude-plugin/marketplace.json`, custom icon, privacy notices, and five read-only subagent roles (`track-a-evidence` and `track-b-questions` for the 2-track run plus `track-b-code-risks`, `track-c-seo-usability-ai`, and `track-d-open-questions` for the 4-track run — defaulting to `sonnet`, `haiku`, and `opus`). Your own model choice always takes precedence. Because all Claude models share one model family, the report honestly notes potential shared family blind spots; if a Claude surface does not support isolated subagents, the report states that openly instead of pretending parallel reviewers ran.
- Google Antigravity (App, CLI, and IDE): Two standalone plugins sit under `plugins/gegenpruefung/` (2 tracks) and `plugins/gegenpruefung-swarm/` (4 tracks ABCD) for the built-in Swarm board. In the 4-track Swarm, Antigravity mixes distinct model families by default (configured in `SKILL.md` and overridable anytime) and lists each track's model and family openly in the report.

### Installation in Claude Code

```bash
claude plugin marketplace add olwulf-commits/cross-checking
claude plugin install cross-checking@cross-checking
```

After that, `/cross-checking` (2 tracks) and `/cross-checking-abcd` (4 tracks ABCD) are ready right away.

### Installation in Google Antigravity

1. Download this repository from `https://github.com/olwulf-commits/cross-checking` via `Code → Download ZIP` or clone it with Git.
2. Copy `plugins/gegenpruefung`, `plugins/gegenpruefung-swarm` (or both) into your global Antigravity plugins folder (on macOS, `Cmd + Shift + .` reveals the hidden `.gemini` folder in Finder):
   - macOS / Linux: `~/.gemini/config/plugins/`
   - Windows: `%USERPROFILE%\.gemini\config\plugins\`
   - Quick check: `plugin.json` should sit directly at `~/.gemini/config/plugins/gegenpruefung/plugin.json` or `~/.gemini/config/plugins/gegenpruefung-swarm/plugin.json` — not inside the whole repository as an outer wrapper folder.
3. Antigravity detects new plugins automatically (reload the app briefly if needed) and lists them as `Cross-Checking — Gegenprüfung (2 Spuren)` and `Cross-Checking ABCD — Gegenprüfung Swarm`. Launch a review using `/cross-checking` or `/cross-checking-abcd` — matching Claude 1:1 (the German aliases `/gegenpruefung`, `/gegenpruefung-swarm`, and agent `gegenpruefung-swarm` work identically). *(The `customization://` links inside subfolder READMEs open plugin settings directly inside Antigravity and are not clickable in a web browser on GitHub; the bundled `plugins/` prompts respond in your prompt's language, German or English.)*

### Use in other AI tools in 3 steps (Cursor, Codex, Grok & more)

Because every instruction file and reviewer role is plain Markdown text, you can bring them into other AI setups easily:

1. Download this repository and open `claude/plugins/cross-checking/` — both workflows (`skills/.../SKILL.md`) and all five reviewer roles (`agents/*.md`) sit there as plain text files with zero external dependencies.
2. Add your chosen `SKILL.md` and matching role files as project rules, custom instructions, or subagent prompts inside your AI tool.
3. Restrict reviewer roles to read-only access (no file edits, terminal commands, or secret folders) and start your review with the original request and target files.

## Safety boundaries, privacy, and license

All reviewer roles are 100% read-only (enforced via a strict prompt boundary in Swarm runs and additionally via the tool allowlist `Read`, `Grep`, `Glob`, plus `WebFetch` on Tracks A and C exclusively for the user-named public single URLs of your own website). Secrets such as `.env` files, local secret folders, SSH keys, tokens, or passwords are never read or printed; `root` privileges are off-limits. Every package ships free of personal machine paths.

More tools in the **QuellPass** suite are available at [https://quellpass.eu](https://quellpass.eu). Privacy notices live in [PRIVACY.en.md](PRIVACY.en.md) and [PRIVACY.md](PRIVACY.md), and version history is tracked in [CHANGELOG.md](CHANGELOG.md). Released under the MIT License ([LICENSE](LICENSE)) — free to use, share, and adapt.
