# Configuração

## Variáveis

O arquivo `.env.example` lista nomes de variáveis com valores vazios. Use `.env` apenas localmente, se o seu ambiente precisar de variáveis fora do cofre do n8n.

| Variável | Finalidade |
| --- | --- |
| `N8N_BASE_URL` | URL base do n8n. |
| `MISP_BASE_URL` | URL base do MISP. |
| `MCP_SERVER_URL` | URL do servidor MCP. |
| `ELASTIC_BASE_URL` | URL base do Elastic. |
| `GRAFANA_BASE_URL` | URL base do Grafana. |
| `PROMETHEUS_BASE_URL` | URL base do Prometheus. |
| `N8N_API_KEY` | Chave n8n, quando não gerenciada exclusivamente via credencial. |
| `MISP_API_KEY` | Chave MISP, preferencialmente no cofre do n8n. |
| `MCP_BEARER_TOKEN` | Token MCP, preferencialmente no cofre do n8n. |
| `GEMINI_API_KEY` | Chave Gemini, preferencialmente no cofre do n8n. |
| `ELASTIC_API_KEY` | Chave Elastic, preferencialmente no cofre do n8n. |
| `GRAFANA_SERVICE_ACCOUNT_TOKEN` | Token Grafana, quando necessário. |
| `WEBHOOK_SHARED_SECRET` | Segredo compartilhado para webhooks, quando adotado. |

## Placeholders de endpoint

Os workflows podem usar placeholders seguros:

- `https://SEU-N8N.exemplo.com`
- `https://SEU-MISP.exemplo.com`
- `https://SEU-MCP.exemplo.com`
- `https://SEU-ELASTIC.exemplo.com`
- `https://SEU-GRAFANA.exemplo.com`

Substitua esses valores apenas no ambiente operacional, nunca por commit público contendo dados reais.

## Ordem recomendada

1. Criar credenciais no n8n.
2. Importar workflows.
3. Selecionar credenciais nos nodes.
4. Configurar endpoints.
5. Testar payloads fictícios.
6. Revisar logs e auditoria.
7. Ativar apenas os fluxos aprovados.
