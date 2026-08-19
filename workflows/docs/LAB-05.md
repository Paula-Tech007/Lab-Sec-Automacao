# ◈ LAB-05 — MCP Client — Base Segura

> Cliente MCP determinístico com allowlist e deny-by-default.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-05 — MCP Client — Base Segura |
| Arquivo | `LAB-05-MCP-Client-Base-Segura.json` |
| Status atual | ESTRUTURADO / TESTE MCP PENDENTE |
| Nodes | 8 |
| Conexões de origem | 6 |
| Dependências principais | MCP Server, bearer auth |

## Objetivo

Consumir tools MCP de forma controlada, permitindo apenas operações explicitamente aprovadas.

## Responsabilidade

Validar tool solicitada, aplicar allowlist, bloquear chamadas fora do escopo e auditar a decisão.

## Posição na arquitetura

Camada cliente entre agente/automação e servidor MCP.

## Fluxo de dados

- Recebe solicitação de tool.
- Valida allowlist.
- Bloqueia termos e operações não autorizadas.
- Chama MCP Server quando permitido.
- Registra resultado.

## Entrada

Nome da tool, argumentos permitidos e correlation_id.

## Saída

Resposta da tool permitida ou decisão de bloqueio auditável.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Solicitação MCP | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração MCP Segura | n8n-nodes-base.code |
| 3 | Validar Solicitação MCP | n8n-nodes-base.code |
| 4 | Aplicar Política de Allowlist | n8n-nodes-base.code |
| 5 | Chamada MCP Autorizada? | n8n-nodes-base.if |
| 6 | Executar Tool no LAB-06 | @n8n/n8n-nodes-langchain.mcpClient |
| 7 | Auditar Resposta MCP | n8n-nodes-base.code |
| 8 | Registrar Bloqueio MCP | n8n-nodes-base.code |

## Credenciais necessárias

- LAB — MCP Server Bearer

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- MCP_SERVER_URL=https://SEU-MCP.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

MCP Server, bearer auth

## Integrações

- MCP Server
- n8n HTTP Request

## Regras de segurança

- Não inserir API keys, tokens, senhas ou chaves privadas no JSON do workflow.
- Manter credenciais no n8n e com menor privilégio.
- Evitar registro de segredos em logs, auditoria e respostas de erro.
- Validar entrada antes de chamar integrações externas.
- Usar HTTPS em produção.

## Governança aplicada

- Deny-by-default para operações não previstas.
- Allowlist quando houver chamada de tool ou ação operacional.
- Rastreabilidade por `correlation_id` sempre que aplicável.
- Aprovação humana para ações sensíveis ou de impacto.
- Bloqueio para operações fora do escopo do laboratório.

## Status atual

ESTRUTURADO / TESTE MCP PENDENTE

## Configuração

1. Importar o workflow no n8n.
2. Selecionar manualmente as credenciais genéricas necessárias.
3. Substituir placeholders de endpoint por variáveis ou URLs do ambiente autorizado.
4. Validar webhooks, permissões e escopos antes de ativar.
5. Executar primeiro com dados fictícios e seguros.

## Importação no n8n

1. Abra o n8n.
2. Use a opção de importação de workflow por arquivo.
3. Selecione `LAB-05-MCP-Client-Base-Segura.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Usar `examples/payload-mcp.json` e confirmar que apenas `consultar_status_lab` é aceita.

## Resultado esperado

Tool autorizada executa; qualquer tool fora da allowlist é bloqueada.

## Erros comuns

- Tool fora da allowlist.
- Token MCP ausente na credencial n8n.
- Servidor MCP indisponível.
- Argumentos fora do contrato.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Usar HTTPS.
- Rotacionar credencial no cofre do n8n.
- Manter allowlist mínima.
- Auditar toda chamada.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
