# ? LAB-04 ? Alertas Grafana e Prometheus

> Recebe e classifica alertas de observabilidade.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-04 — Alertas Grafana e Prometheus |
| Arquivo | `LAB-04-Alertas-Grafana-Prometheus.json` |
| Status atual | ESTRUTURADO / AGUARDANDO INTEGRA??O GRAFANA/PROMETHEUS |
| Nodes | 4 |
| Conex?es de origem | 3 |

## Objetivo

Padronizar entrada de alertas vindos da stack de observabilidade.

## Responsabilidade

Receber alerta, normalizar campos principais e preparar classifica??o para o laborat?rio.

## Posi??o na arquitetura

Camada de entrada de alertas.

## Fluxo de dados

Webhook recebe payload, normaliza alerta, classifica severidade e encaminha para tratamento.

## Entrada

Payload de alerta do Grafana ou Prometheus Alertmanager.

## Sa?da

Alerta normalizado com status, severidade, origem e contexto.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Alerta de Observabilidade | n8n-nodes-base.webhook |
| 2 | Normalizar Alertas | n8n-nodes-base.code |
| 3 | Classificar Prioridade | n8n-nodes-base.code |
| 4 | Gerar Evento Padronizado | n8n-nodes-base.code |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| Receber Alerta de Observabilidade | httpHeaderAuth | Credencial n8n - Webhook Observabilidade |

## Endpoints necess?rios

Webhook n8n publicado em HTTPS no ambiente.

## Depend?ncias

Grafana, Prometheus, webhook autenticado

## Integra??es

Grafana Alerting e Prometheus/Alertmanager.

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

1. Importar `LAB-04-Alertas-Grafana-Prometheus.json` no n8n.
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

Alerta normalizado e pronto para SOAR/auditoria.

## Erros comuns

Webhook sem autentica??o, payload incompat?vel, severity ausente ou integra??o Grafana/Prometheus pendente.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Autenticar webhook, limitar origem, aplicar rate limit e registrar correlation ID.
