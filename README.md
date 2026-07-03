# wordpress-hostinger-mcp

Connect **any self-hosted WordPress** site to [Claude Code](https://claude.com/claude-code) via MCP — including shared hosts (Hostinger/LiteSpeed) where the standard REST + Application Password route silently fails.

Conecte **qualquer WordPress auto-hospedado** ao Claude Code via MCP — inclusive em hospedagem compartilhada (Hostinger/LiteSpeed), onde a rota padrão REST + Application Password falha silenciosamente.

## Why this exists / Por que existe

On Hostinger shared hosting (and other LiteSpeed setups), the `Authorization` header is dropped before it reaches PHP. WordPress never sees your Application Password and every authenticated REST call returns `rest_not_logged_in` (401) — **even with correct credentials**. The two classic `.htaccess` fixes do **not** work there. The route that works: the free **AI Engine** plugin (Meow Apps) exposing an MCP endpoint with the **token in the URL**, which doesn't depend on headers at all.

Na Hostinger compartilhada (e outros setups LiteSpeed), o header `Authorization` é descartado antes de chegar no PHP. O WordPress nunca vê sua Application Password e toda chamada REST autenticada devolve `rest_not_logged_in` (401) — **mesmo com credencial correta**. Os dois fixes clássicos de `.htaccess` **não** funcionam lá. A rota que funciona: o plugin gratuito **AI Engine** (Meow Apps) expondo um endpoint MCP com o **token na URL**, que não depende de header nenhum.

## Contents / Conteúdo

| File | Idioma | What |
|---|---|---|
| [`en/GUIDE.md`](en/GUIDE.md) | 🇺🇸 EN | Decision flow (REST route vs token-in-URL route) + security protocol |
| [`en/troubleshooting.md`](en/troubleshooting.md) | 🇺🇸 EN | Real error → cause → fix table |
| [`en/commands.md`](en/commands.md) | 🇺🇸 EN | Copy-paste ready commands |
| [`pt-br/GUIA.md`](pt-br/GUIA.md) | 🇧🇷 PT | Fluxo de decisão + protocolo de segurança |
| [`pt-br/troubleshooting.md`](pt-br/troubleshooting.md) | 🇧🇷 PT | Tabela erro real → causa → solução |
| [`pt-br/comandos.md`](pt-br/comandos.md) | 🇧🇷 PT | Comandos prontos para colar |

## Quick start (TL;DR)

```bash
# 1. Test if the standard route works on your host (spoiler: not on LiteSpeed shared)
curl -s -u 'wp_user:application-password' https://yoursite.com/wp-json/wp/v2/users/me
# → {"code":"rest_not_logged_in"} with a CORRECT password? Your host eats the Authorization header.

# 2. Install AI Engine (free), enable the MCP module + core tools, copy the tokenized URL, then:
claude mcp add wordpress --transport http "https://yoursite.com/wp-json/mcp/v1/<TOKEN>"

# 3. Verify inside Claude Code: the mcp_ping tool should answer, wp_get_posts should list content.
```

## Versions note / Nota de versões

Tested July 2026 with: **WordPress 7.0**, **PHP 8.3**, **AI Engine 3.5.7 (free)**, Hostinger shared hosting (LiteSpeed), Claude Code CLI. With `mcp_core` enabled, AI Engine exposes **~40 tools** (posts, pages, media, options, users, terms, comments + ping). Theme/plugin management tools (`mcp_themes`, `mcp_plugins`) require **AI Engine Pro** — the option keys exist in free but are dead without the paid plugin.

Testado em julho/2026 com WordPress 7.0, PHP 8.3, AI Engine 3.5.7 (free), Hostinger compartilhada (LiteSpeed), Claude Code CLI. Detalhes acima.

## ⚠️ Security / Segurança — use at your own risk / use por sua conta e risco

- This gives an AI agent **read/write access to your WordPress database options, posts and users**. Understand what that means before enabling it. **Use at your own risk.**
- The MCP token rides in the URL → it shows up in server access logs. Treat the full URL as a secret. If exposed, regenerate the token in AI Engine (old one dies instantly).
- **Always back up the `mwai_options` option before writing to it** (commands included). A malformed JSON takes the whole plugin down.
- Never commit tokens, Application Passwords, SSH private keys or panel passwords to any repo — this repo uses `<TOKEN>`-style placeholders everywhere, do the same.

- Isto dá a um agente de IA **acesso de leitura/escrita a options, posts e usuários do seu WordPress**. Entenda o que isso significa antes de ligar. **Use por sua conta e risco.**
- O token MCP viaja na URL → aparece nos access logs do servidor. Trate a URL inteira como segredo. Se vazar, regenere o token no AI Engine (o antigo morre na hora).
- **Sempre faça backup do option `mwai_options` antes de escrever nele** (comandos inclusos).
- Nunca commite tokens, Application Passwords, chave SSH privada ou senha de painel — este repo usa placeholders `<TOKEN>` em tudo, faça o mesmo.

## License / Licença

[MIT](LICENSE)
