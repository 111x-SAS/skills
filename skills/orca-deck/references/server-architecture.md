# Orca Deck Server Architecture

Keep the local deck simple, dependency-light (Node.js built-in `http` or Python `http.server`), and strict about secret isolation.

## Directory Layout

```text
<deck-dir>/
  server.mjs              # Local HTTP server + webhook proxy (or server.py)
  public/
    index.html            # Responsive button deck UI (mobile + desktop)
  deck.config.json        # Gitignored, chmod 600: maps bot/hook IDs to webhook URLs
  deck.config.example.json
  .gitignore              # Ignores deck.config.json, .env*, *.log
```

## Config File Format (`deck.config.json`, `chmod 600`)

Support one or multiple Orca bots cleanly by keying entries by a short local ID:

```json
{
  "bots": {
    "ops": {
      "label": "Ops Bot",
      "webhookUrl": "PASTE_FROM_ORCA_COPY_URL"
    },
    "deploy": {
      "label": "Deploy Bot",
      "webhookUrl": "PASTE_FROM_ORCA_COPY_URL"
    }
  }
}
```

- Never serve `deck.config.json` from static file routes.
- Never return `webhookUrl` in any HTTP response, health check, or error message.
- On startup, report only boolean configured status (`"configured": true/false`) per bot ID so the UI knows whether setup is complete.

## One-Time Local Setup Route (Optional)

If the user prefers pasting the **Copy URL** value in the browser rather than editing a file:

- Expose `GET /setup` and `POST /api/setup` **only when `req.socket.remoteAddress` is loopback (`127.0.0.1` or `::1`)** or when no URL is configured yet.
- `POST /api/setup` validates that the string is an `https://` URL, writes it to `deck.config.json` with mode `0600`, and returns `{ "ok": true }` without echoing the URL back.

## Trigger Endpoint (`POST /api/trigger`)

1. Parse JSON body with a strict size limit (for example 16 KB).
2. Validate `bot` against configured bot IDs and `action` against an explicit per-bot allowlist.
3. Validate any optional form parameters (strict types, short max lengths, regex/enum checks for repo names or issue numbers).
4. Build a minimal JSON payload containing only the expected keys (matching the `pick=` list in the Orca automation):
   ```json
   {
     "action": "status",
     "target": "staging",
     "requestedAt": "2026-12-06T01:20:00.000Z"
   }
   ```
5. Send one `POST` request to the bot's configured Orca webhook URL:
   - Header: `Content-Type: application/json`
   - Timeout: `8000` ms (`AbortSignal.timeout(8000)`)
   - Attempts: `1` (do not auto-retry, to avoid duplicate bot runs)
6. Return `{ "ok": true, "status": upstreamStatus }` or a sanitized error (`{ "ok": false, "error": "upstream_failed" }`) without leaking the webhook URL.

## Handling Delivery Failures

- If the upstream `POST` fails or times out, surface a clear status message on the button in the UI so the user knows the bot did not wake.
- Optionally append failed trigger metadata (without secrets) to a local JSONL log in `<deck-dir>/failed-triggers.jsonl` if the user wants an audit trail.

## Debugging With Orca CLI

All `orca webhooks` commands accept `--json` for reliable inspection:

```bash
# Find hook IDs for a bot
orca webhooks list --bot '<bot-name>' --json

# Check automation link, state, and last call
orca webhooks show --hook '<hook-id>' --json

# List recent calls or inspect one call (keys are stripped automatically)
orca webhooks calls --hook '<hook-id>' --json
orca webhooks calls --hook '<hook-id>' --call '<call-id>' --json

# Test a new filter expression against recent calls before editing
orca webhooks check --hook '<hook-id>' --on 'webhook.call where="body.action in ping,status"' --json
```
