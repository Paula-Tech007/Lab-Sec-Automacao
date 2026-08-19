# ◈ LAB-04 — Alertas Grafana e Prometheus

> Recebe e classifica alertas de observabilidade.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-04 — Alertas Grafana e Prometheus |
| Arquivo | `LAB-04-Alertas-Grafana-Prometheus.json` |
| Status atual | ESTRUTURADO / AGUARDANDO GRAFANA/PROMETHEUS |
| Nodes | 4 |
| Conexões de origem | 3 |
| Dependências principais | Grafana, Prometheus, webhook autenticado |

## Objetivo

Receber alertas de observabilidade e classificá-los para tratamento controlado no laboratório.

## Responsabilidade

Normalizar alerta, identificar severidade, preparar contexto e direcionar para auditoria ou SOAR.

## Posição na arquitetura

Camada de entrada de alertas para observabilidade e resposta orquestrada.

## Fluxo de dados

- Recebe alerta por webhook.
- Normaliza campos de severidade e origem.
- Classifica impacto operacional.
- Entrega evento para tratamento posterior.

## Entrada

Payload de alerta vindo de Grafana, Prometheus ou Alertmanager em ambiente autenticado.

## Saída

Alerta normalizado com severidade, origem, resumo e correlation_id.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Alerta de Observabilidade | n8n-nodes-base.webhook |
| 2 | Normalizar Alertas | n8n-nodes-base.code |
| 3 | Classificar Prioridade | n8n-nodes-base.code |
| 4 | Gerar Evento Padronizado | n8n-nodes-base.code |

## Credenciais necessárias

- Credencial de webhook ou autenticação configurada no n8n, quando aplicável

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- GRAFANA_BASE_URL=https://SEU-GRAFANA.exemplo.com
- PROMETHEUS_BASE_URL=https://SEU-PROMETHEUS.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

Grafana, Prometheus, webhook autenticado

## Integrações

- Grafana
- Prometheus
- Alertmanager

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

ESTRUTURADO / AGUARDANDO GRAFANA/PROMETHEUS

## Configuração

1. Importar o workflow no n8n.
2. Selecionar manualmente as credenciais genéricas necessárias.
3. Substituir placeholders de endpoint por variáveis ou URLs do ambiente autorizado.
4. Validar webhooks, permissões e escopos antes de ativar.
5. Executar primeiro com dados fictícios e seguros.

## Importação no n8n

1. Abra o n8n.
2. Use a opção de importação de workflow por arquivo.
3. Selecione `LAB-04-Alertas-Grafana-Prometheus.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Enviar alerta fictício controlado para o webhook de laboratório.

## Resultado esperado

Alerta classificado e encaminhado sem executar ação sensível automaticamente.

## Erros comuns

- Payload sem labels essenciais.
- Webhook sem autenticação.
- Severidade desconhecida.
- Integração Grafana/Prometheus pendente.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Exigir autenticação no webhook.
- Assinar ou restringir origem.
- Definir runbooks por severidade.
- Integrar auditoria central.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
