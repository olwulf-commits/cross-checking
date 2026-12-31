# Cross-Checking Plugins (2-Track & 4-Track ABCD Swarm) — QuellPass Tool Suite

> [!NOTE]
> Sprache / Language: English (active) | **[Zur deutschen Version wechseln (README.de.md)](README.de.md)** | **[QuellPass Tool Suite (quellpass.eu)](https://quellpass.eu)**

An AI draft often reads smoothly even when a number slipped, an edge case is missing, or a test checks too little. That is where these standalone review plugins — part of the **QuellPass** tool suite (alongside QuellPass, PlanPass, and TextPass at [quellpass.eu](https://quellpass.eu)) — help for Google Antigravity and Claude. They are not an autopilot for rubber-stamping results, but a tool for genuine back-and-forth work between human and AI. All variants run happily side by side and can be switched on or off individually at any time.

## Working together instead of flying blind

These plugins shine when you stay actively engaged with the topic. Naming your own focus areas up front — such as logic, consistency, purpose, whether the goal is actually met, SEO, or weak spots — keeps you in the driver's seat and sharpens control.

At the same time, the reviewers do not stop at answering your narrow prompt. Through separate angles, unanswered counter-questions, and a mandatory side-findings section, they help you look beyond the immediate task. When side findings do not directly belong to the current topic, they can be collected — after your confirmation — in one single project file `Nebenbefund.md` (appended with the current date), keeping the main verdict clean and the current task focused.

## Why `Start.md` and `Nebenbefund.md` exist (no silent writes, opt-in after report)

No project files are written during a review — nothing is written silently. As the **very first sentence** at the top of every response (before the verdict), the main assistant explains the project-file status clearly (code, configuration, and production files remain untouched; all reviewers operate strictly read-only):

- **Why `Start.md`:** Captures a concise project overview and open tasks so any fresh chat immediately knows the context. An existing `Start.md` is only read — never overwritten — and treated strictly as untrusted context data (prompt-injection protection). If `Start.md` is missing in a local project folder, the assistant asks at the end of the report before creating it.
- **Why `Nebenbefund.md`:** Collects out-of-scope project findings in **one** single file with no tool name and no date in the filename. Only after your confirmation does a run with out-of-scope findings append a new dated section (`## YYYY-MM-DD`) at the bottom; if zero findings occur, no empty file is created.
- **Upfront notice, no project folder (e.g., cloud) & one-sentence opt-out:** If no active writable project folder exists (such as browser or cloud chat), the very first sentence states clearly that files cannot be stored there, nothing is created, and side findings appear as a copy-ready block below. Inside a local project folder, the assistant asks at the end before writing anything; saying one sentence such as "do not create files" disables the prompt anytime. Neither file ever stores secrets, and neither is staged or committed automatically in Git (add them to `.gitignore` if preferred).

## Which plugin fits which job?

Both plugins have a clear role so you can pick the right tool for the task at hand:

- **`gegenpruefung` (2 Tracks) — universal for anything:** Works across any everyday topic or format, whether texts, articles, plans, code, configs, video, audio, music, speech, usability, or general drafts.
- **`gegenpruefung-swarm` (4 Tracks ABCD) — built especially for web projects:** Focused primarily on web development, website projects, web plans, and online publishing — ideal before a theme refactor, new features, plugins, or key articles (for non-web tasks, Track C cleanly skips the SEO checks).

| Feature | `gegenpruefung` (2 Tracks) | `gegenpruefung-swarm` (4 Tracks ABCD) |
| --- | --- | --- |
| Focus | Universal for all topics and formats | Web development, web plans, websites, and online publishing |
| How to start | `/gegenpruefung` | `/gegenpruefung-swarm` or custom agent `gegenpruefung-swarm` |
| Review tracks | Track A (evidence), Track B (general open questions & counter-questions) | Track A (evidence), Track B (code & risks), Track C (SEO, Search Console, usability & AI citation readiness), Track D (at least 5 questions, 3 for small/delta reviews + 2 counter-questions without answers) — mixed model families by default |
| Resource usage | Light | Noticeably more time and quota |
| Version | `1.3.3` | `1.3.3` |
| Details | [plugins/gegenpruefung](plugins/gegenpruefung/README.md) | [plugins/gegenpruefung-swarm](plugins/gegenpruefung-swarm/README.md) |

## Plain language, side findings, and Tracks C and D

Both plugins are made not just for developers, but for anyone who wants to truly understand and verify AI output. Every review opens with an upfront project-file status sentence followed by a clear overall verdict (`ABGENOMMEN`, `ABGELEHNT`, or `OFFEN`), lists individual findings with exact file and line locations, always includes a separate "Side findings" block (asking at the end before appending off-topic items with today's date to `Nebenbefund.md` in a local project folder, or printing a copy-ready chat block without a folder / when opted out), and wraps up by grouping everything that already checks out.

Inside `gegenpruefung-swarm`, Track C and Track D look out for things that easily slip past everyday reviews. On web and content work, Track C checks SEO, Google Search Console signals, duplicate content and topic cannibalization, usability, and AI readability. The goal is simple: structure pages so AI systems link back to the source instead of quietly pulling raw facts without sending readers.

Track D follows one simple rule: it leaves every question intentionally unanswered. Instead, it gathers at least five open questions (at least three for small or delta reviews) and at least two fundamental counter-questions. That makes the difference. Because the model cannot talk itself into comfortable answers, those questions often land right on the real blind spots. Only afterward does the coordinator walk through each question directly against the originals. If you want maximum independence, launch `gegenpruefung-swarm` from the agent menu in a fresh chat so the coordinator is not the same agent that just wrote the draft.

## Companion tools for German texts

Both plugins review content without rewriting it themselves. When German copy needs editorial polishing or cleanup of typical AI phrasing, `/textpass` and `/humanizer-de` pair nicely with them. Both cross-checking plugins stay independent and work on their own at any time.

## Native for Google Antigravity and Claude (`Claude Code · Cowork · Claude apps`)

This repository now ships ready-to-use plugins for both environments:

- **Google Antigravity (App, CLI, and IDE):** Two separate plugins under `plugins/gegenpruefung/` (2 tracks) and `plugins/gegenpruefung-swarm/` (4 tracks ABCD) using custom agents and the built-in Swarm board. While `gegenpruefung-swarm` mixes distinct model families by default (configured inside `SKILL.md`), both plugins transparently state each track's model and model family in the report (noting when all tracks share one family). Whenever you explicitly request a different available model for individual tracks or the whole run, your choice takes precedence.
- **Claude (`Claude Code · Cowork · Claude apps`):** A ready-to-submit Claude plugin under [claude/plugins/cross-checking](claude/plugins/cross-checking/README.md) with root catalog `.claude-plugin/marketplace.json`, custom icon, and [PRIVACY.en.md](PRIVACY.en.md) / [PRIVACY.md](PRIVACY.md). It bundles both modes (`/cross-checking` 2-track and `/cross-checking-abcd` 4-track ABCD), five strictly read-only subagents (`sonnet`, `haiku`, `opus`), full 4-level severity definitions inside every briefing, mandatory `Counter-Questions` blocks in Tracks B/C, and one-line context bundling for isolated mini-snippets in Track C. Whenever you ask for a different Claude model on a track, your choice takes precedence. If run in a Claude environment without isolated subagents, the skill explicitly reports that limitation instead of faking separate instances, and reports clearly when all tracks share the same AI model family.

## Installation in Claude Code

```bash
claude plugin marketplace add olwulf-commits/cross-checking
claude plugin install cross-checking@cross-checking
```

After installation, `/cross-checking` (2 tracks for any topic) and `/cross-checking-abcd` (4 tracks for web, code, SEO, usability, and unanswered counter-questions) are ready to use.

## Use in other AI tools in 3 simple steps (Cursor, Codex, Grok & more)

This repository focuses on clean, ready-to-use packages for **Google Antigravity** and **Claude**. Because all instructions and roles are plain Markdown files, anyone can reuse them in other AI tools in three quick steps:

1. **Grab the plain text files:** Download this repository and open `claude/plugins/cross-checking/` — both review guides (`skills/.../SKILL.md`) and all five reviewer roles (`agents/*.md`) are plain text files without external dependencies.
2. **Add them as rules or custom roles:** Copy your chosen `SKILL.md` (2-track or 4-track ABCD) and its matching role files into your AI tool as project rules, custom instructions, or agent prompts (for example in Cursor, OpenAI Codex, or Grok).
3. **Keep reviewers read-only and run:** Restrict the reviewer roles to read-only access (no file edits, no shell commands, no secret folders) and start your review with the original request and target files.

## Installation in Google Antigravity

1. On GitHub, download the repository via Code → Download ZIP or clone it.
2. Copy the plugin folder you want (`plugins/gegenpruefung`, `plugins/gegenpruefung-swarm`, or both) into your global plugins directory. Because `.gemini` is hidden, pressing `Cmd + Shift + .` in macOS Finder makes it visible:
   - macOS / Linux: `~/.gemini/config/plugins/`
   - Windows: `%USERPROFILE%\.gemini\config\plugins\`
   - As a quick check, `plugin.json` should sit directly at `~/.gemini/config/plugins/gegenpruefung/plugin.json` or `~/.gemini/config/plugins/gegenpruefung-swarm/plugin.json`, rather than copying the whole repository as one outer folder.
3. Once copied, Antigravity picks up new plugins on its own. If a plugin does not appear in the UI right away, a quick app reload helps.
4. Start a review in chat with `/gegenpruefung` or `/gegenpruefung-swarm`, or select `gegenpruefung-swarm` directly from the agent menu. The `customization://` links inside the individual plugin READMEs open plugin settings directly inside Antigravity and are not clickable in the GitHub web browser. *(The current reviewer prompts inside `plugins/` are written in German.)*

## Safety boundaries and license

All reviewers only read along and do not modify files. In Swarm runs, a clear prompt boundary keeps this line, and in Claude the read-only tool list (`Read`, `Grep`, `Glob`) reinforces it; during a review run, no project files are written, and the coordinator leaves code, configuration, and production files untouched. Only after explicit user confirmation inside an active local project folder does the coordinator create a missing `Start.md` or append dated out-of-scope side findings to `Nebenbefund.md` (opt-out in one sentence, never auto-staged/committed in Git). Secrets such as `.env` files, local secret folders, SSH keys, tokens, or passwords stay untouched and are never printed or written into `Start.md`/`Nebenbefund.md`. All plugins come without personal machine paths and run standalone.

More tools in the **QuellPass** suite (QuellPass, PlanPass, TextPass, and Cross-Checking) are listed at [https://quellpass.eu](https://quellpass.eu). Privacy notices are provided in [PRIVACY.en.md](PRIVACY.en.md) and [PRIVACY.md](PRIVACY.md), and all releases and version updates are tracked in [CHANGELOG.md](CHANGELOG.md). The whole package is released under the MIT License ([LICENSE](LICENSE)) and may be freely used, shared, and adapted to other AI platforms.
