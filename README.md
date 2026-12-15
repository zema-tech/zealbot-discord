[English](README.md) | [Italiano](README.it.md)

# ⚡ ZealBot

**Self-hosted multi-server Discord bot** with a real architecture.

~85 slash commands · per-guild feature toggles · modern web dashboard · **Commander + Guardian**

[![CI](https://github.com/zema-tech/zealbot-discord/actions/workflows/ci.yml/badge.svg)](https://github.com/zema-tech/zealbot-discord/actions/workflows/ci.yml)
[![CodeQL](https://github.com/zema-tech/zealbot-discord/actions/workflows/codeql.yml/badge.svg)](https://github.com/zema-tech/zealbot-discord/actions/workflows/codeql.yml)
[![Docker](https://github.com/zema-tech/zealbot-discord/actions/workflows/docker-publish.yml/badge.svg)](https://github.com/zema-tech/zealbot-discord/actions/workflows/docker-publish.yml)
![Node](https://img.shields.io/badge/node-22%2B-brightgreen)
![discord.js](https://img.shields.io/badge/discord.js-v14-blue)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Commands](https://img.shields.io/badge/slash%20commands-85%2B-orange)
![Status](https://img.shields.io/badge/status-beta-blue)
[![Release](https://img.shields.io/github/v/release/zema-tech/zealbot-discord?include_prereleases)](https://github.com/zema-tech/zealbot-discord/releases)

> **v0.1.0 Beta** — first public tagged release. Out of alpha.

📚 **Docs:** https://zema-tech.github.io/zealbot-discord/

---

## Why ZealBot?

Most Discord bots are a pile of commands glued together.  
ZealBot is built around a **single brain** that controls everything.

| Feature | What it actually means |
|---------|------------------------|
| **Commander** | One entry point. Per-server toggles. Isolated execution. One broken module never takes down the others. |
| **Guardian** | Health scoring per module/guild, quarantine hints, automatic recovery. No LLM on the hot path. |
| **AI plug-and-play** | One API key (Groq, Gemini, OpenAI, xAI…) or free endpoints. Per-guild brain & skills. |
| **Professional tickets** | Claim, transcript, priority, SLA, rating. |
| **Serious moderation** | Warns with escalation, lockdown with permission snapshots, case registry. |
| **Web dashboard** | Discord OAuth2, server grid, configurable modules, activity overview. |

Self-hostable · MIT · Dashboard inspired by MEE6 · designed to stay up.

---

## Quick Start

```bash
git clone https://github.com/zema-tech/zealbot-discord.git
cd zealbot-discord
npm install
cp .env.example .env          # set DISCORD_TOKEN + CLIENT_ID
node deploy-commands.js
npm start
```

```bash
npm test                      # smoke tests (no token required)
npm run dashboard             # web panel (separate process)
```

> Production dashboard lives in `src/dashboard` (Express).

---

## Features

| Area | Capabilities |
|------|--------------|
| **Moderation** | ban, kick, timeout, warn, clear, lockdown, cases |
| **Economy** | balance, daily, bank, shop, lottery, rob, slots |
| **Levels** | chat/voice XP, rank, leaderboard, reward roles |
| **Tickets** | panel, claim, transcript, priority, SLA, rating |
| **AI** | `/chiedi`, summarize, brain/skills, auto provider |
| **Agents** | `/jarvis` + specialists in sandbox, live control-room |
| **Utility** | welcome, automod, starboard, reaction roles, giveaway… |
| **Music** | `/musica` (play, queue, skip, loop…) |

Full command list → [docs/en/COMMANDS.md](docs/en/COMMANDS.md)

---

## Architecture

```text
        Dashboard / Discord / MCP   (nerves)
                    │
                    ▼
            ┌───────────────┐
            │   COMMANDER   │  brain: gate, dispatch, config
            │  + Guardian   │  immune: score, quarantine
            └───────┬───────┘
                    │
     ┌──────────────┼──────────────┐
     ▼              ▼              ▼
  modules        dashboard        events
  (muscles)      (muscles)        (muscles)
```

- Modules never call each other — only through the **Commander**
- Per-server on/off toggles (default **ON**)
- Dashboard validates config · **Commander executes**
- **Guardian** tracks success/fail/timeout and exposes `guardianSummary(guildId)`
- Typed core: `packages/commander` (TypeScript) + bridge in `src/modules/commander.js`

---

## Requirements

- **Node.js 22+** (Node 24 recommended)
- Discord intents: Guilds, GuildMessages, **Message Content**, **Server Members**, GuildModeration
- Bot token + Client ID

---

## Environment variables

| Variable | Purpose |
|----------|---------|
| `DISCORD_TOKEN` | Bot token |
| `CLIENT_ID` | Command deployment |
| `GUILD_ID` | Optional — restrict to a single test server |
| `DB_BACKEND` | `json` (default) or `sqlite` |
| `CLIENT_SECRET` · `SESSION_SECRET` · `BASE_URL` | Dashboard OAuth2 |
| `GROQ_API_KEY` / `GEMINI_API_KEY` / … | AI providers (optional) |

Full list → [docs/en/CONFIG.md](docs/en/CONFIG.md) · [`.env.example`](.env.example)

---

## Hosting

### Docker

```bash
cp .env.example .env
docker compose up -d --build
```

Health: `GET /healthz`  
Data persists in `./data`, `./logs`, `./backups`.

### Prebuilt image (GHCR)

```bash
docker pull ghcr.io/zema-tech/zealbot-discord:latest
```

### Fly.io

```bash
fly launch
fly secrets set DISCORD_TOKEN=... CLIENT_ID=...
fly deploy
```

### PM2

```bash
npm install && cp .env.example .env
node deploy-commands.js
pm2 start ecosystem.config.js
```

More details → [docs/en/HOSTING.md](docs/en/HOSTING.md)

---

## Web Dashboard

1. Discord Developer Portal → OAuth2 → redirect `<BASE_URL>/callback` (scopes: `identify guilds`)
2. Set `DASHBOARD_PORT`, `SESSION_SECRET`, `CLIENT_SECRET`, `BASE_URL`
3. Run:

```bash
npm start              # bot
npm run dashboard      # panel
```

Requires **Manage Server** permission and the bot present in the guild.

---

## Project structure

```text
src/commands/          slash commands by category
src/events/            Discord event listeners
src/modules/           descriptors + commander bridge
src/database/          json / sqlite store
src/dashboard/         Express dashboard
packages/commander/    TypeScript core (gate, breaker, guardian)
docs/                  CONFIG · COMMANDS · HOSTING (it/en)
```

```bash
npm run dev
npm run build:commander   # after changes to packages/commander
npm test
```

---

## Support the project

If ZealBot is useful to you, a donation helps with **hosting, development time and new features**.

| | |
|--|--|
| **Stripe** | [Open payment link →](https://donate.stripe.com/test_aFa9AMegr8Me61bgAXcbC01) |
| **Custom amount** | min €1 · preset €5 |

> Current link is on **Stripe Sandbox**. For real donations, create a Live Payment Link and update this README + [`.github/FUNDING.yml`](.github/FUNDING.yml).

Other ways to help: **★ star** the repo · open issues & PRs · give dashboard feedback.

---

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

[MIT](LICENSE) — free to use, modify and distribute.
