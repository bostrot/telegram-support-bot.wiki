# Upgrading the Bot

---

## Version History

| Version | Date | Key Changes |
|---------|------|-------------|
| v1.x.x | 2019-2020 | Initial release, config.ts format |
| v2.x.x | 2020-2021 | MongoDB support, improved ticket handling |
| v3.0.0 | 2022+ | YAML config (`config.yaml`), Docker Compose v2, LiteLLM/AI support, Signal integration, Web Chat widget, Categories with subgroups |

---

## Migrating from v1.x / v2.x to v3.x

### Config File Change (Required)

v3 replaces `config.ts` with `config.yaml`. You must convert your configuration:

1. Copy the sample config and customize it:
   ```bash
   cp resources/config-sample.yaml config/telegram-bot/config.yaml
   ```
2. Transfer your settings from the old `config.ts` to the new YAML file — all setting names are similar but some have changed (see [Configuration](https://github.com/bostrot/telegram-support-bot/wiki/Configuration) for current names)
3. Delete or archive the old `config.ts`

### Key Setting Name Changes

| Old config.ts | New config.yaml | Notes |
|--------------|-----------------|-------|
| `staffChatId` | `staffchat_id` | Same value, snake_case naming |
| `parseMode` | `staffchat_parse_mode` | Changed default from `'Markdown'` to `'MarkdownV2'` |
| `helpCommandText` (under help) | `language.helpCommandText` | Moved under `language` section |
| Autoreply entries | `autoreply` array at root level | Same structure, now top-level key |

### Database (No Action Required)

Your existing MongoDB ticket data is preserved — no migration needed. Old tickets remain open and accessible after upgrade.

---

## Upgrading from v3.x to Latest v3.y

For updates within the v3 series:

1. Pull latest code or update Docker image tag
2. Review `config-sample.yaml` for any new settings added in newer versions
3. Add new settings to your existing `config.yaml` if needed — old settings remain compatible
4. Restart the bot

### New Features Added Over Time

| Feature | Setting(s) | Notes |
|---------|-----------|-------|
| Categories with subgroups | `categories[].subgroups[]` | Non-breaking — add when ready, no config changes required for existing bots |
| LLM auto-reply | `use_llm`, `llm_api_key`, etc. | Disabled by default — opt-in only |
| Signal integration | `signal_enabled`, `signal_number`, `signal_host` | Disabled by default — requires separate signal-cli container setup |
| Web Chat widget | `web_server: true` | Disabled by default — just set to enable |
| Language strings section | `language.*` | Non-breaking — overrides apply on top of defaults |

---

## Docker Image Updates

### Self-hosted Docker Deployment

```bash
# Update docker-compose.yml image tag if using a specific version
docker compose pull
docker compose up -d
```

### Botspace-host Platform

If you're running through [botspace](https://botspace.bostrot.com), upgrades are handled automatically. Use the "Update" button on your bot's edit page to trigger an upgrade to the latest image. The service manager will:

1. Set `status.txt` to `Updating...`
2. Pull the new Docker image
3. Restart the container stack
4. Restore status to `Running` when the health check passes

---

## Rollback Procedure

If an upgrade causes issues:

1. Stop the bot (set `status.txt` to `Stopped`, or use `docker compose down`)
2. Revert to your previous Docker image tag in `docker-compose.yml`
3. If config schema changed, restore your backed-up `config.yaml`
4. Restart with `docker compose up -d`

> **Tip:** Always back up `config.yaml` and note your current image tag before upgrading.
