# Troubleshooting — WordPress MCP Connect

Erros REAIS observados na sessão de 03/07/2026 (Hostinger compartilhada + LiteSpeed + WP 7.0 + AI Engine 3.5.7), mais os clássicos de confusão de credencial.

## Tabela erro → causa → solução

| # | Sintoma / erro | Causa real | Solução |
|---|---|---|---|
| 1 | `rest_not_logged_in` (401) na REST com Application Password CORRETA | LiteSpeed descarta o header `Authorization` antes do PHP — o WP nunca vê a credencial | NÃO é senha errada. Ir para a Rota B (AI Engine, token na URL). Não gastar tempo no .htaccess (ver #2) |
| 2 | `.htaccess` com `RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]` não resolve o #1 | Em Hostinger compartilhada o LiteSpeed ignora/derruba o env antes do PHP-FPM | Testado 03/07/2026: falhou. Idem o fix `SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1`. Aceitar e usar token na URL |
| 3 | Tools `mcp_themes` / `mcp_plugins` não aparecem mesmo com as chaves `true` no options | São módulos do AI Engine **Pro** — chave sem plugin pago é morta | Ou compra o Pro, ou administra temas/plugins via SSH/WP-CLI |
| 4 | `claude mcp add` ok mas servidor aparece como failed/0 tools | Token errado na URL, ou `module_mcp`/`mcp_core` desligado | Conferir toggles no `mwai_options`; regenerar token no AI Engine; re-add com URL nova |
| 5 | Usuário fornece "a senha" e nada funciona | Confusão entre as 4 credenciais: chave SSH ≠ token MCP ≠ Application Password ≠ senha do painel | Mostrar a tabela de credenciais da GUIA.md e identificar QUAL credencial a operação pede |
| 6 | Comando SSH/WP-CLI multilinha colado no PowerShell quebra (`>>` infinito, aspas comidas) | PowerShell trata quebra de linha/aspas diferente de bash | O assistente executa os comandos ele mesmo, em uma linha. Nunca ditar para o usuário colar |
| 7 | Conector "WordPress.com" do claude.ai não conecta o site | WordPress.com ≠ WordPress auto-hospedado; o conector oficial só serve para sites hospedados na Automattic | Usar MCP próprio (esta skill), não o conector WordPress.com |
| 8 | Medo de escrever no `mwai_options` e quebrar o plugin | Option é um JSON grande; um typo derruba o AI Engine inteiro | SEMPRE `wp option get mwai_options --format=json > backup` antes; rollback com `wp option update` |
| 9 | `Permission denied (publickey)` no SSH Hostinger | Porta errada (padrão é 22, Hostinger usa porta alta customizada — ver no hPanel) ou chave não cadastrada no painel | Conferir porta/usuário no hPanel → Avançado → SSH; cadastrar a chave pública lá |
| 10 | Token aparece em log/print | Token na URL é visível em access logs e em qualquer echo da URL | Tratar URL inteira como segredo; se exposta, regenerar token (revogação na GUIA.md §Segurança) |

## Diagnóstico rápido (ordem)

```bash
# 1. REST pública responde? (sem auth)
curl -s https://seusite.com.br/wp-json/ | head -c 200

# 2. Auth por header chega no PHP? (se 401 rest_not_logged_in com credencial certa → LiteSpeed)
curl -s -u 'usuario:app-password' https://seusite.com.br/wp-json/wp/v2/users/me

# 3. Endpoint MCP do AI Engine vivo?
curl -s -X POST "https://seusite.com.br/wp-json/mcp/v1/<TOKEN>" -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | head -c 300

# 4. Registro local ok?
claude mcp list
```

Interpretação: #1 falha → problema de site/firewall, não de auth. #2 = `rest_not_logged_in` → Rota B direto. #3 falha → toggles/token no servidor. #4 failed → re-registrar.
