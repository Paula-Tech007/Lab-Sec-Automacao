# Troubleshooting

| Sintoma | Causa provável | Ação recomendada |
| --- | --- | --- |
| Erro 401/403 | Credencial ausente, errada ou sem permissão. | Revisar credencial no n8n e escopo mínimo. |
| Placeholder em execução | Endpoint real não configurado. | Substituir no ambiente de laboratório. |
| Workflow importado sem credencial | IDs reais foram removidos por segurança. | Selecionar credencial manualmente no node. |
| Webhook recebe chamadas inesperadas | Falta autenticação ou segredo compartilhado. | Habilitar autenticação por header, bearer ou basic auth. |
| Auditoria bloqueia evento | Payload contém campo com padrão sensível. | Redigir o campo antes do LAB-09. |
| MCP recusa tool | Tool fora da allowlist ou termo bloqueado. | Revisar política do LAB-05/LAB-07. |
| Ação fica pendente | Human-in-the-loop aguardando decisão. | Registrar aprovação ou rejeição explícita. |
| Elastic não recebe documento | Endpoint ou credencial não configurados. | Revisar LAB-02/LAB-11 e credencial Elastic. |
| Métrica não aparece no Grafana | Prometheus/Grafana sem datasource ou scrape correto. | Revisar datasource, labels e coleta. |

## Diagnóstico rápido

1. Confirmar importação do workflow.
2. Confirmar credenciais no n8n.
3. Confirmar endpoint configurado no ambiente.
4. Conferir execução do node que falhou primeiro.
5. Verificar `correlation_id` na auditoria.
6. Reexecutar com payload fictício de `examples/`.
