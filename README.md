# Chrome Extensions Agent Skill

![Chrome Extensions agent skill: Manifest V3, Messaging + APIs, Permissions + Testing](.github/readme-banner.svg)

Chrome Extensions Manifest V3 documentation and web platform guidance, structured as 1,395 reference pages for AI coding agents. Scripts will be added as they are developed or contributed.

## Scope

This skill covers Manifest V3 extensions for Chrome, Chromium and Edge: `chrome.*` APIs, manifest keys, permissions, message passing and the service worker lifecycle. It also covers web platform guidance for popups, side panels and options pages, a local search tool and a live research observer generator.

## Skill Contents

### Extension reference

| Area | Pages | Covers |
| --- | ---: | --- |
| Extension APIs | 17 | [Runtime](references/api-runtime-lifecycle.md) and [its messaging events](references/runtime-messaging-events.md), [alarms, idle and power](references/alarms-idle-power.md), [offscreen documents](references/offscreen-document-lifecycle.md), [cloud messaging and shared types](references/api-runtime-misc.md), [tabs and windows](references/api-tabs-windows.md), [navigation and history](references/api-navigation-history.md), [scripting and user scripts](references/api-scripting-userscripts.md), [storage and settings](references/api-storage-settings.md), [network rules](references/api-network-filtering.md), [UI surfaces](references/api-ui-surfaces.md), [DevTools and debugger](references/api-devtools-debugger.md), [identity](references/api-identity-auth.md), [media capture and speech](references/api-media-capture.md), [downloads, management and permissions](references/api-downloads-management-permissions.md), [system and hardware](references/api-system-hardware.md), [enterprise and ChromeOS](references/api-enterprise-chromeos.md), [i18n](references/api-i18n.md) |
| Concepts | 9 | [Architecture](references/concepts-architecture.md), [the background service worker](references/concepts-service-workers.md), [content scripts](references/concepts-content-scripts.md), [message passing](references/concepts-messaging.md), [permissions and match patterns](references/concepts-permissions.md), [storage and state](references/concepts-storage-state.md), [updates](references/concepts-lifecycle-updates.md), [security and privacy](references/concepts-security-privacy.md), [MV2 to MV3 migration](references/concepts-mv2-to-mv3-migration.md) |
| Manifest keys and permissions | 5 | [Core](references/manifest-format-core-keys.md), [capability](references/manifest-capability-keys.md), [specialized](references/manifest-specialized-keys.md), and [isolation and shared module](references/manifest-isolation-shared-modules.md) keys of `manifest.json`, and [the permission strings](references/permissions-list.md) with their purpose |
| How-tos and testing | 5 | [Extension UI and DevTools panels](references/howto-ui-and-devtools.md), [web platform APIs in extensions](references/howto-web-platform.md), [OAuth, packaging and unpacked loading](references/howto-integrate-distribute.md), [testing and debugging](references/howto-test-debug.md), [Puppeteer popup tests](references/puppeteer-popup-testing.md) |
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
| `scripts/create-live-research-observer.py` with `assets/model-live-observer/` | Generates a site-scoped observer extension and local bridge from a JSON policy; `--check` validates the policy. The observer is read-only and records bounded DOM evidence and configured GraphQL exchanges from one tab you approve. |

## Example Queries

- "Why do global variables in my Manifest V3 service worker reset, and where should state live?"
- "Does `activeTab` let my extension read the current tab's URL without a host permission warning?"
- "My `onMessage` listener does async work and `sendResponse` never arrives. What am I missing?"
- "What replaces blocking `webRequest` listeners when I migrate to Manifest V3?"

The skill loads automatically when a request matches its scope. It can also be called by name: `/chrome-extensions` in Claude Code, `$chrome-extensions` in Codex.

## Installation

### Installation with npx

**Requirements:** [Node.js](https://nodejs.org/en/download) 22.20 or later, and [Git](https://git-scm.com/downloads).

```sh
npx skills add LevyBytes/AI-SKILL-chrome-extensions
```

The [skills CLI](https://github.com/vercel-labs/skills) prompts for the agents and for project or account installation. It sends anonymous usage data to [skills.sh](https://www.skills.sh/). Set `DISABLE_TELEMETRY=1` to disable this.

### Shared Installation

One copy of the skill is stored in a central folder and linked into each agent's skills folder, so all agents and projects use the same copy.

Links also enable and disable skills on demand, so context is optimized for each task. Agents load the name and description of every linked skill into context; linking the skills a task needs keeps that context focused.

- **Enable:** link the skill into an agent's skills folder. In Claude Code and Codex, a link in a project's `.claude/skills` or `.agents/skills` folder enables it for that project.
- **Disable:** remove the link. The skill stays in the central folder, ready to be linked again.

The examples use `D:\SKILLS` on Windows and `~/SKILLS` on Linux, stored in the environment variable `$env:SKILLS` (`$SKILLS` on Linux). Any folder and variable name can be used.

A scripted installation is available from my [skill-drafting](https://github.com/LevyBytes/AI-skill-drafting) skill, which holds agent skills to a higher standard than the [Agent Skills specification](https://agentskills.io/specification) and links one copy to all your agents to save storage space and share improvements. One command saves the variable, creates the folders, clones the skill and links it into `~/.claude/skills` and `~/.agents/skills`. A second command links it for Google Antigravity. `--skills-root` sets the folder and `--variable` sets the variable name.

<details>
<summary>Windows directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```powershell
   Invoke-WebRequest -UseBasicParsing -Uri "https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py" -OutFile install_skill.py
   ```

2. Preview the plan:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-chrome-extensions --skills-root "D:\SKILLS" --variable SKILLS
   ```

3. Install the skill:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-chrome-extensions --skills-root "D:\SKILLS" --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```powershell
   python install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-chrome-extensions --skills-root "D:\SKILLS" --variable SKILLS --into "$HOME\.gemini\config\skills" --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` for the Windows account:

   ```powershell
   setx SKILLS "D:\SKILLS"
   ```

2. Set `SKILLS` in the current terminal:

   ```powershell
   $env:SKILLS = "D:\SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path $env:SKILLS
   ```

4. Clone the skill:

   ```powershell
   git clone https://github.com/LevyBytes/AI-SKILL-chrome-extensions "$env:SKILLS\chrome-extensions"
   ```

5. Create the Claude Code skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
   ```

6. Link the skill for Claude Code:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.claude\skills\chrome-extensions" -Target "$env:SKILLS\chrome-extensions"
   ```

7. Create the skills folder shared by the other agents:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.agents\skills"
   ```

8. Link the skill for the other agents:

   ```powershell
   New-Item -ItemType Junction -Path "$HOME\.agents\skills\chrome-extensions" -Target "$env:SKILLS\chrome-extensions"
   ```

9. Create the Google Antigravity skills folder:

   ```powershell
   New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
   ```

10. Link the skill for Google Antigravity:

    ```powershell
    New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\chrome-extensions" -Target "$env:SKILLS\chrome-extensions"
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```powershell
  (Get-Item "$HOME\.claude\skills\chrome-extensions").Delete()
  ```

- Disable the skill in the other agents:

  ```powershell
  (Get-Item "$HOME\.agents\skills\chrome-extensions").Delete()
  ```

- Disable the skill in Google Antigravity:

  ```powershell
  (Get-Item "$HOME\.gemini\config\skills\chrome-extensions").Delete()
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

<details>
<summary>Linux directions - expand for commands</summary>

#### Scripted Installation

**Requirements:** Python 3.12 or later, and Git.

1. Download [`install_skill.py`](https://github.com/LevyBytes/AI-skill-drafting/blob/HEAD/scripts/install_skill.py):

   ```sh
   curl -fsSLO https://raw.githubusercontent.com/LevyBytes/AI-skill-drafting/HEAD/scripts/install_skill.py
   ```

2. Preview the plan:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-chrome-extensions --skills-root ~/SKILLS --variable SKILLS
   ```

3. Install the skill:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-chrome-extensions --skills-root ~/SKILLS --variable SKILLS --apply
   ```

4. Link the skill for Google Antigravity:

   ```sh
   python3 install_skill.py --repository https://github.com/LevyBytes/AI-SKILL-chrome-extensions --skills-root ~/SKILLS --variable SKILLS --into ~/.gemini/config/skills --apply
   ```

5. Open a new terminal to load `SKILLS`.

#### Manual Installation

**Requirements:** Git.

1. Save `SKILLS` in `~/.bashrc`:

   ```sh
   echo 'export SKILLS="$HOME/SKILLS"' >> ~/.bashrc
   ```

2. Set `SKILLS` in the current terminal:

   ```sh
   export SKILLS="$HOME/SKILLS"
   ```

3. Create the `SKILLS` folder:

   ```sh
   mkdir -p "$SKILLS"
   ```

4. Clone the skill:

   ```sh
   git clone https://github.com/LevyBytes/AI-SKILL-chrome-extensions "$SKILLS/chrome-extensions"
   ```

5. Create the Claude Code skills folder:

   ```sh
   mkdir -p ~/.claude/skills
   ```

6. Link the skill for Claude Code:

   ```sh
   ln -s "$SKILLS/chrome-extensions" ~/.claude/skills/chrome-extensions
   ```

7. Create the skills folder shared by the other agents:

   ```sh
   mkdir -p ~/.agents/skills
   ```

8. Link the skill for the other agents:

   ```sh
   ln -s "$SKILLS/chrome-extensions" ~/.agents/skills/chrome-extensions
   ```

9. Create the Google Antigravity skills folder:

   ```sh
   mkdir -p ~/.gemini/config/skills
   ```

10. Link the skill for Google Antigravity:

    ```sh
    ln -s "$SKILLS/chrome-extensions" ~/.gemini/config/skills/chrome-extensions
    ```

#### Enabling and Disabling the Skill

- Disable the skill in Claude Code:

  ```sh
  rm ~/.claude/skills/chrome-extensions
  ```

- Disable the skill in the other agents:

  ```sh
  rm ~/.agents/skills/chrome-extensions
  ```

- Disable the skill in Google Antigravity:

  ```sh
  rm ~/.gemini/config/skills/chrome-extensions
  ```

- Enable the skill again with the link commands in steps 6, 8 and 10 of Manual Installation.

</details>

## Supported Agents

| Agent | Skills folder |
| --- | --- |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills` |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills` |
| [Google Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills` |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills) | `~/.agents/skills` |
| [Grok Build](https://docs.grok.com/build/agents-window/skills) (formerly Cursor) | `~/.agents/skills` |
| [Pi](https://pi.dev/docs/latest/skills) | `~/.agents/skills` |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/packages/skill/skill-filesystem/README.md) | `~/.agents/skills` |

## Skill Conformance

This skill meets the [Agent Skills specification](https://agentskills.io/specification), the open standard originally developed by Anthropic, and exceeds its format requirements.

## Contributing

Pull requests are accepted from approved contributors. Open an issue that describes the proposed change; the maintainer reviews the issue and the GitHub account before approval. See [CONTRIBUTING](.github/CONTRIBUTING.md). This is to deal with the unsolicited advertisements and bot spam that now permeate the GitHub community.

## Sources and License

The extension pages are interpreted from the [official documentation](https://developer.chrome.com/docs/extensions). The web platform pages are copied from the [GoogleChrome Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance-src) and reorganized, and each links its original document and license. Report errors by opening an issue.

Chrome Extensions Agent Skill is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
Copyright (c) 2026 David Levy (LevyBytes) and the Chrome Extensions Agent Skill contributors. Required notices are in [NOTICE](NOTICE).

This skill is part of my [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library, which supports my [SAVMI](https://github.com/LevyBytes/agent-kaizen/blob/HEAD/docs/KAIZEN_SYSTEM.md) framework.
