# hermes-bale-plugin

A standalone Bale gateway plugin for [Hermes Agent](https://github.com/NousResearch/hermes-agent).

Bale's Bot API is Telegram-compatible. This plugin reuses the Hermes Telegram adapter and overrides the API base URL, bot token, and allowed-user configuration.

## Install

```bash
git clone https://github.com/md6ba/hermes-bale-plugin.git
cd hermes-bale-plugin
mkdir -p ~/.hermes/plugins/bale
cp adapter.py __init__.py plugin.yaml ~/.hermes/plugins/bale/
```

## Configure

Add the bot token to `~/.hermes/.env`. Never commit this file.

```ini
BALE_BOT_TOKEN=your-bale-bot-token

# Optional: comma-separated numeric Bale user IDs allowed to use the bot.
# Replace with the intended user ID(s).
BALE_ALLOWED_USERS=YOUR_BALE_USER_ID

# Optional: default Bale chat ID for cron/notification delivery.
# Replace with the intended chat ID.
BALE_HOME_CHANNEL=YOUR_BALE_CHAT_ID

# Optional: allow all Bale users (use only when intended).
# BALE_ALLOW_ALL_USERS=1
```

Enable the plugin in `~/.hermes/config.yaml`:

```yaml
plugins:
  enabled:
    - bale
```

Restart the Hermes gateway:

```bash
hermes gateway restart
journalctl --user -u hermes-gateway.service | grep -i bale
```

## Notes

- `base_url` must end in `/bot`.
- The Telegram adapter's inbound authorization gate may also require the Bale user ID in `TELEGRAM_ALLOWED_USERS`, unless the authorization method is overridden.
- A bot cannot message itself; test by sending it a message from the Bale app.
- This plugin is intended to run alongside a Hermes Agent checkout.

## Files

| File | Purpose |
|---|---|
| `plugin.yaml` | Plugin manifest |
| `__init__.py` | Plugin entry point |
| `adapter.py` | Bale adapter |

## License

MIT
