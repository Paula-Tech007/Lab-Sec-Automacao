# ? LAB-05 ? MCP Client ? Base Segura

> Cliente MCP determin?stico com allowlist e deny-by-default.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-05 — MCP Client — Base Segura |
| Arquivo | `LAB-05-MCP-Client-Base-Segura.json` |
| Status atual | ESTRUTURADO / TESTE MCP PENDENTE POR DEPEND?NCIA DE INFRAESTRUTURA |
| Nodes | 8 |
| Conex?es de origem | 6 |

## Objetivo

Permitir chamadas MCP apenas para tools autorizadas e audit?veis.

## Responsabilidade

Validar tool solicitada, bloquear termos perigosos, aplicar allowlist e chamar servidor MCP.

## Posi??o na arquitetura

Camada de consumo controlado de tools.

## Fluxo de dados

Recebe solicita??o, valida estrutura, classifica tool, bloqueia o que n?o ? permitido e executa apenas chamada autorizada.

## Entrada

Campos `tool`, `arguments`, `requester` e `correlation_id`.

## Sa?da

Resultado da tool MCP ou bloqueio governado.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Solicitação MCP | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração MCP Segura | n8n-nodes-base.code |
| 3 | Validar Solicitação MCP | n8n-nodes-base.code |
| 4 | Aplicar Política de Allowlist | n8n-nodes-base.code |
| 5 | Chamada MCP Autorizada? | n8n-nodes-base.if |
| 6 | Executar Tool no LAB-06 | @n8n/n8n-nodes-langchain.mcpClient |
| 7 | Auditar Resposta MCP | n8n-nodes-base.code |
| 8 | Registrar Bloqueio MCP | n8n-nodes-base.code |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| Executar Tool no LAB-06 | httpBearerAuth | Credencial n8n - MCP Bearer |

## Endpoints necess?rios

MCP_SERVER_URL ou `https://SEU-MCP.exemplo.com`.

## Depend?ncias

MCP Server, bearer auth

## Integra??es

MCP Server LAB-06.

## Regras de seguran?a

- N?o incluir valores de credencial no workflow.
- N?o registrar segredos em logs ou auditoria.
- Usar HTTPS para integra??es externas em produ??o.
- Selecionar credenciais manualmente no n8n ap?s importa??o.
- Manter princ?pio de menor privil?gio.

## Governan?a aplicada

- Deny-by-default quando houver decis?o de automa??o.
- Allowlist para tools e opera??es autorizadas.
- Correlation ID para rastreabilidade.
- Separa??o entre teste e produ??o quando aplic?vel.
- Human-in-the-loop para a??es de impacto.

## Configura??o

1. Importar `LAB-05-MCP-Client-Base-Segura.json` no n8n.
2. Revisar nodes e conex?es ap?s importa??o.
3. Selecionar credenciais documentadas, se houver.
4. Configurar endpoints placeholder apenas no ambiente.
5. Executar teste com payload fict?cio quando aplic?vel.

## Importa??o no n8n

Use a op??o de importa??o de workflow do n8n e carregue o JSON correspondente. Ap?s importar, confira credenciais, endpoint, timezone e estado de ativa??o antes de qualquer execu??o real.

## Como testar

- Comece com execu??o manual.
- Use payloads de `examples/` quando o workflow aceitar entrada.
- Verifique sa?da JSON e logs de execu??o.
- Confirme que nenhum segredo aparece em payload, logs ou auditoria.

## Resultado esperado

Tool permitida executada ou solicita??o recusada por governan?a.

## Erros comuns

Tool ausente, tool fora da allowlist, credencial MCP inv?lida ou servidor MCP indispon?vel.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Usar HTTPS, bearer auth em credencial n8n, allowlist m?nima, logs e auditoria.
