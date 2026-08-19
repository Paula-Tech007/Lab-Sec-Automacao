# ? LAB-12 ? Observabilidade do Lab Sec

> Consolida m?tricas operacionais do laborat?rio.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-12 — Observabilidade do Lab Sec |
| Arquivo | `LAB-12-Observabilidade-Lab-Sec.json` |
| Status atual | ESTRUTURADO |
| Nodes | 7 |
| Conex?es de origem | 6 |

## Objetivo

Gerar vis?o operacional agregada do Lab Sec.

## Responsabilidade

Normalizar contadores, calcular taxa de erro e classificar sa?de do laborat?rio.

## Posi??o na arquitetura

Camada de m?tricas internas do laborat?rio.

## Fluxo de dados

Recebe m?tricas brutas, converte valores, calcula indicadores e produz objeto de observabilidade.

## Entrada

M?tricas de execu??o, MCP, IA e aprova??es.

## Sa?da

M?tricas normalizadas e status de sa?de.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Estado do Lab | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração de Observabilidade | n8n-nodes-base.code |
| 3 | Coletar Métricas do Lab | n8n-nodes-base.code |
| 4 | Normalizar Métricas | n8n-nodes-base.code |
| 5 | Classificar Saúde do Lab | n8n-nodes-base.code |
| 6 | Gerar Evento de Observabilidade | n8n-nodes-base.code |
| 7 | Precisa de Atenção? | n8n-nodes-base.if |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| N/A | N/A | Nenhuma obrigat?ria no export atual. |

## Endpoints necess?rios

N?o requer endpoint externo no export atual.

## Depend?ncias

Eventos de observabilidade

## Integra??es

LAB-01, LAB-13 e LAB-14.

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

1. Importar `LAB-12-Observabilidade-Lab-Sec.json` no n8n.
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

M?tricas consolidadas para exposi??o e alertas.

## Erros comuns

Campos ausentes, contadores n?o num?ricos ou origem sem correlation ID.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Padronizar labels, preservar s?rie temporal e definir limites de alerta.
