# Addons

Addons extend the bot beyond Telegram by enabling additional communication channels for your staff or customers.

---

## Web Chat Widget

The built-in web chat widget lets you embed a support chat interface on any website, forwarding messages to your staff group just like Telegram does.

### Enabling

Set in `config.yaml`:

```yaml
web_server: true              # Enable the web chat HTTP server
web_server_port: 8080         # Port the server listens on (default: 8080)
web_server_ssl_cert: "../src/web/ssl.crt"   # Path to SSL certificate (optional, for HTTPS)
web_server_ssl_key: "../src/web/ssl.key"    # Path to SSL private key (optional, for HTTPS)
```

### Embedding on Your Website

Add this script tag to your HTML where you want the chat widget to appear:

```html
<script src="http://your-server-ip:8080/chat.js"></script>
```

Replace `your-server-ip` with the public IP or domain of the server running the bot. The widget renders a floating chat box in the corner of your page.

### HTTPS Setup

For production use, configure SSL to serve the widget over HTTPS:

1. Obtain an SSL certificate (e.g., from Let's Encrypt)
2. Set `web_server_ssl_cert` and `web_server_ssl_key` paths in config
3. Update the script source URL to use `https://`:

```html
<script src="https://your-domain.com:8080/chat.js"></script>
```

### Live Demo

See a working example at [erictrenkel.com/chat.html](https://erictrenkel.com/chat.html).

---

## Signal Messenger Integration

Signal integration allows your staff to communicate through the Signal messenger app instead of (or in addition to) Telegram. Users still message via Telegram, but staff can reply from Signal.

### Architecture

The bot uses [signal-cli by AsamK](https://github.com/AsamK/signal-cli) running as a REST API container (`bbernhard/signal-cli-rest-api`). The bot communicates with this service to send and receive Signal messages on behalf of your staff.

> **Note:** Signal integration is currently text-only — files, images, and Signal-specific data types are not forwarded.

### Setup Steps

#### 1. Configure the Bot

```yaml
signal_enabled: true              # Enable Signal integration
signal_number: "+1234567890"      # Your Signal phone number (with country code)
signal_host: "localhost:8080"     # signal-cli REST API container host:port
```

#### 2. Set Up the Signal CLI Container

When running via Docker, a `signal-cli-rest-api` container is included in the per-bot docker-compose stack. It runs alongside your bot with these settings:

- **Image:** `bbernhard/signal-cli-rest-api:latest`
- **Mode:** JSON-RPC (`MODE=json-rpc`)
- **Resources:** 0.75 CPU, 768M RAM (256M reserved)
- **Persistent volume:** Signal state is saved in a named Docker volume

#### 3. Register Your Signal Number

The first time the signal-cli container starts, you need to register your phone number:

1. The container will attempt to generate a QR code for linking a Signal device
2. In the botspace-host hosted environment, scan the QR code from `/bot/{id}/qr` on the bot edit page
3. For self-hosted setups, access the signal-cli REST API directly at `http://signal-container:8080/v1/qrcodelink?device_name=your-device-name` and scan with your Signal app

#### 4. Set Staff Chat Type to Signal

To route all staff communication through Signal instead of Telegram:

```yaml
staffchat_type: 'signal'           # Use Signal for staff communication
staffchat_parse_mode: 'plaintext'  # Signal doesn't support Markdown; use plaintext
```

> **Important:** Signal does not support Markdown formatting. When using `staffchat_type: signal`, set `staffchat_parse_mode` to `'plaintext'` — otherwise messages may display incorrectly.

### Signal QR Code (Hosted on botspace-host)

When running through [botspace](https://botspace.bostrot.com), the service manager automatically downloads the Signal QR code after each bot start/restart. Access it:

1. Go to your bot's edit page
2. The QR code image is displayed in the Signal settings section
3. Scan with your Signal app to link the device

The QR code refreshes every time the bot restarts. If linking fails, wait a few minutes for the signal-cli container to fully initialize and try again.

### Troubleshooting Signal

| Issue | Solution |
|-------|----------|
| QR code not loading | The signal-cli REST API needs 1-2 minutes to start after container launch. Wait and refresh. |
| Messages not sent via Signal | Verify `signal_number` is correct with country code (e.g., `"+14155551234"`) |
| Signal container crashes | Check that sufficient memory is available — signal-cli requires 768M RAM allocation |
| Formatting issues in Signal messages | Set `staffchat_parse_mode: 'plaintext'` when using Signal as staff chat type |
