# Comandos prontos — WordPress MCP Connect

Placeholders: `<HOST>` `<PORTA>` `<USER>` `<CHAVE>` `seusite.com.br` `<TOKEN>`. Nunca substituir `<TOKEN>` em arquivo salvo — só na execução.

## 1. SSH (Hostinger)

```bash
# Conectar (porta NÃO é 22 na Hostinger — ver hPanel → Avançado → SSH)
ssh -i ~/.ssh/<CHAVE> -p <PORTA> <USER>@<HOST>

# WP fica em:
cd ~/domains/seusite.com.br/public_html
```

## 2. Reconhecimento do site (WP-CLI, leitura)

```bash
wp core version
wp plugin list --fields=name,status,version
wp theme list --status=active
wp post list --post_type=page --fields=ID,post_title,post_status
wp option get mwai_options --format=json | head -c 500
```

## 3. Rota A — testar Application Password (antes de desistir dela)

```bash
# Criar em wp-admin → Usuários → Perfil → Application Passwords, depois:
curl -s -u '<USER_WP>:<APP_PASSWORD>' https://seusite.com.br/wp-json/wp/v2/users/me
# 200 com JSON do usuário = header chega → pode usar plugin MCP com auth por header
# {"code":"rest_not_logged_in"...} = LiteSpeed comeu o header → Rota B
```

## 4. Rota B — AI Engine (token na URL)

```bash
# 4.1 BACKUP OBRIGATÓRIO antes de mexer no option
wp option get mwai_options --format=json > ~/mwai_options.backup.$(date +%Y%m%d-%H%M%S).json
ls -la ~/mwai_options.backup.*

# 4.2 Instalar/ativar AI Engine (se ainda não tem)
wp plugin install ai-engine --activate

# 4.3 Ligar MCP (module + core) — via patch cirúrgico no JSON
wp option get mwai_options --format=json \
  | python3 -c "import json,sys; o=json.load(sys.stdin); o['module_mcp']=True; o['mcp_core']=True; print(json.dumps(o))" \
  | wp option update mwai_options --format=json

# 4.4 Conferir toggles
wp option get mwai_options --format=json | python3 -c "import json,sys; o=json.load(sys.stdin); print('module_mcp:',o.get('module_mcp'),'| mcp_core:',o.get('mcp_core'))"

# 4.5 Pegar a URL com token: wp-admin → Meow Apps → AI Engine → MCP (ou campo mcp_bearer_token no options)
# Formato: https://seusite.com.br/wp-json/mcp/v1/<TOKEN>
```

## 5. Registrar no Claude Code (PC)

```bash
claude mcp add wordpress --transport http "https://seusite.com.br/wp-json/mcp/v1/<TOKEN>"
claude mcp list          # deve mostrar wordpress: connected (~40 tools com mcp_core)
```

## 6. Smoke test via MCP (dentro do Claude Code)

- `mcp_ping` → pong
- `wp_get_posts` → lista real de posts
- `wp_get_option` em algo inócuo (ex: `blogname`)

## 7. Rollback / revogação

```bash
# Restaurar option do backup
wp option update mwai_options --format=json < ~/mwai_options.backup.<TIMESTAMP>.json

# Matar o token (qualquer um dos dois):
#   a) regenerar token no AI Engine (wp-admin → AI Engine → MCP)
#   b) desligar o módulo:
wp option get mwai_options --format=json \
  | python3 -c "import json,sys; o=json.load(sys.stdin); o['mcp_core']=False; print(json.dumps(o))" \
  | wp option update mwai_options --format=json

# Remover registro local
claude mcp remove wordpress
```

## 8. Anti-pegadinhas de execução

- Rodar comandos SSH em **uma linha** (PowerShell → ssh → bash: multilinha e aspas internas quebram).
- `wp` na Hostinger já vem instalado no PATH do usuário SSH.
- Se `python3` não existir no host, usar `php -r` para o patch do JSON.
- O assistente executa tudo; usuário só aprova.
