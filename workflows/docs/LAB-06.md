# ◈ LAB-06 — MCP Server — Tools Seguras

> Expõe tools MCP seguras, começando por consulta de status.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-06 — MCP Server — Tools Seguras |
| Arquivo | `LAB-06-MCP-Server-Tools-Seguras.json` |
| Status atual | ESTRUTURADO / TESTE MCP PENDENTE |
| Nodes | 2 |
| Conexões de origem | 1 |
| Dependências principais | n8n MCP, bearer auth |

## Objetivo

Disponibilizar tools MCP restritas e documentadas para consumo por clientes controlados.

## Responsabilidade

Receber chamadas MCP autenticadas, validar tool e responder apenas operações permitidas.

## Posição na arquitetura

Camada servidora MCP, atrás de autenticação e governança.

## Fluxo de dados

- Recebe requisição MCP autenticada.
- Valida operação solicitada.
- Executa tool segura.
- Retorna resposta estruturada.
- Registra auditoria.

## Entrada

Requisição MCP com tool permitida e argumentos esperados.

## Saída

Resposta da tool ou erro controlado por deny-by-default.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | MCP Server — Lab Sec Automação | @n8n/n8n-nodes-langchain.mcpTrigger |
| 2 | consultar_status_lab | @n8n/n8n-nodes-langchain.toolCode |

## Credenciais necessárias

- LAB — MCP Server Bearer

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- MCP_SERVER_URL=https://SEU-MCP.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

n8n MCP, bearer auth

## Integrações

- MCP
- n8n Webhook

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
3. Selecione `LAB-06-MCP-Server-Tools-Seguras.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Executar chamada de laboratório para `consultar_status_lab` usando autenticação configurada no n8n.

## Resultado esperado

Tool permitida responde status do laboratório; demais operações são recusadas.

## Erros comuns

- Bearer Auth ausente.
- Tool desconhecida.
- Contrato de entrada inválido.
- Infraestrutura MCP pendente.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Publicar somente via HTTPS.
- Aplicar rate limit.
- Revisar allowlist a cada mudança.
- Separar ambiente de teste e produção.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
