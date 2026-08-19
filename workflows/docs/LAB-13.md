# ? LAB-13 ? Prometheus ? M?tricas do Lab

> Formata m?tricas do laborat?rio para consumo Prometheus.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-13 — Prometheus — Métricas do Lab |
| Arquivo | `LAB-13-Prometheus-Metricas-Lab.json` |
| Status atual | ESTRUTURADO |
| Nodes | 7 |
| Conex?es de origem | 5 |

## Objetivo

Converter m?tricas Lab Sec em formato compat?vel com coleta de observabilidade.

## Responsabilidade

Receber m?tricas normalizadas, formatar nomes/valores e preparar exposi??o.

## Posi??o na arquitetura

Camada de exposi??o de m?tricas.

## Fluxo de dados

Entrada de m?tricas, normaliza??o de labels, gera??o de payload Prometheus e resposta.

## Entrada

Objeto de m?tricas produzido pelo LAB-12 ou equivalente.

## Sa?da

M?tricas textuais/estruturadas para coleta.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Snapshot do LAB-12 | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Validar Snapshot de Métricas | n8n-nodes-base.code |
| 3 | Salvar Último Snapshot | n8n-nodes-base.code |
| 4 | Prometheus Scrape Endpoint | n8n-nodes-base.webhook |
| 5 | Carregar Último Snapshot | n8n-nodes-base.code |
| 6 | Gerar Formato Prometheus | n8n-nodes-base.code |
| 7 | Responder ao Prometheus | n8n-nodes-base.respondToWebhook |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| N/A | N/A | Nenhuma obrigat?ria no export atual. |

## Endpoints necess?rios

PROMETHEUS_BASE_URL quando houver integra??o ativa.

## Depend?ncias

Prometheus

## Integra??es

Prometheus e LAB-12.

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

1. Importar `LAB-13-Prometheus-Metricas-Lab.json` no n8n.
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

M?tricas prontas para scrape ou encaminhamento.

## Erros comuns

M?trica ausente, valor inv?lido, labels inconsistentes ou endpoint n?o configurado.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Definir endpoint est?vel, autentica??o quando necess?rio e pol?tica de cardinalidade.
