# Chrome Extensions Agent Skill

![Chrome Extensions agent skill: Manifest V3, Messaging + APIs, Permissions + Testing](.github/readme-banner.svg)

Gives Claude Code, Codex and other coding agents a Manifest V3 reference for Chrome, Chromium and Edge extensions: `chrome.*` APIs, manifest keys, permissions, message passing and the service worker lifecycle. It also covers web platform guidance for popups, side panels and options pages, and includes a local search tool and a live research observer generator.

## Install

### Quick install

This needs [Node.js](https://nodejs.org/en/download) 22.20 or newer and [Git](https://git-scm.com/downloads), and uses the open source [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add LevyBytes/AI-SKILL-chrome-extensions
```

It asks which of your agents should get the skill, and whether to install it for the current project or your whole account. The CLI sends anonymous usage data to [skills.sh](https://www.skills.sh/), such as the repository, the skill and the agents you chose, and asks it for the skill's security audit results. Setting `DISABLE_TELEMETRY=1` turns off both.

### One copy for every agent

These commands make a skills folder, copy this skill into it, and link it into the folders Claude Code and Codex load skills from. Linking saves storage space: every agent and project uses the one copy in the skills folder instead of keeping a duplicate of its own, and an update to that copy reaches all of them. The example keeps the skills folder at `D:\dev\SKILLS` on Windows and `~/dev/SKILLS` on Linux, and names it with an environment variable, `DEVSKILLS`; any folder works. Copying the repository needs [Git](https://git-scm.com/downloads).

<details>
<summary>Windows directions - expand for commands</summary>

These commands run in PowerShell.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```powershell
Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `D:\dev\SKILLS` for your Windows account when it is not saved yet, makes the folders, copies the repository into `SKILLS\chrome-extensions` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```powershell
python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-chrome-extensions --skills-root "D:\dev\SKILLS" --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` for your Windows account, so every terminal opened from now on has it:

```powershell
setx DEVSKILLS "D:\dev\SKILLS"
```

This sets `DEVSKILLS` in the current terminal too, since `setx` reaches only terminals opened afterwards:

```powershell
$env:DEVSKILLS = "D:\dev\SKILLS"
```

This makes the `dev` folder on drive D:, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "D:\dev"
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```powershell
New-Item -ItemType Directory -Force -Path $env:DEVSKILLS
```

This copies the skill's repository into a folder of the skill's own name, `chrome-extensions`, without the repository's `AI-SKILL-` prefix:

```powershell
git clone https://github.com/LevyBytes/AI-SKILL-chrome-extensions "$env:DEVSKILLS\chrome-extensions"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```powershell
git clone https://github.com/LevyBytes/AI-skill-drafting "$env:DEVSKILLS\skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```powershell
python "$env:DEVSKILLS\skill-drafting\scripts\link_skills.py" --skill chrome-extensions --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
```

This links the skill into it as a directory junction, a Windows folder link that needs no administrator rights, so Claude Code loads the copy in `SKILLS`:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\chrome-extensions" -Target "$env:DEVSKILLS\chrome-extensions"
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
```

This links the skill into it the same way, so Codex loads the same copy:

```powershell
New-Item -ItemType Junction -Path "$HOME\.agents\skills\chrome-extensions" -Target "$env:DEVSKILLS\chrome-extensions"
```

</details>

<details>
<summary>Linux directions - expand for commands</summary>

These commands run in bash.

[`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py), from the skill-drafting skill, does every step in this section in one run. It needs Python 3.12 or newer and Git. It prints each step as it goes; without `--apply` it prints the plan and changes nothing.

This downloads `install_skill.py` into the current folder:

```sh
curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
```

This installs the skill: it saves `DEVSKILLS` as `~/dev/SKILLS` in your shell's startup file when it is not saved yet, makes the folders, copies the repository into `SKILLS/chrome-extensions` and links it into `~/.claude/skills` and `~/.agents/skills`. Open a new terminal afterwards so it has `DEVSKILLS`:

```sh
python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-chrome-extensions --skills-root ~/dev/SKILLS --apply
```

To run each step yourself instead:

This saves `DEVSKILLS` in `~/.bashrc`, so every terminal opened from now on has it:

```sh
echo 'export DEVSKILLS="$HOME/dev/SKILLS"' >> ~/.bashrc
```

This sets `DEVSKILLS` in the current terminal too, since bash reads `~/.bashrc` only when a terminal starts:

```sh
export DEVSKILLS="$HOME/dev/SKILLS"
```

This makes the `dev` folder in your home folder, and changes nothing if it already exists:

```sh
mkdir -p ~/dev
```

This makes the `SKILLS` folder inside `dev`, at the path `DEVSKILLS` holds:

```sh
mkdir -p "$DEVSKILLS"
```

This copies the skill's repository into a folder of the skill's own name, `chrome-extensions`, without the repository's `AI-SKILL-` prefix:

```sh
git clone https://github.com/LevyBytes/AI-SKILL-chrome-extensions "$DEVSKILLS/chrome-extensions"
```

Linking takes four commands, which make the agents' skills folders and link the skill into them. [`link_skills.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/link_skills.py), from the skill-drafting skill, does all four in one run, and these two commands use it instead.

This copies the skill-drafting skill, which holds the script, into `SKILLS` the same way:

```sh
git clone https://github.com/LevyBytes/AI-skill-drafting "$DEVSKILLS/skill-drafting"
```

This links the skill into `~/.claude/skills` and `~/.agents/skills`, making either folder when it is missing. The script reads the skills folder from `DEVSKILLS`, needs Python 3.12 or newer, and links every skill in `SKILLS` when `--skill` is left out:

```sh
python3 "$DEVSKILLS/skill-drafting/scripts/link_skills.py" --skill chrome-extensions --apply
```

Without the script, these four commands do the same by hand:

This makes Claude Code's personal skills folder, `~/.claude/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.claude/skills
```

This links the skill into it as a symbolic link, so Claude Code loads the copy in `SKILLS`:

```sh
ln -s "$DEVSKILLS/chrome-extensions" ~/.claude/skills/chrome-extensions
```

This makes Codex's personal skills folder, `~/.agents/skills`, and changes nothing if it already exists:

```sh
mkdir -p ~/.agents/skills
```

This links the skill into it the same way, so Codex loads the same copy:

```sh
ln -s "$DEVSKILLS/chrome-extensions" ~/.agents/skills/chrome-extensions
```

</details>

## Supported agents

This is a standard [Agent Skills](https://agentskills.io/) folder. The shared copy above is linked into both folders in this table, so every agent listed can find it.

| Agent | Loads the skill from | Name for `npx skills add --agent` |
| --- | --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` | `claude-code` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` | `codex` |
| [Google Antigravity](https://antigravity.google/docs/skills) app and CLI | `~/.agents/skills` | `antigravity-cli` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` | `github-copilot` |
| [Cursor](https://cursor.com/docs/skills) | `~/.agents/skills` | `cursor` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` | `pi` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` | none of its own; installing for `codex` fills the folder it reads |

The standalone Antigravity IDE is not in the table, because the shared copy does not reach it: it loads skills for your whole account from `~/.gemini/config/skills`. To install it there, add `--agent antigravity --global` to the quick install command.

The skill is used with Claude Code and Codex. For the other agents, the folder comes from each agent's own documentation, and the skill has not been tried in them yet.

## Use

Ask your agent about extension development as usual; it loads the skill when a task matches. You can also call it by name with `/chrome-extensions` in Claude Code or `$chrome-extensions` in Codex.

- "Why do global variables in my Manifest V3 service worker reset, and where should state live?"
- "Does `activeTab` let my extension read the current tab's URL without a host permission warning?"
- "My `onMessage` listener does async work and `sendResponse` never arrives. What am I missing?"
- "What replaces blocking `webRequest` listeners when I migrate to Manifest V3?"

## What's inside

The skill holds 1,395 reference pages, two scripts and one template extension.

### Extension reference

| Area | Pages | Covers |
| --- | ---: | --- |
| [Extension APIs](references/topics-apis.json) | 17 | Runtime events and alarms, tabs and windows, scripting and user scripts, storage, network rules, UI surfaces, DevTools and debugger, identity, media capture, downloads, system, enterprise and ChromeOS, i18n |
| [Concepts](references/topics-concepts.json) | 9 | Architecture, the background service worker, content scripts, message passing, permissions and match patterns, storage and state, updates, security and privacy, MV2 to MV3 migration |
| [Manifest keys and permissions](references/topics-manifest.json) | 5 | `manifest.json` core, capability and specialized keys, and the permission strings with their purpose |
| [How-tos and testing](references/topics-guides.json) | 5 | Extension UI and DevTools panels, web platform APIs in extensions, OAuth, packaging and unpacked loading, testing and debugging, Puppeteer popup tests |
| [Implementation examples](references/extension-development/index.md) | 36 | Popups, side panels, omnibox, context menus, `declarativeNetRequest`, user scripts, OAuth, media capture, CSP sandbox, icons and the Prompt API in an extension |
| [Web surfaces](references/web-surfaces.md) | 1 | Which web guidance applies to popups, side panels, options pages, DevTools panels, content scripts and offscreen documents |
| [Live research observer](references/live-research-observer.md) | 1 | The observer's contract, configuration and evidence limits |

### Web platform guidance for extension pages

| Area | Pages | Covers |
| --- | ---: | --- |
| [HTML and web components](references/document-structure/index.md), [accessible interfaces](references/accessible-interfaces/index.md) | 71 | Semantic elements, custom elements, shadow trees, accessible names, error announcements, text scaling |
| [Forms](references/form-controls/index.md), [components](references/interface-components/index.md), [interface details](references/interface-details/index.md) | 396 | Validation, autofill, pickers, dialogs, menus, tables, overlays, icons and overflow cues |
| [CSS layout](references/layout-and-cascade/index.md), [visual presentation](references/visual-presentation/index.md) | 230 | Layout, intrinsic sizing, conditional styles, responsive components, typography, color, artwork |
| [Interaction patterns](references/interaction-patterns/index.md), [adaptive experiences](references/adaptive-experiences/index.md) | 252 | Gestures, focus, motion, scrolling, device and preference adaptation |
| [Loading and responsiveness](references/rendering-performance/index.md) | 122 | Loading, rendering, interaction latency, resource priorities |
| [Browser security](references/browser-security/index.md), [privacy](references/privacy-controls/index.md) | 136 | Origin checks, content safety, cryptography, passkeys, embedded state |
| [JavaScript and time](references/client-data/index.md) | 31 | Client data, timestamps, calendars, asynchronous state |
| [Built-in model APIs](references/browser-models/index.md), [WebMCP tools](references/web-tools/index.md) | 47 | Prompting, translation, detection, summarization, tools registered from a web document |
| [Feature support](references/feature-support/index.md), [installed web apps](references/installed-web-apps/index.md), [WebAssembly](references/webassembly-builds/index.md) | 36 | Feature identifiers and fallbacks, installation and updates, C and C++ builds for the browser |

### Scripts and assets

| Tool | What it does |
| --- | --- |
| `node scripts/lookup.ts search "<query>"` | Searches, lists and retrieves the 1,357 pages under the folders above from the command line; `verify` checks the search index. Needs Node.js 22.18 or later. |
| `scripts/create-live-research-observer.py` with `assets/model-live-observer/` | Generates a site-scoped observer extension and local bridge from a JSON policy; `--check` validates the policy without writing. The observer records bounded DOM evidence and configured GraphQL exchanges from one owner-approved tab, and never clicks, scrolls, navigates or submits. |

The references center on Manifest V3. Check an API's execution context, permissions and Chrome version before using its example; ChromeOS and enterprise APIs have narrower availability.

## When agents load this skill

Use when building, scaffolding or debugging Chrome, Chromium or Edge Manifest V3 extensions: service workers, content scripts, popups, options pages, side panels, omnibox, context menus, message passing, permissions and host_permissions, native messaging, unpacked loading, MV2-to-MV3 migration, manifest.json, chrome.* and browser.* APIs, or owner controlled live research observers that record bounded DOM and configured GraphQL development evidence from one approved webpage tab. Not for Firefox or Safari behavior, ordinary web page automation outside an extension, covert interception, or Chrome Web Store listing and review.

## The work behind the references

Concepts, manifest keys and API families have separate references and focused catalogs. This organization keeps exact permission names, execution contexts and lifecycle conditions close to the examples that depend on them. The web platform areas come from the GoogleChrome Modern Web Guidance captured for the modern-web-development skill; each page links its original document and license.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as an API page that is wrong or out of date and the Chrome documentation it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://developer.chrome.com/docs/extensions) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
