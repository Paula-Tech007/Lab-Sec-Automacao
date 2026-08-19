# ◈ LAB-14 — Alertas e Dashboard

> Classifica alertas e prepara visão de dashboard.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-14 — Alertas e Dashboard |
| Arquivo | `LAB-14-Alertas-Dashboard.json` |
| Status atual | ESTRUTURADO |
| Nodes | 12 |
| Conexões de origem | 10 |
| Dependências principais | Grafana, Prometheus |

## Objetivo

Preparar a camada final de leitura operacional para alertas e dashboards do laboratório.

## Responsabilidade

Classificar alertas, consolidar indicadores e produzir estrutura para visualização no Grafana.

## Posição na arquitetura

Camada de apresentação e alerta sobre métricas e eventos do Lab Sec.

## Fluxo de dados

- Recebe métrica ou alerta.
- Classifica severidade.
- Agrupa visão por componente.
- Prepara dados para dashboard e alerta.

## Entrada

Métricas Prometheus, eventos de observabilidade ou alertas normalizados.

## Saída

Status para dashboard, severidade e recomendação operacional.

## Principais nodes

| Ordem | Node | Tipo |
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

## Credenciais necessárias

- Credencial Grafana, se a integração for ativada no n8n

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- GRAFANA_BASE_URL=https://SEU-GRAFANA.exemplo.com
- PROMETHEUS_BASE_URL=https://SEU-PROMETHEUS.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

Grafana, Prometheus

## Integrações

- Grafana
- Prometheus
- LAB-12
- LAB-13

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

ESTRUTURADO

## Configuração

1. Importar o workflow no n8n.
2. Selecionar manualmente as credenciais genéricas necessárias.
3. Substituir placeholders de endpoint por variáveis ou URLs do ambiente autorizado.
4. Validar webhooks, permissões e escopos antes de ativar.
5. Executar primeiro com dados fictícios e seguros.

## Importação no n8n

1. Abra o n8n.
2. Use a opção de importação de workflow por arquivo.
3. Selecione `LAB-14-Alertas-Dashboard.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Executar com alerta fictício e validar classificação e payload de dashboard.

## Resultado esperado

Alerta classificado e dados prontos para visualização sem execução de ação sensível.

## Erros comuns

- Fonte sem métrica.
- Severidade ausente.
- Dashboard não conectado.
- Prometheus indisponível.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Definir painéis por componente.
- Configurar alertas acionáveis.
- Separar ruído de incidentes reais.
- Documentar runbooks.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
