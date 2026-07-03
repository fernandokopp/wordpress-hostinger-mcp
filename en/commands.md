# Ready-to-run commands — WordPress → Claude Code MCP

Placeholders: `<HOST>` `<PORT>` `<USER>` `<KEY>` `yoursite.com` `<TOKEN>`. Never substitute `<TOKEN>` into a saved file — only at execution time.

## 1. SSH (shared hosting)

```bash
# Connect (on Hostinger the port is NOT 22 — see hPanel → Advanced → SSH)
ssh -i ~/.ssh/<KEY> -p <PORT> <USER>@<HOST>

# WordPress usually lives at:
cd ~/domains/yoursite.com/public_html
```

## 2. Site recon (WP-CLI, read-only)

```bash
wp core version
wp plugin list --fields=name,status,version
wp theme list --status=active
wp post list --post_type=page --fields=ID,post_title,post_status
wp option get mwai_options --format=json | head -c 500
```

## 3. Route A — test the Application Password (before giving up on it)

```bash
# Create it in wp-admin → Users → Profile → Application Passwords, then:
curl -s -u '<WP_USER>:<APP_PASSWORD>' https://yoursite.com/wp-json/wp/v2/users/me
# 200 with your user JSON = header survives → any header-auth MCP plugin works
# {"code":"rest_not_logged_in"...} = LiteSpeed ate the header → Route B
```

## 4. Route B — AI Engine (token in URL)

```bash
# 4.1 MANDATORY BACKUP before touching the option
wp option get mwai_options --format=json > ~/mwai_options.backup.$(date +%Y%m%d-%H%M%S).json
ls -la ~/mwai_options.backup.*

# 4.2 Install/activate AI Engine (if not present)
wp plugin install ai-engine --activate

# 4.3 Enable MCP (module + core) — surgical JSON patch
wp option get mwai_options --format=json \
  | python3 -c "import json,sys; o=json.load(sys.stdin); o['module_mcp']=True; o['mcp_core']=True; print(json.dumps(o))" \
  | wp option update mwai_options --format=json

# 4.4 Verify the toggles
wp option get mwai_options --format=json | python3 -c "import json,sys; o=json.load(sys.stdin); print('module_mcp:',o.get('module_mcp'),'| mcp_core:',o.get('mcp_core'))"

# 4.5 Grab the tokenized URL: wp-admin → Meow Apps → AI Engine → MCP
# Format: https://yoursite.com/wp-json/mcp/v1/<TOKEN>
```

## 5. Register in Claude Code (local machine)

```bash
claude mcp add wordpress --transport http "https://yoursite.com/wp-json/mcp/v1/<TOKEN>"
claude mcp list          # should show wordpress: connected (~40 tools with mcp_core)
```

## 6. Smoke test via MCP (inside Claude Code)

- `mcp_ping` → pong
- `wp_get_posts` → real post list
- `wp_get_option` on something harmless (e.g. `blogname`)

## 7. Rollback / revocation

```bash
# Restore the option from backup
wp option update mwai_options --format=json < ~/mwai_options.backup.<TIMESTAMP>.json

# Kill the token (either one):
#   a) regenerate it in AI Engine (wp-admin → AI Engine → MCP)
#   b) switch the module off:
wp option get mwai_options --format=json \
  | python3 -c "import json,sys; o=json.load(sys.stdin); o['mcp_core']=False; print(json.dumps(o))" \
  | wp option update mwai_options --format=json

# Remove the local registration
claude mcp remove wordpress
```

## 8. Gotchas

- Run SSH commands as **one line** (PowerShell → ssh → bash: multi-line and inner quotes break).
- `wp` (WP-CLI) ships preinstalled in the SSH user's PATH on Hostinger.
- If the host has no `python3`, use `php -r` for the JSON patch.
- If you're an AI agent doing this for a non-technical user: execute everything yourself; the user only approves.
