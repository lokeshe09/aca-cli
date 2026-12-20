# aca

aca is a coding agent for your terminal: it reads your project, makes changes you can review and undo, and runs with your own model provider's key.

## Install

    npm i -g @aicraftalchemy/aca-cli

(or `bun add -g @aicraftalchemy/aca-cli`, or `pnpm add -g @aicraftalchemy/aca-cli`). Windows x64, Linux x64 and arm64, and macOS (Intel and Apple silicon) are supported. Node 18 or newer is needed only to start it.

## First run and adding a key

    aca

The first run asks for your provider and model and for its API key, which is kept in your system's key store. Run `aca setup` later to add another provider, change the default or replace a key. A key can also come from the provider's own environment variable (for example `OPENAI_API_KEY`).

## Ten useful commands

| Command | What it does |
|---|---|
| `aca` | Start a session in the current folder |
| `aca -p "explain this project"` | Answer one request and print the result, with no screen |
| `aca setup` | Add or change a provider, a model or a key |
| `aca -c` | Continue the last session in this folder |
| `aca sessions` | List your sessions |
| `aca undo` | Take back the file changes of the last turn |
| `aca review` | Look for bugs in the changes not yet committed |
| `aca config set <key> <value>` | Change a setting |
| `aca doctor` | Check this machine's setup and say how to fix what is wrong |
| `aca --help` | Every command and option |

In a session, type `/` for its commands and `?` for the keys.

## Updates

A copy installed with npm, bun or pnpm updates itself: when a session opens, at most once a day and in the background, it looks for a newer version and installs it with the same tool; the new version starts next time. It never runs with `--offline`. Turn it off with `aca config set autoUpdate false` (or `ACA_AUTO_UPDATE=0`); `aca update` still updates by hand. If an update fails, the old version keeps working, and `aca doctor` says why and how to fix it.

## Settings folder

Settings, sessions and logs are kept in `%APPDATA%\aca` on Windows and `~/.config/aca` on macOS and Linux. Keys are kept in the system's key store, not in that folder.

## License

Proprietary: free to install and use; no copying, changing or redistributing. See LICENSE; the parts made by others are listed with their licences in THIRD_PARTY_NOTICES.

Report a problem: https://github.com/lokeshe09/aca-cli/issues
