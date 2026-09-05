# Addons

Addons extend the bot beyond Telegram by enabling additional communication channels for your staff or customers. Addons are started automatically when their `*_enabled` flag is set in `config.yaml`.

| Addon | Status | Enable with | Can be the staff chat (`staffchat_type`)? |
|-------|--------|-------------|--------------------------------------------|
| Telegram | stable | always on (`bot_token`) | yes (`telegram`) |
| Signal | stable, text only | `signal_enabled: true` | yes (`signal`) |
| Web chat | stable | `web_server: true` | no — users only |
| Slack | experimental | `slack_enabled: true` | no |
| Discord | experimental | `discord_enabled: true` | no |

---

## Web Chat Widget

The built-in web chat widget lets you embed a support chat interface on any website, forwarding messages to your staff group just like Telegram does. Web visitors get a ticket like any other user (their id starts with `WEB`).

### Enabling

Set in `config.yaml`:

```yaml
web_server: true              # Enable the web chat HTTP server
web_server_port: 8080         # Port the server listens on (default: 8080)
web_server_ssl_cert: "../src/web/ssl.crt"   # Path to SSL certificate (optional, for HTTPS)
web_server_ssl_key: "../src/web/ssl.key"    # Path to SSL private key (optional, for HTTPS)
```

When running with Docker Compose, port `8080` of the `supportbot` service is already published.

### Embedding on Your Website

Add this script tag to your HTML where you want the chat widget to appear:

```html
<script src="http://your-server-ip:8080/chat.js"></script>
```

Replace `your-server-ip` with the public IP or domain of the server running the bot. The widget renders a floating chat box in the corner of your page and talks to the bot over Socket.IO.

### HTTPS Setup

For production use, configure SSL to serve the widget over HTTPS:

1. Obtain an SSL certificate (e.g., from Let's Encrypt)
2. Set `web_server_ssl_cert` and `web_server_ssl_key` paths in config
3. Update the script source URL to use `https://`:

```html
<script src="https://your-domain.com:8080/chat.js"></script>
```

### Business hours

The `web_chat.business_hours` block applies to **all** channels, not only the widget: outside the configured hours users receive `language.businessHoursClosed` (or `offline_message`) and the message is not forwarded.

```yaml
web_chat:
  business_hours:
    enabled: true
    start: "09:00"
    end: "18:00"
    timezone: "Europe/Berlin"     # IANA timezone, default UTC
    offline_message: ""           # optional override for language.businessHoursClosed
```

> The other `web_chat` keys in `config-sample.yaml` (`greeting`, `primary_color`, `logo_url`, `position`, `pre_chat_form`) are reserved for a future widget and are currently ignored.

### Live Demo

See a working example at [erictrenkel.com/chat.html](https://erictrenkel.com/chat.html).

---

## Signal Messenger Integration

Signal integration allows your staff to communicate through the Signal messenger app instead of (or in addition to) Telegram. Users still message via Telegram, but staff can reply from Signal.

### Architecture

The bot uses [signal-cli by AsamK](https://github.com/AsamK/signal-cli) running as a REST API container (`bbernhard/signal-cli-rest-api`, JSON-RPC mode). The bot talks to it over a WebSocket to send and receive Signal messages on behalf of your staff.

> **Note:** Signal integration is currently text-only — files, images, and Signal-specific data types are not forwarded.

### Setup Steps

#### 1. Configure the Bot

```yaml
signal_enabled: true              # Enable Signal integration
signal_number: "+1234567890"      # Your Signal phone number (with country code)
signal_host: "localhost:40153"    # signal-cli REST API host:port (Docker Compose default)
```

Inside the Compose stack the service is also reachable as `signal-cli:8080`.

#### 2. Set Up the Signal CLI Container

The `signal-cli` service in `docker-compose.yml` runs alongside the bot:

- **Image:** `bbernhard/signal-cli-rest-api:latest`
- **Mode:** JSON-RPC (`MODE=json-rpc`)
- **Port:** `127.0.0.1:40153` → container `8080`
- **Persistent volume:** Signal state is saved in the named Docker volume `signal`

#### 3. Register Your Signal Number

The first time the signal-cli container starts, you need to link the phone number:

1. Open `http://localhost:40153/v1/qrcodelink?device_name=support-bot` in a browser
2. Scan the QR code with your Signal app (Linked devices → Link new device)
3. On [botspace](https://botspace.bostrot.com) the QR code is shown on the bot's edit page instead

#### 4. Set Staff Chat Type to Signal

To route all staff communication through Signal instead of Telegram:

```yaml
staffchat_type: 'signal'           # Use Signal for staff communication
staffchat_parse_mode: 'plaintext'  # Signal doesn't support Markdown; use plaintext
```

> **Important:** Signal does not support Markdown formatting. When using `staffchat_type: signal`, set `staffchat_parse_mode` to `'plaintext'` — otherwise messages may display incorrectly.

### Troubleshooting Signal

| Issue | Solution |
|-------|----------|
| QR code not loading | The signal-cli REST API needs 1-2 minutes to start after container launch. Wait and refresh. |
| Messages not sent via Signal | Verify `signal_number` is correct with country code (e.g., `"+14155551234"`) |
| Signal container crashes / disk fills up | signal-cli needs ~768M RAM. It also extracts native libraries into `/tmp` on every restart — clean `/tmp/libsignal*` inside the container occasionally, or mount a tmpfs there. |
| Formatting issues in Signal messages | Set `staffchat_parse_mode: 'plaintext'` when using Signal as staff chat type |

---

## Slack (experimental)

Connects the bot to a Slack workspace over the RTM API and registers the usual command handlers there.

```yaml
slack_enabled: true
slack_bot_token: 'xoxb-...'        # Bot User OAuth token
slack_channel_id: 'C012ABC3DEF'    # channel id (or #channel-name)
```

Requires a Slack app with a bot user and the `chat:write`, `files:write` and RTM permissions. `staffchat_type: slack` is **not** supported yet — the staff chat must stay on Telegram or Signal.

## Discord (experimental)

Connects the bot to a Discord server over the gateway and registers the command handlers in the configured channel.

```yaml
discord_enabled: true
discord_bot_token: '...'                  # token from the Discord Developer Portal
discord_channel_id: '123456789012345678'  # text channel id
```

The bot needs the *Message Content* intent. As with Slack, `staffchat_type: discord` is not supported yet.
