# ◈ LAB-12 — Observabilidade do Lab Sec

> Consolida métricas operacionais do laboratório.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-12 — Observabilidade do Lab Sec |
| Arquivo | `LAB-12-Observabilidade-Lab-Sec.json` |
| Status atual | ESTRUTURADO |
| Nodes | 7 |
| Conexões de origem | 6 |
| Dependências principais | Eventos de observabilidade |

## Objetivo

Consolidar métricas dos LABs para leitura operacional e saúde do ambiente.

## Responsabilidade

Normalizar eventos de observabilidade e calcular indicadores de execução, erro, latência e dependências.

## Posição na arquitetura

Camada de observabilidade própria do Lab Sec.

## Fluxo de dados

- Recebe evento de observabilidade.
- Valida origem e categoria.
- Calcula métricas derivadas.
- Prepara saída para consumo por Prometheus/Grafana.

## Entrada

Eventos de execução, erro, saúde, MCP, IA, aprovação e auditoria.

## Saída

Métricas consolidadas do laboratório.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Estado do Lab | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração de Observabilidade | n8n-nodes-base.code |
| 3 | Coletar Métricas do Lab | n8n-nodes-base.code |
| 4 | Normalizar Métricas | n8n-nodes-base.code |
| 5 | Classificar Saúde do Lab | n8n-nodes-base.code |
| 6 | Gerar Evento de Observabilidade | n8n-nodes-base.code |
| 7 | Precisa de Atenção? | n8n-nodes-base.if |

## Credenciais necessárias

- Não exige segredo no fluxo base

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- PROMETHEUS_BASE_URL=https://SEU-PROMETHEUS.exemplo.com
- GRAFANA_BASE_URL=https://SEU-GRAFANA.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

Eventos de observabilidade

## Integrações

- LAB-01
- LAB-13
- LAB-14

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
3. Selecione `LAB-12-Observabilidade-Lab-Sec.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Enviar evento fictício de observabilidade e validar métricas calculadas.

## Resultado esperado

Métricas consistentes para erro, sucesso, duração, saúde e pendências.

## Erros comuns

- Evento sem origem.
- Categoria desconhecida.
- timestamp ausente.
- Métrica fora do contrato.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Definir contrato de métricas.
- Monitorar cardinalidade.
- Padronizar labels.
- Separar métricas de produção e testes.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
