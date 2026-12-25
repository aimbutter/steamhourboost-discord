# SteamHourBoost Discord Bot

A Discord bot for boosting Steam playtime hours 24/7 using slash commands. Manage multiple Steam accounts, configure App IDs and online status, handle Steam Guard authentication (phone approval, code entry, or `shared_secret`), and automatically resume boosts on bot restart.

---

## Features

- **No registration or license keys required** — Any Discord user can manage their own Steam accounts directly with `/boost` and `/config`.
- **Encrypted credential storage** — Steam passwords and shared secrets are encrypted at rest with AES-256-GCM before being saved to SQLite via Prisma.
- **Flexible Steam Guard support** — Approve login requests directly on the Steam Mobile App, submit a code via `/boost steam-guard`, or configure `shared_secret` for automatic 2FA code generation.
- **Smart session handling** — Connects over Steam WebSocket, automatically restarts previously running boosts when the bot boots up, and retries after 30 minutes if interrupted (`LoggedInElsewhere`, etc.).
- **Capacity warnings** — Warns (without hard-blocking) if you add or run more than **5 Steam accounts** or over **33 games** at once.

---

## Requirements

- [Node.js](https://nodejs.org/) (v18+ recommended)
- A [Discord Bot Application](https://discordjs.guide/preparations/setting-up-a-bot-application.html) (`Client ID` and `Bot Token`)
- SQLite (default via Prisma — no external database server needed)

---

## Setup

### 1. Configure `.env`

Copy `.env.example` to `.env` and fill in your values:

| Variable | Description |
| --- | --- |
| `NODE_ENV` | `development` (allows server & DM commands) or `production` (restricts slash commands to **DMs only**) |
| `CRYPTO_SECRET_KEY` | Secret key used to encrypt Steam credentials (32+ random characters recommended) |
| `DISCORD_CLIENT_ID` | Your Discord application's Client ID |
| `DISCORD_BOT_TOKEN` | Your Discord bot's Token |
| `DISCORD_GUILD_ID` | Discord server ID used for guild command deployment (`npm run deploy-commands-guild`) |
| `DATABASE_URL` | Prisma SQLite path (default: `"file:../db/steamhourboost_discord.db"`) |

### 2. Install & Initialize

#### Option A: Windows Quick Start (`.bat` scripts)
After creating `.env`, run the numbered scripts in order:
1. `1 npm install.bat`
2. `2 npx prisma db push.bat`
3. `3 npx prisma generate.bat`
4. `4 npm run deploy-commands-global.bat`
5. `-------------------START HERE-----------.bat`

#### Option B: Command Line
1. Install dependencies:
   ```bash
   npm install
   ```
2. Push the Prisma schema to SQLite and generate the Prisma Client:
   ```bash
   npx prisma db push
   npx prisma generate
   ```
3. Register Discord slash commands (choose one):
   - Global (works in DMs and all servers; may take a few minutes to propagate):
     ```bash
     npm run deploy-commands-global
     ```
   - Guild-only (instant updates for testing in `DISCORD_GUILD_ID`):
     ```bash
     npm run deploy-commands-guild
     ```
4. Start the bot:
   ```bash
   npm start
   ```
   - Development (auto-restart via `nodemon`): `npm run dev`
   - Production (PM2): `npm run pm2:prod`

---

## Available Slash Commands

### `/boost`

| Subcommand | Options | Description |
| --- | --- | --- |
| `/boost add` | `username` *(required)*, `password` *(required)*, `shared_secret` *(optional)* | Add a new Steam account (use your Steam **login username**, not display name) |
| `/boost list` | — | DM a list of your saved Steam accounts, statuses, and configured games |
| `/boost steam-guard` | `username` *(required)*, `code` *(required)* | Submit an Email or Mobile Authenticator Steam Guard code |
| `/boost start` | `username` *(required)* | Start boosting a Steam account |
| `/boost restart` | `username` *(optional)* | Restart a specific running account, or all of your running accounts if omitted |
| `/boost stop` | `username` *(required)* | Stop boosting a Steam account |
| `/boost remove` | `username` *(required)* | Stop (if running) and delete a Steam account from the database |
| `/boost changepwd` | `username` *(required)*, `password` *(required)* | Update the stored password and clear the cached refresh token |

### `/config`

| Subcommand | Options | Description |
| --- | --- | --- |
| `/config games` | `username` *(required)*, `games` *(required)* | Set comma-separated Steam App IDs to boost (e.g. `730,570,440`) |
| `/config online-status` | `username` *(required)*, `online` *(required: true/false)* | Set Steam status to **Online** (`true`) or **Invisible** (`false`) |
| `/config shared-secret` | `username` *(required)*, `shared_secret` *(optional)* | Configure or clear the Steam Guard `shared_secret` |

*(After changing `/config` or `/boost changepwd`, run `/boost start` or `/boost restart` to apply the changes.)*

### Utility

- `/help` — Show available command categories.
- `/ping` — Show bot uptime, bot latency, and Discord API latency.

---

## Notes

- **Steam Guard approval:** When starting an account without a `shared_secret`, you can either tap **Approve** in the Steam Mobile App on your phone or enter the code with `/boost steam-guard`.
- **Steam login username:** Always use your Steam account login ID (not your profile nickname) in `/boost add`.

---

## License

ISC — Based on [dimaslesmana/steamhourboost-discord](https://github.com/dimaslesmana/steamhourboost-discord).
