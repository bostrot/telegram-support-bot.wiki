
# Getting Started

This guide walks you through setting up Telegram Support Bot from scratch.

## Prerequisites

- A Telegram account
- **Docker** with the Compose plugin (recommended), or **Node.js 26+** for a native installation
- A MongoDB **4.4+** instance (MongoDB 8 is included in the Docker Compose stack)

---

## Step 1 — Create a Telegram Bot

You need a bot token from [@BotFather](https://t.me/BotFather):

1. Open Telegram and search for `@botfather`
2. Send `/newbot`
3. Choose a display name (e.g., "MyCompany Support")
4. Choose a username ending in `bot` (e.g., `mycompany_support_bot`)
5. Copy the **token** provided — it looks like: `123456789:AbCdeFghIjKlMnOpQrStUvWxYz`

## Step 2 — Create a Staff Group

This is the Telegram group where your staff will receive and respond to tickets.

1. Open Telegram sidebar → **New Group**
2. Name it (e.g., "Support Tickets")
3. Add members who should handle support
4. Add your bot as a member, then promote it to **administrator**
   - Long-press or right-click the bot in group members → Make Admin

> **Forum groups:** if "Topics" are enabled on the group, tickets are posted to the **General** topic. Make sure it is not hidden in your Telegram client.

## Step 3 — Get IDs

You need two IDs for configuration: **your Telegram user ID** and the **group chat ID**.

Add [@bostrot_bot](https://t.me/bostrot_bot) to your staff group (or message it directly), then send `/id`. It returns two values:

```
123456789 -1001234567890
```

- **First number** = your USER ID (positive, e.g., `123456789`)
- **Second number** = GROUP ID (negative for supergroups, e.g., `-1001234567890`)

> **Note:** If you get the group ID before adding a second admin to your staff group, retrieve it again after adding the admin — the ID changes once when a second administrator is added.

## Step 4 — Download the Bot

Get the latest stable release from the [releases page](https://github.com/bostrot/telegram-support-bot/releases):

```bash
wget https://github.com/bostrot/telegram-support-bot/archive/refs/tags/v6.0.1.zip
unzip v6.0.1.zip
cd telegram-support-bot-6.0.1
```

Or clone from source:

```bash
git clone https://github.com/bostrot/telegram-support-bot.git
cd telegram-support-bot
```

## Step 5 — Configure

Copy the sample config and fill in your credentials:

```bash
cp config/config-sample.yaml config/config.yaml
# Edit config/config.yaml with your editor
```

Minimum required configuration:

```yaml
bot_token: "123456789:AbCdeFghIjKlMnOpQrStUvWxYz"  # Token from BotFather
staffchat_id: "-1001234567890"                       # Group chat ID (negative)
owner_id: "123456789"                                # Your Telegram user ID
```

The bot refuses to start while `bot_token` is still the placeholder. All other settings have sensible defaults — every missing `language` string falls back to the built-in English text.

### MongoDB Configuration

The bot stores ticket data in MongoDB.

- **Docker Compose:** nothing to do — the `mongodb` service is reachable as `mongodb://mongodb:27017/support` and passed via the `MONGO_URI` environment variable.
- **Native / external MongoDB:** set the URI in `config.yaml`. With Docker Compose, set it as `MONGO_URI` in `docker-compose.yml` instead — `MONGO_URI` overrides `mongodb_uri`:

```yaml
mongodb_uri: "mongodb://localhost:27017/support"
# with authentication:
mongodb_uri: "mongodb://username:password@hostname:27017/support"
```

## Step 6 — Install and Run

### Option A: Docker Compose (recommended)

```bash
docker compose up -d
docker compose logs -f supportbot
```

The stack contains:

| Service | Purpose | Exposed |
|---------|---------|---------|
| `supportbot` | The bot (built from the local `Dockerfile`) | `8080` (web chat, if enabled) |
| `mongodb` | MongoDB 8 — ticket storage | `127.0.0.1:27017` |
| `signal-cli` | signal-cli REST API for the Signal addon | `127.0.0.1:40153` |
| `mongo-express` | Optional MongoDB web UI (`admin` / `password`) | `127.0.0.1:8081` |

Remove or comment out `mongo-express` and `signal-cli` if you don't need them. Only the bot's port is published to the network; everything else binds to localhost.

### Option B: Node.js (native)

```bash
# Node.js 26+ is required
node -v

npm ci
npm run build          # compiles TypeScript to build/
npm run prod           # NODE_ENV=production node ./build/index.js
```

For background execution use PM2:

```bash
npm i -g pm2
pm2 start npm --name telegram-support-bot -- run prod
pm2 startup && pm2 save
```

During development `npm run dev` starts `tsx watch` with auto-reload.

### Option C: Docker (manual)

Build from source:

```bash
docker build -t telegram-support-bot:latest .
docker run -d \
  --name supportbot \
  -v "$(pwd)/config:/bot/config" \
  telegram-support-bot:latest
```

Or use the pre-built multi-arch image (amd64, arm64; 32-bit arm/v7 only up to v5.0.0):

```bash
docker run -d \
  --name supportbot \
  -v "$(pwd)/config:/bot/config" \
  bostrot/telegram-support-bot:v6.0.1
```

> **Recommendation:** Use a tagged release (`v6.x.x`) rather than `latest` for production deployments. Images are published on every git tag.

### Option D: FreeBSD

There is no native package; the two working routes are:

- **Docker/Podman in a Linux jail or bhyve VM** (recommended): install Docker in a Linux VM as described in the [FreeBSD wiki](https://wiki.freebsd.org/Docker) and follow *Option A* inside it.
- **Native Node.js**: `pkg install node26 npm mongodb70` (Node 26+ is required) (or point `mongodb_uri` at an external MongoDB), then follow *Option B*. `npm ci` needs `pkg install python3 gmake` for the optional native modules; if `better-sqlite3` fails to build it can be ignored — it is only used for the legacy SQLite migration. Use `service` or a `daemon(8)` rc script instead of PM2 if you prefer FreeBSD-native supervision.

## Step 7 — Verify

After starting, check that:

1. The log shows `Starting Telegram Addon...` without errors (`docker compose logs supportbot`)
2. The bot responds to `/start` when messaged directly on Telegram
3. A test message sent to the bot appears as a ticket in your staff group
4. Replying to the ticket from the staff group sends a response back to the user

If something is off, set `log_level: 'INFO'` to get a `config/debug.log` and see [Troubleshooting](https://github.com/bostrot/telegram-support-bot/wiki/Troubleshooting).

For more configuration options, see [Configuration Reference](https://github.com/bostrot/telegram-support-bot/wiki/Configuration).
