
# Getting Started

This guide walks you through setting up Telegram Support Bot from scratch.

## Prerequisites

- A Telegram account
- Node.js 14.x+ (for native installation) or Docker (for containerized deployment)
- MongoDB instance for ticket storage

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
wget https://github.com/bostrot/telegram-support-bot/archive/refs/tags/v4.1.1.zip
unzip v4.1.1.zip
cd telegram-support-bot-4.1.1
```

Or clone from source:

```bash
git clone https://github.com/bostrot/telegram-support-bot.git
cd telegram-support-bot
```

## Step 5 — Configure

Copy the sample config and fill in your credentials:

```bash
cp config-sample.yaml config.yaml
# Edit config.yaml with your editor
```

Minimum required configuration:

```yaml
bot_token: "123456789:AbCdeFghIjKlMnOpQrStUvWxYz"  # Token from BotFather
staffchat_id: "-1001234567890"                       # Group chat ID (negative)
owner_id: "123456789"                                # Your Telegram user ID
```

The bot will not start without these three values. All other settings have sensible defaults.

### MongoDB Configuration

The bot stores ticket data in MongoDB. You need to set the connection URI:

```yaml
mongodb_uri: "mongodb://localhost:27017/support"
```

Adjust the host, port, and database name to match your MongoDB setup. If using authentication:

```yaml
mongodb_uri: "mongodb://username:password@hostname:27017/support"
```

## Step 6 — Install and Run

### Option A: Node.js (native)

Install dependencies and run with PM2 for background execution:

```bash
# Install Node.js 14.x+ (if not already installed)
curl -fsSL https://deb.nodesource.com/setup_lts.x | bash -
apt-get install -y nodejs build-essential

# Install project dependencies
npm install

# Install PM2 globally and start the bot
npm i -g pm2
pm2 start "npm run dev" --name telegram-support-bot

# Keep PM2 process list across reboots
pm2 startup
pm2 save
```

### Option B: Docker Compose

```bash
docker-compose up -d
```

This starts both the bot and a MongoDB container using the provided `docker-compose.yml`.

### Option C: Docker (manual)

Build from source:

```bash
docker build -t telegram-support-bot:latest .
docker run -d \
  --name supportbot \
  -v /path/to/config/:/bot/config \
  telegram-support-bot:latest
```

Or use the pre-built image:

```bash
docker run -d \
  --name supportbot \
  -v /path/to/config/:/bot/config \
  bostrot/telegram-support-bot:v4.1.1
```

> **Recommendation:** Use a tagged stable release (`v4.x.x`) rather than `latest` or `master` for production deployments.

## Step 7 — Verify

After starting, check that:

1. The bot responds to `/start` when messaged directly on Telegram
2. A test message sent to the bot appears as a ticket in your staff group
3. Replying to the ticket from the staff group sends a response back to the user

For more configuration options, see [Configuration Reference](https://github.com/bostrot/telegram-support-bot/wiki/Configuration).
