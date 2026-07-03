# Troubleshooting — WordPress → Claude Code MCP

Real errors observed on shared LiteSpeed hosting (Hostinger, July 2026, WP 7.0 + AI Engine 3.5.7), plus the classic credential mix-ups.

## Error → cause → fix

| # | Symptom / error | Real cause | Fix |
|---|---|---|---|
| 1 | `rest_not_logged_in` (401) on REST with a CORRECT Application Password | LiteSpeed drops the `Authorization` header before PHP — WordPress never sees the credential | It is NOT a wrong password. Go to Route B (AI Engine, token in URL). Don't burn time on .htaccess (see #2) |
| 2 | `.htaccess` fix `RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]` doesn't fix #1 | On shared LiteSpeed hosting the env never survives to PHP | Tested: failed. Same for `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1`. Accept it and use token-in-URL |
| 3 | `mcp_themes` / `mcp_plugins` tools missing even with the option keys set to `true` | They are AI Engine **Pro** modules — a key without the paid plugin is dead | Buy Pro, or manage themes/plugins via SSH/WP-CLI |
| 4 | `claude mcp add` succeeds but the server shows failed / 0 tools | Wrong token in the URL, or `module_mcp`/`mcp_core` disabled | Check the toggles in `mwai_options`; regenerate the token; re-add with the new URL |
| 5 | User supplies "the password" and nothing works | Mixing up the 4 credentials: SSH key ≠ MCP token ≠ Application Password ≠ hosting panel password | Identify WHICH credential the operation actually needs (table in GUIDE.md) |
| 6 | Multi-line SSH/WP-CLI command pasted into PowerShell breaks (endless `>>`, eaten quotes) | PowerShell treats line breaks/quotes differently from bash | Run commands as one line; if you're an AI agent, execute them yourself instead of dictating them |
| 7 | claude.ai "WordPress.com" connector won't connect the site | WordPress.com ≠ self-hosted WordPress; the official connector only covers Automattic-hosted sites | Use your own MCP endpoint (this guide) |
| 8 | Fear of writing to `mwai_options` and breaking the plugin | The option is one big JSON; one typo takes the whole AI Engine down | ALWAYS `wp option get mwai_options --format=json > backup` first; rollback with `wp option update` |
| 9 | `Permission denied (publickey)` on SSH to shared hosting | Wrong port (default 22 vs the panel's custom port) or public key not registered in the panel | Check port/user in the hosting panel (Hostinger: hPanel → Advanced → SSH); register your public key there |
| 10 | Token shows up in a log/screenshot | Token-in-URL is visible in access logs and any echo of the URL | Treat the full URL as a secret; if exposed, regenerate the token (revocation in GUIDE.md §Security) |

## Fast diagnosis (in order)

```bash
# 1. Does public REST answer? (no auth)
curl -s https://yoursite.com/wp-json/ | head -c 200

# 2. Does header auth reach PHP? (401 rest_not_logged_in with a correct credential → LiteSpeed)
curl -s -u 'wpuser:app-password' https://yoursite.com/wp-json/wp/v2/users/me

# 3. Is the AI Engine MCP endpoint alive?
curl -s -X POST "https://yoursite.com/wp-json/mcp/v1/<TOKEN>" -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | head -c 300

# 4. Local registration OK?
claude mcp list
```

Reading it: #1 fails → site/firewall problem, not auth. #2 = `rest_not_logged_in` → go straight to Route B. #3 fails → server-side toggles/token. #4 failed → re-register.
