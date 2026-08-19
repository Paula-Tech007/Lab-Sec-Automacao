# ◈ LAB-13 — Prometheus — Métricas do Lab

> Formata métricas do laboratório para consumo Prometheus.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-13 — Prometheus — Métricas do Lab |
| Arquivo | `LAB-13-Prometheus-Metricas-Lab.json` |
| Status atual | ESTRUTURADO |
| Nodes | 7 |
| Conexões de origem | 5 |
| Dependências principais | Prometheus |

## Objetivo

Expor ou preparar métricas do Lab Sec em formato compatível com Prometheus.

## Responsabilidade

Converter métricas internas em nomes, labels e valores consumíveis pela camada de métricas.

## Posição na arquitetura

Camada de métricas entre observabilidade interna e Prometheus.

## Fluxo de dados

- Recebe métrica normalizada.
- Valida nome e labels.
- Formata saída Prometheus.
- Retorna payload de métrica.

## Entrada

Métricas do LAB-12 ou eventos operacionais normalizados.

## Saída

Métrica formatada para scraping ou envio controlado.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Snapshot do LAB-12 | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Validar Snapshot de Métricas | n8n-nodes-base.code |
| 3 | Salvar Último Snapshot | n8n-nodes-base.code |
| 4 | Prometheus Scrape Endpoint | n8n-nodes-base.webhook |
| 5 | Carregar Último Snapshot | n8n-nodes-base.code |
| 6 | Gerar Formato Prometheus | n8n-nodes-base.code |
| 7 | Responder ao Prometheus | n8n-nodes-base.respondToWebhook |

## Credenciais necessárias

- Não exige segredo no fluxo base

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- PROMETHEUS_BASE_URL=https://SEU-PROMETHEUS.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

Prometheus

## Integrações

- Prometheus
- LAB-12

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
3. Selecione `LAB-13-Prometheus-Metricas-Lab.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Executar com métrica fictícia e validar nome, labels e valor gerados.

## Resultado esperado

Saída compatível com Prometheus e sem labels sensíveis.

## Erros comuns

- Nome de métrica inválido.
- Label com dado sensível.
- Valor não numérico.
- Contrato de scrape pendente.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Revisar cardinalidade.
- Evitar dados pessoais em labels.
- Definir scrape interval.
- Monitorar taxa de erro.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
