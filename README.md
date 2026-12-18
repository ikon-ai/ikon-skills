# IKON plugin for coding agents

Skills that let a coding agent build apps on [IKON](https://ikonai.com). An IKON app is a C# program
whose UI, AI calls, sign-in, database and hosting come from IKON, and the `ikon` command-line tool
creates, runs and deploys it. With this plugin installed, ask your agent for an IKON app and it sets
up the tool, signs you in and creates the app.

| Skill | What it does |
|---|---|
| `ikon-app` | Installs or repairs the IKON tool, signs you in, and creates an app |
| `ikon-convert` | Rewrites an existing web app (Lovable, Replit, Next.js, React) as an IKON app |

## Install

The IKON installer adds the plugin to every coding agent it finds, and `ikon install skills` adds it
again or updates it. To add it by hand:

| Agent | Commands |
|---|---|
| Claude Code | `claude plugin marketplace add ikon-ai/ikon-skills`, then `claude plugin install ikon@ikon` |
| Codex CLI | `codex plugin marketplace add ikon-ai/ikon-skills`, then `codex plugin add ikon@ikon` |
| Antigravity CLI | `agy plugin install https://github.com/ikon-ai/ikon-skills` |
| GitHub Copilot CLI | `copilot plugin marketplace add ikon-ai/ikon-skills`, then `copilot plugin install ikon@ikon` |

To install the IKON tool yourself:

- macOS and Linux: `curl -fsSL https://ikonai.com/install.sh | bash`
- Windows (PowerShell): `irm https://ikonai.com/install.ps1 | iex`

## About this repository

This repository is published from IKON's platform repository, so changes made here are overwritten.
To report a problem with a skill, run `ikon report create`, or email support@ikonai.com.

Licensed under the [Apache License 2.0](LICENSE).
