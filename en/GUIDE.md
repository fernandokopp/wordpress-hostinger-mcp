# Connecting a self-hosted WordPress to Claude Code via MCP

Reusable process for wiring **any self-hosted WordPress** (not WordPress.com!) into Claude Code as an MCP server, giving the agent ~40 read/write tools (posts, pages, media, options, users, terms, comments).

> Battle-tested July 2026 on shared LiteSpeed hosting (Hostinger), WordPress 7.0, PHP 8.3, AI Engine 3.5.7 free.

## Prerequisites

1. **Admin** access to wp-admin, OR SSH access to the server (Hostinger: hPanel → Advanced → SSH — note the custom port, it is NOT 22).
2. Claude Code installed locally.
3. Know whether the host runs **LiteSpeed** (Hostinger shared = yes) — this decides the route.

## Four different credentials — don't mix them up

| Credential | Used for | Lives in |
|---|---|---|
| SSH key | Terminal on the server | `~/.ssh/` on your machine |
| Hosting panel password | hPanel / cPanel web UI | Password manager |
| Application Password | WordPress REST API | wp-admin → Users → Profile |
| MCP token (AI Engine) | Claude Code ↔ WordPress | `mwai_options` in the DB + local MCP registration |

Also: the claude.ai "WordPress.com" connector only works for sites hosted at Automattic — it will never connect a self-hosted site. That's what this guide is for.

## Decision flow

```
Does the server run LiteSpeed / Hostinger shared hosting?
│
├─ NO (own VPS with Apache/Nginx)
│   └─ ROUTE A: REST + Application Password
│       1. wp-admin → Users → Profile → Application Passwords → create one
│       2. Test: curl -u 'user:app-pass' https://yoursite.com/wp-json/wp/v2/users/me
│       3. 200 OK? → use your MCP plugin of choice with header auth
│       4. rest_not_logged_in? → fall through to ROUTE B
│
└─ YES (or Route A failed with rest_not_logged_in)
    └─ ROUTE B: AI Engine with token-in-URL   ← the one that works on Hostinger
        1. Do NOT waste time on .htaccess fixes (tested, they fail — see troubleshooting.md)
        2. Install the "AI Engine" plugin (Meow Apps, free)
        3. Enable module_mcp + mcp_core (ALWAYS back up the option first — see Security)
        4. Copy the tokenized URL: https://yoursite.com/wp-json/mcp/v1/<TOKEN>
        5. Register it: claude mcp add wordpress --transport http "https://yoursite.com/wp-json/mcp/v1/<TOKEN>"
        6. Validate: the mcp_ping tool must answer
```

### Why Route A fails on LiteSpeed

LiteSpeed (default config on Hostinger shared) **drops the `Authorization` header** before PHP sees it. WordPress never receives the credential → `rest_not_logged_in` (401) even with a perfectly valid Application Password. The two classic `.htaccess` fixes:

1. `RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]`
2. `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1`

were both tested on Hostinger shared hosting and **did not work**. Route B doesn't depend on any header — the token travels in the URL.

### Known limits of Route B (AI Engine free 3.5.7)

- `mcp_core=true` → ~40 tools: `wp_*` (posts, pages, media, options, terms, users, comments) + `mwai_*` (image/vision) + `mcp_ping`.
- `mcp_themes` and `mcp_plugins` are **Pro** modules — the option keys exist in free but are dead without the paid plugin. Don't insist; manage themes/plugins via SSH/WP-CLI instead.
- The token rides in the URL → it appears in server access logs. Treat the whole URL as a secret.

## Security protocol (non-negotiable)

1. **Back up BEFORE writing** any option:
   ```bash
   wp option get mwai_options --format=json > ~/mwai_options.backup.$(date +%Y%m%d-%H%M%S).json
   ```
2. **Rollback:** re-import the backup with `wp option update mwai_options --format=json < file`.
3. **Never write to any file/repo/note:** the MCP token, Application Passwords, SSH private keys, panel passwords. In docs, always use `<TOKEN>` placeholders.
4. **Revocation:** regenerate the token in AI Engine (Settings → MCP) OR flip `mcp_core`/`module_mcp` off → the old token dies instantly. Then `claude mcp remove wordpress` and re-add with the new URL.
5. **SSH key leak:** remove the public key from the hosting panel and generate a new pair. The private key never leaves `~/.ssh/`.

## Final validation checklist

- [ ] `claude mcp list` shows the `wordpress` server as connected
- [ ] `mcp_ping` answers
- [ ] `wp_get_posts` lists real site content
- [ ] The `mwai_options` backup exists on the server (`ls ~/mwai_options.backup.*`)
- [ ] No token/password ended up in any repo or note
