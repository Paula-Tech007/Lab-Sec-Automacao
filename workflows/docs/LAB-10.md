# ? LAB-10 ? SOAR Laboratorial

> Orquestra caso SOAR com enriquecimento, IA, governan?a e auditoria.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-10 — SOAR Laboratorial |
| Arquivo | `LAB-10-SOAR-Laboratorial.json` |
| Status atual | ESTRUTURADO |
| Nodes | 16 |
| Conex?es de origem | 13 |

## Objetivo

Demonstrar fluxo SOAR seguro sem conten??o real autom?tica.

## Responsabilidade

Normalizar caso, consultar contexto, chamar agente controlado, avaliar aprova??o e registrar auditoria.

## Posi??o na arquitetura

Camada de orquestra??o de resposta.

## Fluxo de dados

Evento entra, IOC ? preparado, contexto ? enriquecido, agente classifica autonomia, a??o ? aprovada/bloqueada e auditoria ? registrada.

## Entrada

Alerta, IOC, severidade, origem, t?tulo, requester e correlation ID.

## Sa?da

Caso SOAR consolidado com decis?o, contexto, status e auditoria.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Evento SOAR | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração SOAR | n8n-nodes-base.code |
| 3 | Normalizar Caso SOAR | n8n-nodes-base.code |
| 4 | Caso Possui IOC? | n8n-nodes-base.if |
| 5 | Enriquecer IOC no LAB-03 | n8n-nodes-base.executeWorkflow |
| 6 | Seguir sem Enriquecimento MISP | n8n-nodes-base.code |
| 7 | Consolidar Contexto SOAR | n8n-nodes-base.code |
| 8 | Preparar Solicitação para LAB-07 | n8n-nodes-base.code |
| 9 | Analisar com LAB-07 | n8n-nodes-base.executeWorkflow |
| 10 | Roteamento por Autonomia | n8n-nodes-base.switch |
| 11 | Finalizar Nível 1 | n8n-nodes-base.code |
| 12 | Solicitar Aprovação no LAB-08 | n8n-nodes-base.executeWorkflow |
| 13 | Finalizar Nível 3 Bloqueado | n8n-nodes-base.code |
| 14 | Auditar Nível 1 no LAB-09 | n8n-nodes-base.executeWorkflow |
| 15 | Auditar Nível 2 no LAB-09 | n8n-nodes-base.executeWorkflow |
| 16 | Auditar Nível 3 no LAB-09 | n8n-nodes-base.executeWorkflow |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| N/A | N/A | Herdadas das integra??es chamadas por subworkflow. |

## Endpoints necess?rios

Dependem de MISP, MCP e auditoria/persist?ncia configurados.

## Depend?ncias

LAB-03, LAB-07, LAB-08, LAB-09

## Integra??es

MISP, agente IA, MCP, Human-in-the-loop e Auditoria Central.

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

1. Importar `LAB-10-SOAR-Laboratorial.json` no n8n.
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

Caso processado com decis?o rastre?vel.

## Erros comuns

IOC ausente quando obrigat?rio, subworkflow indispon?vel, decis?o pendente ou enriquecimento falho.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Exigir runbook aprovado, idempot?ncia, tratamento de erro por etapa, owners e simula??o antes de conten??o real.
