# Conectando um WordPress auto-hospedado ao Claude Code via MCP

Processo reutilizável para ligar **qualquer WordPress auto-hospedado** (não WordPress.com!) ao Claude Code como servidor MCP, dando ao agente ~40 tools de leitura/escrita (posts, páginas, mídia, options, usuários, termos, comentários).

> Testado em julho/2026 em hospedagem compartilhada LiteSpeed (Hostinger), WordPress 7.0, PHP 8.3, AI Engine 3.5.7 free.

## Pré-requisitos

1. Acesso **admin** ao wp-admin OU acesso SSH ao servidor (Hostinger: hPanel → Avançado → SSH — a porta é customizada, NÃO é a 22).
2. Claude Code instalado no PC.
3. Saber se o host roda **LiteSpeed** (Hostinger compartilhada = sim) — isso decide a rota.

## São 4 credenciais diferentes — não misturar

| Credencial | Serve para | Onde vive |
|---|---|---|
| Chave SSH | Terminal no servidor | `~/.ssh/` no seu PC |
| Senha do painel | hPanel / cPanel web | Gerenciador de senhas |
| Application Password | REST API do WP | wp-admin → Usuários → Perfil |
| Token MCP (AI Engine) | Claude Code ↔ WordPress | `mwai_options` no banco + registro MCP local |

E mais: o conector "WordPress.com" do claude.ai só funciona para sites hospedados na Automattic — nunca vai conectar um site auto-hospedado. Para isso existe este guia.

## Fluxo de decisão

```
Servidor roda LiteSpeed / Hostinger compartilhada?
│
├─ NÃO (VPS próprio com Apache/Nginx)
│   └─ ROTA A: REST + Application Password
│       1. wp-admin → Usuários → Perfil → Application Passwords → criar
│       2. Testar: curl -u 'user:app-pass' https://seusite.com.br/wp-json/wp/v2/users/me
│       3. 200 OK? → usar plugin MCP de preferência com auth por header
│       4. rest_not_logged_in? → cair na ROTA B
│
└─ SIM (ou a Rota A falhou com rest_not_logged_in)
    └─ ROTA B: AI Engine com token na URL   ← a que funciona na Hostinger
        1. NÃO perder tempo com fixes de .htaccess (testados, falham — ver troubleshooting.md)
        2. Instalar o plugin "AI Engine" (Meow Apps, free)
        3. Ligar module_mcp + mcp_core (SEMPRE com backup do option antes — ver Segurança)
        4. Copiar a URL com token: https://seusite.com.br/wp-json/mcp/v1/<TOKEN>
        5. Registrar: claude mcp add wordpress --transport http "https://seusite.com.br/wp-json/mcp/v1/<TOKEN>"
        6. Validar: a tool mcp_ping tem que responder
```

### Por que a Rota A falha em LiteSpeed

O LiteSpeed (config padrão da Hostinger compartilhada) **descarta o header `Authorization`** antes do PHP. O WordPress nunca recebe a credencial → `rest_not_logged_in` (401) mesmo com Application Password perfeitamente válida. Os dois fixes clássicos de `.htaccess`:

1. `RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]`
2. `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1`

foram testados em Hostinger compartilhada e **não funcionaram**. A Rota B não depende de header nenhum — o token viaja na URL.

### Limitações conhecidas da Rota B (AI Engine free 3.5.7)

- `mcp_core=true` → ~40 tools: `wp_*` (posts, pages, media, options, terms, users, comments) + `mwai_*` (image/vision) + `mcp_ping`.
- `mcp_themes` e `mcp_plugins` são módulos **Pro** — as chaves existem no free mas são mortas sem o plugin pago. Não insistir; administrar temas/plugins via SSH/WP-CLI.
- O token vai na URL → aparece nos access logs do servidor. Tratar a URL inteira como segredo.

## Protocolo de segurança (inegociável)

1. **Backup ANTES de escrever** qualquer option:
   ```bash
   wp option get mwai_options --format=json > ~/mwai_options.backup.$(date +%Y%m%d-%H%M%S).json
   ```
2. **Rollback:** reimportar o backup com `wp option update mwai_options --format=json < arquivo`.
3. **Nunca gravar em arquivo/repo/nota:** token MCP, Application Password, chave SSH privada, senha de painel. Em docs, sempre placeholder `<TOKEN>`.
4. **Revogação:** regenerar o token no AI Engine (Settings → MCP) OU desligar `mcp_core`/`module_mcp` → o token antigo morre na hora. Depois `claude mcp remove wordpress` e re-add com a URL nova.
5. **Chave SSH vazou:** remover a pública do painel e gerar par novo. A privada nunca sai de `~/.ssh/`.

## Checklist de validação final

- [ ] `claude mcp list` mostra o servidor `wordpress` como connected
- [ ] `mcp_ping` responde
- [ ] `wp_get_posts` lista conteúdo real do site
- [ ] Backup do `mwai_options` existe no servidor (`ls ~/mwai_options.backup.*`)
- [ ] Nenhum token/senha foi parar em repo ou nota
