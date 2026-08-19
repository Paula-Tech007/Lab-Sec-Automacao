# ? LAB-06 ? MCP Server ? Tools Seguras

> Exp?e tools MCP seguras, come?ando por consulta de status.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-06 — MCP Server — Tools Seguras |
| Arquivo | `LAB-06-MCP-Server-Tools-Seguras.json` |
| Status atual | ESTRUTURADO / TESTE MCP PENDENTE POR DEPEND?NCIA DE INFRAESTRUTURA |
| Nodes | 2 |
| Conex?es de origem | 1 |

## Objetivo

Oferecer tools MCP somente leitura para consulta do estado do laborat?rio.

## Responsabilidade

Publicar tool segura, responder com estado conhecido e n?o executar comandos externos.

## Posi??o na arquitetura

Camada de exposi??o controlada de tools.

## Fluxo de dados

MCP recebe chamada autenticada, executa tool de consulta e devolve JSON de status.

## Entrada

Chamada MCP autenticada para `consultar_status_lab`.

## Sa?da

JSON com status de componentes e pol?ticas de seguran?a.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | MCP Server — Lab Sec Automação | @n8n/n8n-nodes-langchain.mcpTrigger |
| 2 | consultar_status_lab | @n8n/n8n-nodes-langchain.toolCode |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| MCP Server — Lab Sec Automação | httpBearerAuth | Credencial n8n - MCP Bearer |

## Endpoints necess?rios

Endpoint MCP publicado pelo n8n em HTTPS.

## Depend?ncias

n8n MCP, bearer auth

## Integra??es

MCP Client LAB-05 e agente LAB-07.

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

1. Importar `LAB-06-MCP-Server-Tools-Seguras.json` no n8n.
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

Status do laborat?rio retornado em modo somente leitura.

## Erros comuns

Autentica??o ausente, MCP n?o publicado, client sem acesso ou tool fora do cat?logo.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Manter cat?logo m?nimo, sem shell/SSH/filesystem, com autentica??o, auditoria e rate limit.
