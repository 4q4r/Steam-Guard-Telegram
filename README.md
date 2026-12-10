<div align="center">

<h1>🔐 Steam Guard Telegram</h1>

A Node.js Telegram bot that renders Steam Guard TOTP codes from an environment-supplied shared secret and keeps one chat message updated in place.

![Runtime](https://img.shields.io/badge/Runtime-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-TOTP-1B2838?style=for-the-badge&logo=steam&logoColor=white)
![Language](https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)
![History](https://img.shields.io/badge/History-Single%20commit-lightgrey?style=for-the-badge)

[Overview](#-overview) · [How it works](#-how-it-works) · [Configuration](#-configuration) · [Setup](#-setup-and-run) · [Defects](#-known-defects-and-risks) · [License](#-license)

</div>

## 🧭 Overview

`Steam-Guard-Telegram` is a single-file Telegram bot that delivers Steam Guard codes to one Telegram chat. It uses `node-telegram-bot-api` for long polling and `steam-totp` to derive the current TOTP code from a Steam Guard shared secret.

The bot sends a Markdown message with the code, stores the returned Telegram message ID in memory, and edits that message every 30 seconds. Editing is silent, so the chat receives no notification on each refresh. When an edit fails, the bot deletes the previous message and sends a replacement.

The repository contains `index.js`, a Russian-language `README.md` that this document replaces, a `.gitignore` and the GNU General Public License v3.0 text. The code comments and the bot's chat label are written in Russian; this README is English-only.

## 📑 Table of Contents

- [Overview](#-overview)
- [How It Works](#-how-it-works)
- [Message Lifecycle](#-message-lifecycle)
- [Module Map](#-module-map)
- [Configuration](#-configuration)
- [Setup and Run](#-setup-and-run)
- [Known Defects and Risks](#-known-defects-and-risks)
- [Repository State](#-repository-state)
- [Project Tree](#-project-tree)
- [License](#-license)

## 🔄 How It Works

`index.js` runs one long-lived process:

1. It reads `TELEGRAM_BOT_TOKEN`, `shared_secret` and `user_id` from the process environment.
2. It creates a `TelegramBot` instance with `polling: true`.
3. It schedules `updateCode` with `setInterval` at a 30-second interval.
4. `updateCode` calls `SteamTotp.getAuthCode(sharedSecret)` and builds a Markdown message containing a Russian-language label and the current code in a fenced block.
5. If a message ID is stored, the bot calls `editMessageText` against the configured chat with notifications disabled. Otherwise it calls `sendMessage` and stores the returned message ID.
6. If the edit throws, the bot calls `deleteMessage`, clears the stored ID and sends a new message.

The process stores only one message ID. Nothing is persisted to disk.

## 🗺️ Message Lifecycle

```mermaid
flowchart TD
  T["setInterval every 30 seconds"] --> G["steam-totp getAuthCode"]
  G --> B["Build Markdown message"]
  B --> M{"messageId in memory?"}
  M -- yes --> E["editMessageText, silent"]
  M -- no --> S["sendMessage, silent"]
  E -- failure --> D["deleteMessage and clear id"]
  D --> S
  S --> I["Store returned message id"]
```

The first tick happens 30 seconds after startup, so no code is sent during the first half minute of a fresh process. The interval is not aligned to the TOTP rollover boundary and there is no countdown, so the displayed code can be close to expiry before the next refresh.

## 🧩 Module Map

| Path | Role | Notes |
| :-- | :-- | :-- |
| `index.js` | Bot entry point | Reads three environment variables, polls Telegram, generates and edits the code message |
| `.gitignore` | Git hygiene | Standard Node.js ignores; explicitly excludes `node_modules/` and `.env` |
| `LICENSE` | License text | GNU General Public License v3.0 |
| `README.md` | Documentation | This file; replaces the previous Russian README |

## 🔑 Configuration

| Variable | Required | Meaning |
| :-- | :-- | :-- |
| `TELEGRAM_BOT_TOKEN` | Yes | Bot token issued by BotFather; passed to `node-telegram-bot-api` |
| `shared_secret` | Yes | Steam Guard shared secret used by `steam-totp` to derive the current code |
| `user_id` | Yes | Telegram chat ID that receives the code message |

Values are supplied at runtime and are not stored in the repository. The shared secret is a second-factor seed: anyone who obtains it can generate valid Steam Guard codes for the account. The bot token grants control of the bot. Both belong in the process environment or the hosting panel, never in tracked files or logs.

## 🚀 Setup and Run

The repository has no `package.json`, so `npm install` alone cannot install anything. Install the two runtime dependencies explicitly:

```bash
npm install node-telegram-bot-api steam-totp
```

Provide the three variables in the environment of the process:

```bash
export TELEGRAM_BOT_TOKEN="YOUR_BOT_TOKEN"
export shared_secret="YOUR_STEAM_GUARD_SHARED_SECRET"
export user_id="YOUR_TELEGRAM_CHAT_ID"
node index.js
```

The previous README instructed readers to create a `.env` file and run `npm install`. That instruction is incomplete in this repository: `index.js` does not load `dotenv`, and no `--env-file` flag or start script is defined. Without an external environment loader or a host that injects `.env` automatically, the variables must be exported in the shell or set in the hosting panel.

There is no test command, build step, container definition or service unit in the repository.

## ⚠️ Known Defects and Risks

- **The documented install path cannot work as written.** There is no `package.json` or lockfile, so `npm install` has nothing to install. The README also refers to a clone URL placeholder instead of a real repository address.
- **The `.env` instruction contradicts the code.** `index.js` never requires `dotenv` and never reads a file. A `.env` file only works with an external loader, a Node.js runtime started with `--env-file`, or a host that injects it.
- **First update is delayed.** `setInterval` waits one full period before the first call, so a fresh process sends no code for 30 seconds. An immediate call at startup is missing.
- **Refresh is not aligned to code rollover.** The interval matches the typical 30-second TOTP period but is not synchronized to the code boundary, and the message carries no countdown. A code can be displayed near the end of its validity.
- **Message state is memory-only.** After a restart, the stored ID is lost and the bot sends a new message. The previous message remains in the chat with an expired code, because deletion only happens when an edit fails.
- **The interval has no in-flight guard.** If a Telegram request takes longer than 30 seconds, a new tick can start while the previous update is still running, racing on the shared message ID.
- **The recovery path is unguarded.** The `catch` block calls `deleteMessage` and then `sendMessage` without its own error handling or logging. If either call rejects, the rejection is unhandled and the failure is invisible.
- **No startup validation.** A missing token, shared secret or chat ID is passed to the libraries unchanged; the process fails at construction or code generation with a library-level error.
- **No tests or CI.** The repository has no automated check of the bot logic, the message lifecycle or the configuration contract.
- **Russian remains in the source.** Code comments and the chat label are Russian. This README is English, but the runtime message is not localized.

## 🗃️ Repository State

The repository has a single commit, `60644bd`, dated 2023-05-17 and titled "Update README.md". There are no tags, releases, branches or earlier commits that document the bot's evolution.

The checkout contains four tracked files and no package manifest, lockfile, test suite or continuous-integration configuration. The previous README was written in Russian and contained installation steps that do not match the tracked code; this document replaces it with a source-verified description.

The project is licensed under GPL-3.0. The license file is present and is the only project-level legal notice in the repository.

## 🌳 Project Tree

```text
Steam-Guard-Telegram/
├── index.js       # Bot entry: environment config, polling, TOTP generation and in-place message edit
├── .gitignore     # Node.js ignores, including node_modules/ and .env
├── LICENSE        # GNU General Public License v3.0
└── README.md      # This file, replacing the previous Russian README
```

## 📄 License

This project is licensed under the **GNU General Public License v3.0**. The full text is in [LICENSE](LICENSE).

The GPL grants permission to run, study, share and modify the software, provided that redistributed versions and derivative works remain under the same license and preserve the required notices. The software is distributed without warranty, as stated in the license text. No separate copyright notice is present outside the license file.
