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
| v5.1 | `/ticket`, `/broadcast`, user `/close`, custom `user_commands`, `start_keyboard`, forum-topic confinement (`staffchat_thread_id`), `ticket_per_message`, edited-message and sticker forwarding, replies mirrored to the parent category, `MONGO_URI` honoured as default |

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

## Upgrading to v5.1

Nothing is required. All new options are documented under [Configuration → Staff Chat & Ticket Options](https://github.com/bostrot/telegram-support-bot/wiki/Configuration#staff-chat--ticket-options) and default to the previous behaviour. Two things to know:

- Edited user messages are now re-posted to the staff chat marked as edited (`forward_edited_messages: true`). Previously they were forwarded like new messages; set the option to `false` to keep that.
- `MONGO_URI` from the environment is now used when `mongodb_uri` is not set in `config.yaml` (the Compose stack sets it). An explicit `mongodb_uri` still wins.

New commands: `/ticket <id>` and `/broadcast` (needs `allow_broadcast`) for staff, `/close` for users (needs `allow_user_close`). New language strings: `replied`, `ticketDetails`, `editedMessage`, `broadcastSent`, `closedByUser`.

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

Images are published to Docker Hub for every git tag (`bostrot/telegram-support-bot:vX.Y.Z` and `:latest`) for amd64, arm64 and arm/v7.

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
