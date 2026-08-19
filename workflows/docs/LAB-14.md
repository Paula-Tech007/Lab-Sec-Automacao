# ? LAB-14 ? Alertas e Dashboard

> Classifica alertas e prepara vis?o de dashboard.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-14 — Alertas e Dashboard |
| Arquivo | `LAB-14-Alertas-Dashboard.json` |
| Status atual | ESTRUTURADO |
| Nodes | 12 |
| Conex?es de origem | 10 |

## Objetivo

Transformar m?tricas e eventos em alerta e snapshot de dashboard.

## Responsabilidade

Classificar n?vel, gerar alerta, preparar dados para painel e recomendar a??o.

## Posi??o na arquitetura

Camada de visualiza??o e alerta.

## Fluxo de dados

Recebe observabilidade, classifica severidade, monta alerta e estrutura snapshot de dashboard.

## Entrada

Evento de observabilidade ou m?tricas consolidadas.

## Sa?da

Alerta classificado e objeto de dashboard.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Evento de Observabilidade | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração Grafana e Alertas | n8n-nodes-base.code |
| 3 | Normalizar Evento para Dashboard | n8n-nodes-base.code |
| 4 | Classificar Alerta | n8n-nodes-base.code |
| 5 | Gerar Alerta? | n8n-nodes-base.if |
| 6 | Gerar Payload de Alerta | n8n-nodes-base.code |
| 7 | Gerar Payload de Dashboard | n8n-nodes-base.code |
| 8 | Consolidar Alerta e Dashboard | n8n-nodes-base.merge |
| 9 | Grafana Está Configurado? | n8n-nodes-base.code |
| 10 | Enviar para Grafana? | n8n-nodes-base.if |
| 11 | Registrar Pendência Grafana | n8n-nodes-base.code |
| 12 | Registrar Preparação Grafana | n8n-nodes-base.code |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| N/A | N/A | Nenhuma obrigat?ria no export atual. |

## Endpoints necess?rios

GRAFANA_BASE_URL quando integra??o estiver ativa.

## Depend?ncias

Grafana, Prometheus

## Integra??es

Grafana, Prometheus, LAB-12 e LAB-13.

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

1. Importar `LAB-14-Alertas-Dashboard.json` no n8n.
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

Alerta/dash preparado para opera??o visual.

## Erros comuns

Datasource pendente, m?tricas ausentes, n?vel desconhecido ou dashboard n?o configurado.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Definir datasource, folder, UID de dashboard, regras de alerta, contatos e reten??o.
