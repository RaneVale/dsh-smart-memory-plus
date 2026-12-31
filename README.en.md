# dsh Smart Memory Plus

**English** · [简体中文](./README.md)

**dsh Smart Memory Plus** is a growing long-term memory and self-evolution host plugin for DeepSeek Harness (DSH): five memory tracks, skill evolution, four-track todos, COI dispatch, session broadcast / search / advisor, prompts, scratch notes, sync, infinite canvas, bookmarks and a full settings UI - 15 features all on by default, each individually disableable.

```bash
dsh plugin --profile <your-profile> add github:RaneVale/dsh-smart-memory-plus
```

`dsh Smart Memory Plus` is a **full-featured replica and rebranded version** of `EscapeKarma/dsh-memory-evolve` (upstream `csyangwen/dsh-memory-evolve`): the technical identifier is unified as `dsh-smart-memory-plus`, the display name is `dsh Smart Memory Plus`, targeting **DeepSeek Harness (DSH) `0.3.0-rc.1` and above**.

- Display name: `dsh Smart Memory Plus`; npm package / plugin ID / GitHub repository: `dsh-smart-memory-plus`
- Current version: `V1.1.0` (`1.1.0` in `package.json`)
- Compatibility: `engines.dsh: >=0.3.0-rc.1`, Node.js >= 20
- Form factor: DSH Host bundle + Web client bundle (`lib/client.js`), `dsh.bundle.patch` -> `cordis.patch.yml`, automatically registered by `dsh plugin add`, **no manual insert needed**
- Dependencies: host side only Node.js built-ins, browser side only DSH-provided modules; **zero runtime dependencies** (`esbuild` is a devDependency used only to build `lib/client.js`)
- Does not modify DSH core code, and never commits tokens, keys, local absolute paths or real memory data into the repository

> Compatible with: dsh >=0.3.0-rc.1
>
> Install: `dsh plugin --profile <your-profile> add github:RaneVale/dsh-smart-memory-plus`

## Installation

The repository is public: anyone can download, clone or search and install it from the plugin marketplace without GitHub authentication.

```bash
# Option 1: install directly from a GitHub source
dsh plugin --profile <your-profile> add github:RaneVale/dsh-smart-memory-plus

# Option 2: download the source archive (V1.1.0) and install locally
curl -L -o dsh-smart-memory-plus.zip \
  https://github.com/RaneVale/dsh-smart-memory-plus/archive/refs/tags/V1.1.0.zip
unzip dsh-smart-memory-plus.zip && mv dsh-smart-memory-plus-* dsh-smart-memory-plus
dsh plugin --profile <your-profile> add ./dsh-smart-memory-plus

# Option 3: clone and install locally
git clone https://github.com/RaneVale/dsh-smart-memory-plus.git
dsh plugin --profile <your-profile> add ./dsh-smart-memory-plus
```

### Search and install from the DSH plugin market

This repository carries the GitHub topic `dsh-plugin` and ships an official format 1 index ([`market/index.json`](./market/index.json)), so both marketplace paths can find and install it directly:

**A. Official "Custom plugin indexes" Discover (recommended)**

1. Open DSH Web UI -> **Plugins** -> enable **Custom plugin indexes** under **Experimental plugins** (a **Discover** tab then appears on the Plugins page).
2. Go to **Discover** -> **Add index source** and enter this plugin's index URL (either works):
   - `https://cdn.jsdelivr.net/gh/RaneVale/dsh-smart-memory-plus@main/market/index.json`
   - `https://ranevale.github.io/dsh-smart-memory-plus/market/index.json` (GitHub Pages mirror)
3. Search Discover for `dsh Smart Memory Plus` (or `smart memory`, `memory`), open the card -> **Install** -> confirm the version and source (Git repository + fixed commit) -> `dsh plugin add` completes automatically.

The index is validated by the official `@deepseek-ai/dsh-plugin-market-index` validator (`npm run validate:market`), format 1, with versions using a `git` source pinned to a fixed commit (`git+https://github.com/RaneVale/dsh-smart-memory-plus.git#<commit>`).
> This index also lists [`dsh-safe-cleanup`](https://github.com/RaneVale/dsh-safe-cleanup); Discover instances already using this source need no changes - just refresh.

**B. Community marketplace plugins (auto-indexed via the `dsh-plugin` topic)**

After installing any plugin that provides a marketplace UI, search its marketplace in Settings for `dsh Smart Memory Plus` and install with one click (CI scans topics periodically; a new repository enters the index within about 2 hours):

```bash
# Install one of the marketplace UIs (web profile as example)
dsh plugin --profile web add github:bradeGithub/DSH-Plugins-Marketplace
dsh plugin --profile web add github:AwesomeHou/dsh-plugin-marketplace
```

**C. Directory sites**

The new name `RaneVale/dsh-smart-memory-plus` has been submitted to and accepted by the `deepseekplugin.org` catalog (submit API returned `state: published`); once its index refreshes, search for `dsh Smart Memory Plus` or `RaneVale/dsh-smart-memory-plus`. Catalogs that scan the `dsh-plugin` topic daily, such as `dshbazaar.io`, will list the new name on their next scan.

> **npm note**: the old npm name `dsh-smart-memory` is taken by a third-party author (not this project); the new name `dsh-smart-memory-plus` is currently free. This project does **not publish an npm package by default**; marketplaces and catalogs uniformly use the GitHub source (a `git` source pinned to a fixed commit in the index). The prebuilt `lib/client.js` is committed, so installing from Git needs **no** `allowBuilds` permission and works immediately.
>
> If an npm form is wanted later, publish directly as `dsh-smart-memory-plus` (renaming still requires syncing `package.json`'s `name` and the `cordis.patch.yml` reference).

`dsh plugin add` automatically applies the bundled `cordis.patch.yml` (inserting `id: dsh-smart-memory-plus`, `name: 'dsh-smart-memory-plus'`) and loads `lib/client.js` per the `dsh.client` manifest. After restarting the profile, open **Settings -> dsh Smart Memory Plus** in the Web UI to see the configuration and feature toggles.

Verify the composed tree:

```bash
dsh --profile <your-profile> --dump-config
```

Build the Web client (development only):

```bash
npm install        # install devDependency esbuild
npm run build      # generate lib/client.js
npm run check && npm test
```

## Configuration

Basic options (all can be placed under `config:` in the profile's `cordis.patch.yml`):

| Key | Default | Description |
| --- | --- | --- |
| `memoryDir` | `$DSH_HOME/memories` (default `~/.dsh/memories`) | Root directory for memory and module data |
| `reviewInterval` | `10` | Turns between in-turn self-reviews |
| `reviewMode` | `suggest` | `suggest` = submit suggestions via `memory_suggest` for user confirmation; `auto` = write directly |
| `keyBranchFilter` | `true` | Filter `key` track injection by the current git branch; inject all in non-git repositories |
| `trustedHosts` | `[]` | Extra trusted hosts for HTTP same-origin checks; empty = loopback only |
| `features` | all 15 `true` | Unified feature toggle object (see below) |
| `scratchEnabled` | `true` | Scratch notes module toggle |
| `skillManagerEnabled` | `true` | Skill manager tool toggle |

See `DEFAULTS` and `RUNTIME_KEYS` in `lib/index.js` for the full option list and runtime keys.

## Feature index (15, all on by default)

| # | Feature | Description |
| --- | --- | --- |
| 1 | Five-track memory | `user` (user profile), `memory` (global facts), `key` (project-critical memory), `project` (project log), `daily` (today's log). `user`/`memory`/`key` use suggest-then-confirm; `project`/`daily` write proactively each turn without confirmation |
| 2 | Git branch awareness | `key` memory supports `[branch:...]` tags; the current branch is injected with the `key` track; non-git repositories fall back to full injection |
| 3 | In-turn self-review | Silent review every `reviewInterval` turns, submitting suggestions via `memory_suggest` and applying them after user confirmation |
| 4 | Skill self-evolution & skill manager | Reusable skills distilled from repeated lessons; `skill_manage` browses, searches, enables/disables and edits them |
| 5 | Four-track todos | Structured todos for life / work / project / daily, with importance/urgency, due dates and reminders (`dtodo`) |
| 6 | COI dispatch | `de_coi` / `de_coi_*`, with built-in `kimi` / `codex` / `grok` / `hermes` adapters, background processes, live log streaming, session resume and automatic memory distillation on completion |
| 7 | Session broadcast | `de_broadcast`, one-to-one / one-to-many / room / project-group delivery; `wake: true` wakes an idle recipient |
| 8 | Session search | `de_session_search`, searches other local AI tools' conversation history; currently supports Codex's `~/.codex/sessions` |
| 9 | Prompt manager | Reusable prompt library with injection and search (`de_prompts` + Prompts tab) |
| 10 | Scratch notes | Scratch tab for free-form Markdown saved to `<memoryDir>/scratch.md`; survives restarts and is never injected into context |
| 11 | Memory sync | Reconciles via a Git remote, with a dedicated branch `dsh-shared/<project identity>` per project; supports global memory sync; push requires explicit user action |
| 12 | Infinite canvas | Canvas tab + `de_canvas`, gathering file / text / image cards and notes on an infinite board |
| 13 | Session bookmarks | Star each turn, searchable bookmark list, one-click jump back; pure UI + host API, no AI tool registered |
| 14 | Session advisor | A dedicated reviewer attached to each session, reviewing in real time and accessible from a floating panel |
| 15 | Model / Web UI / plugin settings | Settings panel covering every feature toggle and parameter (`de_models`, UI enhancements, Settings tab) |

## Unified feature toggles

At the top of Web UI **Settings -> dsh Smart Memory Plus -> Configuration** is the **Unified feature toggles** area: 15 boolean switches, all `true` by default, individually disableable and saved:

`fiveTrackMemory`, `gitBranchAware`, `inTurnSelfReview`, `skillManager`, `fourTrackTodo`, `coiDispatch`, `sessionBroadcast`, `sessionSearch`, `promptManager`, `scratchNotes`, `memorySync`, `infiniteCanvas`, `sessionBookmarks`, `sessionAdvisor`, `modelAndUiSettings`

Turning off a switch immediately removes the corresponding module's tools, tabs, injections and scheduled behavior; the state is saved to `plugin-state.json` and survives restarts. **Exception**: memory injection snapshots follow session snapshot rules - an injected snapshot does not change on mid-session writes; it takes effect in the next session or via the `memory` tool with `action=refresh`.

Features depending on external conditions are on by default but degrade gracefully at runtime:

- **COI dispatch**: returns a clear message when external CLI agents are unconfigured or missing, without blocking plugin load.
- **Memory sync**: reports "not configured" when no shared memory repository is set; never creates a remote automatically.
- **Session search**: returns `count: 0` with an explanatory `note` when `~/.codex/sessions` is not found.

## Memory tool

The main tool `memory` (`action` + `target`) covers all required operations:

| action | Description |
| --- | --- |
| `add` | Append memory (supports `summary`, `branches`, `feedback`, `force`) |
| `replace` | Replace memory; with `markSuperseded: true` the old entry is kept struck through and marked as superseded, while the new entry records `[superseded:<id>]` |
| `remove` | Delete memory |
| `list` / `expand` | List entries / fetch full text by ID |
| `merge` | Merge several scattered memories into one refined conclusion per `matches`, preserving sources |
| `refresh` | Refresh the injection snapshot |
| `export` | Serialize the memory directory into a single JSON file (`outputPath` absolute path) |
| `import` | Back up the current memory directory, then restore and rebuild `index.md` and the injection snapshot |
| `archive` | Archive entries into `ARCHIVE.md` and other archive files; archived entries are not injected into context |
| `unarchive` | Unarchive entries back to the main track |
| `recall` | Return full entries matching keywords in `USER.md` and `MEMORY.md`; `includeArchived: true` also searches archives |
| `retag` | Update an entry's tags / summary |

**Sensitive-value write guard**: before `add` / `replace` / `merge` writes, a regex check for `password`, `passwd`, `token`, `api[_-]?key`, `secret`, `sk-` and `BEGIN PRIVATE KEY` rejects the write by default and reports the matched rule; writing is allowed only with explicit `force: true`, accompanied by a warning.

## Export / import usage

Ask the Agent to call:

```text
Please call memory with action=export, target=memory, outputPath=<absolute path>/smart-memory-backup.json
Please call memory with action=import, target=memory, filePath=<absolute path>/smart-memory-backup.json
```

The exported JSON uses relative filenames and text content only, with no absolute paths, tokens or keys:

```json
{
  "format": "dsh-smart-memory-plus-export",
  "pluginId": "dsh-smart-memory-plus",
  "version": "V1.1.0",
  "exportedAt": "2026-12-26T12:00:00.000Z",
  "files": { "MEMORY.md": "...", "USER.md": "...", "index.md": "..." }
}
```

Before importing, the current memory directory is backed up to `<memoryDir>/../.dsh-smart-memory-plus-backups/<timestamp>/`, then restored, with `index.md` rebuilt and the injection snapshot refreshed.

## Security boundaries

- All HTTP routes (`ctx.webServer.register`) explicitly declare `auth: 'required'`
- Same-origin guard, `application/json` required for writes, `Sec-Fetch-Site` and `Origin`/`Host` checks, non-loopback access denied by default (`lib/http-guard.js`)
- Outbound operations on sensitive paths (`.ssh`, `.aws`, `.env`, `*.pem`, `*.key`, etc.) are permanently refused
- Sensitive-value write guard on memory writes plus prompt-injection threat scanning

## Version numbering

- Format: `Vx.x.x`, initial version `V1.0.0` (`1.0.0` is valid semver in `package.json`)
- Small changes bump only the third digit: `V1.0.0 -> V1.0.1`; large changes bump the second digit and zero the third: `V1.0.0 -> V1.1.0`; do not change the first digit unless explicitly asked
- Every version change syncs: `version` in `package.json`, the version notes in this README, and the Git tag (e.g. `V1.0.0`)
- Commit messages include the version, e.g. `feat: initial dsh-smart-memory-plus V1.0.0 (full replica of dsh-memory-evolve)`
- When publishing a new version, sync the market index: commit code to get a SHA, run `node scripts/update-market-index.mjs --commit <SHA>` to append the version entry, validate with `npm run validate:market`, commit `market/index.json`, and tag with the same name (`Vx.x.x`).

### Release notes

- **`V1.1.0`**: full rename to `dsh Smart Memory Plus` / `dsh-smart-memory-plus` (package name, plugin ID, display name, repository name, market index, export format and scripts synced); second digit +1 and third zeroed per the large-change rule. Features and the 15 toggles are unchanged; the old repository `RaneVale/dsh-smart-memory` is redirected by GitHub.
- **`V1.0.2`**: published to the DSH plugin marketplace. Added `dsh-plugin` and other GitHub topics plus marketplace description; added the official format 1 index [`market/index.json`](./market/index.json) (validated by `npm run validate:market` with the official validator) and an inline SVG icon for official Discover; added marketplace search/installation and a `Compatible with` notice to the README. No feature changes.
- **`V1.0.1`**: fixed unified feature toggles not taking effect. `features.<toggle> = false` now writes to the underlying module switches both at startup and at runtime (tool unregistration, route removal, background task stop), so all 15 toggles work; also fixed a duplicated version string `VV1.0.0` in the `memory_refresh` hint.
- **`V1.0.0`**: first public release, replicating all 15 features of `EscapeKarma/dsh-memory-evolve`, all on by default, plus unified feature toggles in Settings, extended `memory` tool actions (`merge` / `recall` / `export` / `import` / `unarchive` / `markSuperseded` / sensitive-value guard + `force`) and scratch notes.

## Attribution and license

Replicated and rebranded from [EscapeKarma/dsh-memory-evolve](https://github.com/EscapeKarma/dsh-memory-evolve), upstream [csyangwen/dsh-memory-evolve](https://github.com/csyangwen/dsh-memory-evolve). MIT license and [NOTICE](./NOTICE) attribution are preserved; this repository follows [LICENSE](./LICENSE) (MIT).

## Documentation policy (hard requirement)

1. The plugin documentation must be maintained in two versions: `README.md` (Chinese) and `README.en.md` (English only).
2. Chinese is the primary language; `README.md` is the version shown first by default in the repository.
3. Both versions must carry a mutual switch link at the top; entering `README.en.md` shows English content only, with no Chinese mixed into the body.
4. Section structure, installation / CLI commands and validation scripts must stay identical; never update just one version.
5. All of the above is enforced by `test/bilingual-docs.test.js` inside `npm test`; violating any rule fails the test suite.
