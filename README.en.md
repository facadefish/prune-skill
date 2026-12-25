<p align="center">
  <img src="media/prune-flow.svg" alt="Prune: review, choose, apply, restore" width="900">
</p>

<h1 align="center">Prune · Keep the useful parts</h1>

<p align="center">Review AI skills against real tasks. Inspect the evidence and diffs locally. You decide what changes.</p>

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="https://github.com/facadefish/prune-skill/releases/latest">Download complete language packages</a> ·
  <a href="LICENSE">Apache-2.0</a>
</p>

<p align="center"><a href="https://github.com/facadefish/prune-skill/actions/workflows/ci.yml"><img src="https://github.com/facadefish/prune-skill/actions/workflows/ci.yml/badge.svg" alt="Windows, macOS, and Linux CI status"></a> <a href="package.json"><img src="https://img.shields.io/badge/Node.js-22.19%2B-3c873a?style=flat-square" alt="Node.js 22.19+"></a> <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-527968?style=flat-square" alt="Apache-2.0"></a> <img src="https://img.shields.io/badge/network-127.0.0.1%20only-2f6f4e?style=flat-square" alt="Loopback only"> <a href="https://github.com/facadefish/prune-skill/releases/latest"><img src="https://img.shields.io/github/v/release/facadefish/prune-skill?style=flat-square" alt="Latest release"></a></p>

> Prune does not edit a skill merely because an agent recommends it. The agent prepares a frozen plan; you inspect it in a local workbench and explicitly select **Apply** before a real file or supported plugin setting changes.

<a id="toc"></a>
## Contents

| Understand it | Run it | Boundaries and upkeep |
| --- | --- | --- |
| [What it does](#what) | [Get started](#start) | [Compatibility and limits](#limits) |
| [How it works](#how) | [Safe demo](#demo) | [Develop](#dev) |
| [FAQ](#faq) | | |

<a id="what"></a>
## What it does

| Capability | Result |
| --- | --- |
| Frequency-first audit | Contrast auto-loaded vs referenced skills, rules, memory, and plugins—prioritizing high-frequency tasks, separating confirmed issues from subjective judgments, treating timestamps as clues only, with no length-based scoring. |
| Reviewable choices | Browse source evidence, prioritized recommendations, blind-spot disclosures, complete candidates, file diffs, and actual execution state in the workbench. |
| Reversible files | Freeze fingerprints and backups for independent skills and standalone rule files; detect drift before Apply or Restore. |
| Whole-plugin controls | Review a plugin as one object. Enable or disable it only through a supported host's official interface, without rewriting plugin internals. |

![Prune workflow](media/workflow.svg)

<a id="start"></a>
## Get started

You need **Node.js 22.19+**, a local browser, and an agent that loads skills. Prune has no npm runtime dependencies, model API key, cloud service, or telemetry. The agent makes semantic judgments; bundled scripts freeze plans and run the local workbench.

1. Download **one** complete package, `prune-en.zip` or `prune-zh.zip`, from [Releases](https://github.com/facadefish/prune-skill/releases/latest). Unzip it; the result is a `prune/` folder containing `SKILL.md`, `scripts/`, `references/`, `assets/`, and `agents/`, alongside `LICENSE` and `NOTICE`.
2. Place the whole folder in your host's personal skills directory:

   | Host | macOS / Linux | Windows |
   | --- | --- | --- |
   | Codex | `~/.agents/skills/prune/` | `%USERPROFILE%\.agents\skills\prune\` |
   | Claude Code | `~/.claude/skills/prune/` | `%USERPROFILE%\.claude\skills\prune\` |

   These paths follow the [Codex](https://learn.chatgpt.com/docs/build-skills) and [Claude Code](https://code.claude.com/docs/en/skills) documentation. Back up an existing `prune/` folder before replacing it; do not overlay two versions. Restart the host session if it has not discovered the skill yet.
3. Ask your agent:

   > Use $prune to review the skills I name against my current tasks. Show the evidence, proposed changes, and file diffs in the Prune workbench so I can choose what to apply.

An audit leaves evaluated originals untouched. If you ask for an implementation, the agent prepares complete candidates first; you still make the final workbench selection.

<a id="demo"></a>
### Try a safe demo

From the repository root:

```text
node skills/prune/scripts/prune.mjs demo --out .prune-demo
node skills/prune/scripts/prune.mjs serve --run .prune-demo/run
```

Open the **complete localhost URL** printed by `serve`. The demo operates only on generated fixtures inside `.prune-demo/`, so you can explore recommendations, diffs, Apply, and Restore without touching installed skills. Stop the service with `Ctrl+C`. Do not share the full URL: its fragment contains the local session token.

<a id="how"></a>
## How it works

```text
Your task + skill/rule/plugin sources
             ↓  semantic review by your agent
Frozen plan: evidence + fingerprints + proposed changes
             ↓  local workbench
Your selection → Apply → disk/host readback → optional Restore
```

For integrations, use `prepare --input <plan.json> --out <new-run-directory>` and then `serve --run <run-directory>`. The [execution contract](locales/prune/en/references/contract.md) defines the input and safety boundaries. Keep run directories outside skill-discovery roots and public repositories, on the same filesystem as skills that may be archived. A revised plan needs a new selection; previous decisions never authorize new files.

The UI separates **accepted advice**, **verified disk/host configuration**, and **loading in the current model session**. One is not proof of another.

<a id="limits"></a>
## Compatibility and limits

- **Operating systems:** Standard-library Node.js runtime; [CI](.github/workflows/ci.yml) tests and builds both language packages on Windows, macOS, and Linux. Filesystem and symlink behavior can vary; rely on readback and explicit error states.
- **Hosts:** Core review and the workbench do not need a plugin CLI. Optional plugin controls support local user-scope Codex plugins and Claude Code user/project/local plugins where the host interface is available. Unsupported or ambiguous targets remain advice-only.
- **Privacy:** The server binds only to `127.0.0.1` on a random port and uses a per-run token. No telemetry or automatic upload. Real plans, history, and tokens are never part of this repository or its release archives.
- **Authority:** Preparation does not authorize mutation. The user must select and Apply the current frozen plan, and initiate Restore separately. Plugin uninstall, updates, and internal rewrites are unsupported.
- **Evidence:** Tests establish specific operation/restore behavior, not that a reviewed skill improves model performance or that a running model session hot-reloaded a changed file.

<a id="faq"></a>
## FAQ

**Does Prune upload my skill content?**
No. The workbench binds to `127.0.0.1` with a random port and a per-run token; there is no telemetry or automatic upload, and real plans, history and tokens never ship in the repository or release archives.

**Do I need a model API key?**
No. Semantic judgment is done by the agent you already use; Prune has no npm runtime dependencies.

**Will it change my files on its own?**
No. The agent only freezes a plan; a real write happens after you select items in the workbench and press **Apply**, and the result is read back and can be restored.

**Why does it sometimes leave advice only?**
Plugin enable/disable runs only through a host's official interface when the target is unambiguous; otherwise the recommendation stays advice and nothing pretends to execute.

**Which hosts and systems are supported?**
Codex and Claude Code personal skills directories; CI and both language packages pass on Windows, macOS and Linux. Plugin controls are limited to supported scopes.

<a id="dev"></a>
## Develop

[`skills/prune/`](skills/prune/SKILL.md) is the complete Chinese source and shared runtime. [`locales/prune/en/`](locales/prune/en/SKILL.md) holds English instruction sources. The packager produces two standalone alternatives:

```text
npm run check
node scripts/package-prune.mjs .release/local
```

`packages.json` records relative package paths and content fingerprints. Official-host integration checks require an isolated host installation and are opt-in.

`node skills/prune/scripts/prune.mjs --help` lists commands and options; `--version` prints the version from the bundled `SKILL.md`.

Do not include real plans, session tokens, private skill content, or personal file paths in public issues. See [SECURITY.md](SECURITY.md) for private reporting. Apache-2.0 licensed; independent of OpenAI and Anthropic.
