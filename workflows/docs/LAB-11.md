# ◈ LAB-11 — Persistência de Auditoria no Elastic

> Prepara persistência de eventos de auditoria no Elastic.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-11 — Persistência de Auditoria no Elastic |
| Arquivo | `LAB-11-Persistencia-Auditoria-Elastic.json` |
| Status atual | ESTRUTURADO / AGUARDANDO ELASTIC |
| Nodes | 8 |
| Conexões de origem | 6 |
| Dependências principais | Elastic, credencial n8n |

## Objetivo

Persistir eventos de auditoria do laboratório em índice Elastic dedicado.

## Responsabilidade

Receber evento auditável limpo, validar schema e enviar para Elastic.

## Posição na arquitetura

Camada de persistência da auditoria central.

## Fluxo de dados

- Recebe evento do LAB-09.
- Valida campos mínimos.
- Monta documento de auditoria.
- Envia ao Elastic.
- Retorna confirmação ou erro controlado.

## Entrada

Evento auditável validado e sem segredos.

## Saída

Registro persistido ou falha estruturada.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Evento Seguro do LAB-09 | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração Elastic | n8n-nodes-base.code |
| 3 | Validar Evento para Persistência | n8n-nodes-base.code |
| 4 | Preparar Documento Elastic | n8n-nodes-base.code |
| 5 | Elastic Está Configurado? | n8n-nodes-base.if |
| 6 | Persistir Evento no Elastic | n8n-nodes-base.httpRequest |
| 7 | Registrar Pendência Elastic | n8n-nodes-base.code |
| 8 | Registrar Persistência | n8n-nodes-base.code |

## Credenciais necessárias

- LAB — Elastic API Key

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- ELASTIC_BASE_URL=https://SEU-ELASTIC.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

Elastic, credencial n8n

## Integrações

- Elastic / Elasticsearch
- LAB-09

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

ESTRUTURADO / AGUARDANDO ELASTIC

## Configuração

1. Importar o workflow no n8n.
2. Selecionar manualmente as credenciais genéricas necessárias.
3. Substituir placeholders de endpoint por variáveis ou URLs do ambiente autorizado.
4. Validar webhooks, permissões e escopos antes de ativar.
5. Executar primeiro com dados fictícios e seguros.

## Importação no n8n

1. Abra o n8n.
2. Use a opção de importação de workflow por arquivo.
3. Selecione `LAB-11-Persistencia-Auditoria-Elastic.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Conectar Elastic de laboratório e enviar evento fictício previamente validado pelo LAB-09.

## Resultado esperado

Evento indexado com correlation_id e sem valores sensíveis.

## Erros comuns

- Elastic indisponível.
- Credencial sem permissão.
- Índice ausente.
- Evento rejeitado por schema.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Criar índice de auditoria separado.
- Aplicar ILM.
- Restringir leitura/escrita.
- Revisar retenção e compliance.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
