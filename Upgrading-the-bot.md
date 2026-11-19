# Upgrading the Bot

---

## Version History

| Version | Key Changes |
|---------|-------------|
| v1.x / v2.x | Initial releases, `config.ts` configuration, SQLite |
| v3.0.0 | YAML configuration (`config.yaml`), MongoDB |
| v4.0.0 | grammY instead of telegraf, Markdown strings, `autoreply` rules, Signal addon, web chat widget, categories with subgroups |
| v4.2.x | `mongodb_uri` in `config.yaml`, LLM auto-reply |
| **v5.0.0** | Node 24, compiled Docker image, team collaboration (assign/priority/tags/notes/roles), canned responses, escalation & auto-close, business hours, analytics (`/stats`, daily summary, CSAT), webhooks, AI triage/memory/translation, experimental Slack & Discord addons, `log_level` file logger |
| **v6.0.0** | **Breaking:** Node 26, MongoDB 4.4+, `MONGO_URI` overrides `mongodb_uri`, no arm/v7 image. `/ticket`, `/broadcast`, user `/close`, custom `user_commands`, `start_keyboard`, forum-topic confinement (`staffchat_thread_id`), `ticket_per_message`, edited-message and sticker forwarding, replies mirrored to the parent category, ticket reference codes (`/ref`), commands on every addon, security fixes, Mongoose 9 / TypeScript 7 / ESLint 10 |
| v6.0.1 | Security fixes (request forgery / resource exhaustion hardening in the Discord and Signal addons), CI test workflow |

---

## Upgrading to v5.0.0

### Runtime

- **Node.js 24+** is required for native installs (`engines` in `package.json`). Docker users get it automatically.
- `npm run prod` now runs the compiled `build/index.js`. Run `npm run build` after pulling (the Docker image is multi-stage and already compiled).
- `docker-compose.yml` uses **MongoDB 8** and binds MongoDB, mongo-express and signal-cli to `127.0.0.1`. If you relied on those ports being reachable from other hosts, adjust the mappings.
- `signal_host` default is now `localhost:40153` (the Compose mapping of the signal-cli container).

### Configuration

Nothing is required — all new settings are optional and off by default. Compare your `config.yaml` with `config/config-sample.yaml` and copy what you want:

| Feature | Setting(s) |
|---------|------------|
| Debug log file | `log_level: NONE \| ERROR \| INFO` |
| Staff roles | `staff_roles[]` |
| Canned responses | `canned_responses[]` (send with `/key`) |
| Escalation / auto-close | `escalation_rules[]`, `auto_close_after_days` |
| Business hours | `web_chat.business_hours` |
| Analytics | `enable_csat`, `daily_summary_time` |
| Webhooks | `webhooks[]` |
| AI extras | `llm_memory_depth`, `auto_triage`, `sentiment_alert_threshold`, `translate_enabled`, `translate_target_language` |
| Slack / Discord | `slack_*`, `discord_*` (experimental) |

New language strings (`csat*`, `triage*`, `sentimentAlert`, `ticketAssignedTo`, `ticketUnassigned`, `assignedBy`, `internalNote`, `noteAddedBy`, `offlineMessage`, `businessHoursClosed`, `escalationNotify`) have English defaults; add them to `language:` only if you want to translate them.

### Behaviour changes

- Every `language` string now falls back to a built-in default, and the legacy `contactMessage` key is used as `confirmationMessage` when the latter is missing. Configs without a `language:` block work.
- The first message of a new user reliably reaches the staff chat (ticket creation is awaited).
- With `use_llm: true` and an empty `llm_knowledge` the bot logs a warning at startup — the model is instructed to answer only from the knowledge base.
- Unhandled errors are rate-limited before being reported to the staff chat.

### Database

Existing MongoDB data is used as-is; new fields (priority, tags, assignment, notes, analytics events) are added on demand. On first start the bot scans the staff chat history to recover the highest ticket id.

---

## Upgrading to v6.0.0

v6.0.0 has **four breaking changes**. Read them before you update.

### Breaking changes

1. **Node.js 26 or newer** is required for native/npm installs (`engines: >=26.0.0`). Docker users are unaffected: the image ships Node 26.
2. **MongoDB server 4.4 or newer** is required. Mongoose 9 uses MongoDB driver 7, which dropped 4.0/4.2. The Compose stack already runs MongoDB 8.0. Your data needs no migration.
3. **`MONGO_URI` now overrides `mongodb_uri` from `config.yaml`.** The Compose file sets `MONGO_URI=mongodb://mongodb:27017/support` for the bot, so if you use an **external database** configured through `mongodb_uri`, the bot silently connects to the bundled MongoDB instead. Fix: in `docker-compose.yml`, under `supportbot` → `environment`, put your connection string in `MONGO_URI`:
   ```yaml
   services:
     supportbot:
       environment:
         - MONGO_URI=mongodb://user:password@your-db-host:27017/support
   ```
   Alternatively, delete the `MONGO_URI` line so `mongodb_uri` from `config.yaml` is used. Native installs that don't set `MONGO_URI` are unaffected.
4. **No 32-bit ARM (`linux/arm/v7`) image any more.** Node 26 has no 32-bit ARM builds, so images are published for `linux/amd64` and `linux/arm64` only. On a 32-bit OS (e.g. older Raspberry Pi OS), pin `bostrot/telegram-support-bot:v5.0.0` or move to a 64-bit OS (arm64).

### Behaviour change

- Edited user messages are re-posted to the staff chat **marked as edited** (`forward_edited_messages: true`). Before, they were forwarded like new messages. Set the option to `false` to get that back.

### Steps

**Docker**
```bash
git pull                                  # new docker-compose.yml / Dockerfile
# external DB? set MONGO_URI in docker-compose.yml first (breaking change 3)
docker compose build --pull supportbot    # or pin bostrot/telegram-support-bot:v6.0.1
docker compose up -d
```

**Native**
```bash
node -v                                   # must be v26 or newer
git pull
npm ci
npm run build
npm run prod
```

### Configuration

Nothing else is required. All new options are documented under [Configuration → Staff Chat & Ticket Options](https://github.com/bostrot/telegram-support-bot/wiki/Configuration#staff-chat--ticket-options), are optional, and keep the previous behaviour:

```yaml
staffchat_thread_id: null
ticket_per_message: false
show_replied_mark: false
forward_edited_messages: true
forward_stickers: false
forward_replies_to_parent: false
allow_user_close: false
allow_broadcast: false
ticket_ref_codes: false
start_keyboard: []
user_commands: []
```

New commands: `/ticket <id>`, `/broadcast` (needs `allow_broadcast`) and `/ref <code>` (needs `ticket_ref_codes`) for staff, `/close` for users (needs `allow_user_close`). Commands and their arguments now work on Signal, Slack and Discord too. New language strings with English defaults: `replied`, `ticketDetails`, `editedMessage`, `broadcastSent`, `closedByUser`, `ticketRef`.

### Upgrading to v6.0.1

A patch release with security fixes. No configuration changes; pull the new image or `git pull && npm ci && npm run build`.

---

## Upgrading to v4.0.0

Since v4 the bot uses the grammY framework instead of telegraf.

1. Add the new settings to your `config.yaml` (see `config-sample.yaml`), in particular `parse_mode: 'Markdown'` and the `autoreply` list.
2. Language strings use Markdown instead of HTML: replace `<br/>` with `\n`, `<b>` with `*…*`, etc.
3. Pull the new version or use the Docker image `bostrot/telegram-support-bot:v4.x.x` and start it. The database needs no changes.

---

## Migrating from v1.x / v2.x to v3.x

### Config File Change (Required)

v3 replaces `config.ts` with `config.yaml`:

1. Copy the sample config and customize it:
   ```bash
   cp config/config-sample.yaml config/config.yaml
   ```
2. Transfer your settings from the old `config.ts` — names are similar but snake_case (see [Configuration](https://github.com/bostrot/telegram-support-bot/wiki/Configuration))
3. Delete or archive the old `config.ts`

| Old config.ts | New config.yaml | Notes |
|--------------|-----------------|-------|
| `staffChatId` | `staffchat_id` | Same value, snake_case naming |
| `parseMode` | `staffchat_parse_mode` | Default `'MarkdownV2'` |
| `helpCommandText` (under help) | `language.helpCommandText` | Moved under `language` section |
| Autoreply entries | `autoreply` array at root level | Same structure, now top-level key |

### SQLite → MongoDB

If a `config/support.db` (SQLite) file exists on startup, the bot migrates it into MongoDB automatically and renames it to `support.old.db`.

---

## Docker Image Updates

```bash
# Update the image tag in docker-compose.yml if you pin a version, then:
docker compose pull
docker compose up -d
```

Images are published to Docker Hub for every git tag (`bostrot/telegram-support-bot:vX.Y.Z` and `:latest`) for amd64 and arm64 (arm/v7 up to v5.0.0).

### Botspace-host Platform

If you're running through [botspace](https://botspace.bostrot.com), use the "Update" button on your bot's edit page to pull the latest image and restart the stack.

---

## Rollback Procedure

If an upgrade causes issues:

1. Stop the bot (`docker compose down`)
2. Revert to your previous image tag in `docker-compose.yml`
3. If you changed `config.yaml`, restore your backed-up copy
4. Restart with `docker compose up -d`

> **Tip:** Always back up `config.yaml` and note your current image tag before upgrading.
