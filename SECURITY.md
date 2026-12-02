# Security policy

The Chrome Extensions Agent Skill gives Claude Code, Codex and other coding agents a Manifest V3 reference for Chrome, Chromium and Edge extensions, with a generator for a live research observer extension. Its scripts run on your computer only when you or your agent start one; installing or loading the skill runs none of them. It has no analytics, telemetry or tracking.

## Supported versions

The latest commit on the default branch is supported.

## Reporting a vulnerability

Report a vulnerability privately through this repository's [Security tab](https://github.com/LevyBytes/AI-SKILL-chrome-extensions/security/advisories/new) ("Report a vulnerability"). This keeps the report private until a fix is ready.

Include what you observed and why it is a security problem, the page or script and the prompt or command that reproduce it, the commit you installed (`git rev-parse --short HEAD` in the skill's folder), your agent and its version, and your operating system.

Keep working exploits, and files made to trigger a problem, out of public issues; send them only in the private report. A bug with no security risk is welcome as a normal [issue](https://github.com/LevyBytes/AI-SKILL-chrome-extensions/issues/new).

## Software design

- **Pages are read as text.** Installing or loading the skill runs nothing: an agent reads `SKILL.md` and the reference pages as text when a task calls for them. A page that tells an agent to send your data somewhere, to turn off its permission prompts, or to run a command without showing it to you is in scope for a report.
- **Commands in pages are examples.** Your agent runs a command or code from a page only through its own tools, as its permission settings allow.
- **Local search.** The TypeScript files in `scripts/` search the skill's own pages on your computer and write their index to `assets/search/pages.json.gz` inside the skill; they use no network and start no other program.
- **The observer generator.** `scripts/create-model-live-observer.py` writes a new extension package from the template in `assets/model-live-observer/` to a folder you name, and refuses a folder that already exists.
- **The live research observer.** The generated extension sends what it records only to its bridge on your computer, at `127.0.0.1`. The bridge listens only on `127.0.0.1` and answers only requests that come from this computer, carry its own address as their host and come from an extension's origin.
