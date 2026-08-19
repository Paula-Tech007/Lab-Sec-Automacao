# ◈ LAB-10 — SOAR Laboratorial

> Orquestra caso SOAR com enriquecimento, IA, governança e auditoria.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-10 — SOAR Laboratorial |
| Arquivo | `LAB-10-SOAR-Laboratorial.json` |
| Status atual | ESTRUTURADO |
| Nodes | 16 |
| Conexões de origem | 13 |
| Dependências principais | LAB-03, LAB-07, LAB-08, LAB-09 |

## Objetivo

Demonstrar orquestração SOAR ponta a ponta em ambiente laboratorial.

## Responsabilidade

Encadear enriquecimento, análise, classificação de autonomia, aprovação/bloqueio e auditoria.

## Posição na arquitetura

Orquestrador central do laboratório de segurança.

## Fluxo de dados

- Recebe evento ou alerta.
- Enriquece IOC quando aplicável.
- Aciona agente controlado.
- Classifica autonomia.
- Encaminha para ação, aprovação ou bloqueio.
- Registra auditoria e observabilidade.

## Entrada

Alerta, IOC, severidade, origem, requester e correlation_id.

## Saída

Caso SOAR normalizado com decisão e trilha de auditoria.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Evento SOAR | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração SOAR | n8n-nodes-base.code |
| 3 | Normalizar Caso SOAR | n8n-nodes-base.code |
| 4 | Caso Possui IOC? | n8n-nodes-base.if |
| 5 | Enriquecer IOC no LAB-03 | n8n-nodes-base.executeWorkflow |
| 6 | Seguir sem Enriquecimento MISP | n8n-nodes-base.code |
| 7 | Consolidar Contexto SOAR | n8n-nodes-base.code |
| 8 | Preparar Solicitação para LAB-07 | n8n-nodes-base.code |
| 9 | Analisar com LAB-07 | n8n-nodes-base.executeWorkflow |
| 10 | Roteamento por Autonomia | n8n-nodes-base.switch |
| 11 | Finalizar Nível 1 | n8n-nodes-base.code |
| 12 | Solicitar Aprovação no LAB-08 | n8n-nodes-base.executeWorkflow |
| 13 | Finalizar Nível 3 Bloqueado | n8n-nodes-base.code |
| 14 | Auditar Nível 1 no LAB-09 | n8n-nodes-base.executeWorkflow |
| 15 | Auditar Nível 2 no LAB-09 | n8n-nodes-base.executeWorkflow |
| 16 | Auditar Nível 3 no LAB-09 | n8n-nodes-base.executeWorkflow |

## Credenciais necessárias

- Credenciais herdadas dos LABs integrados

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- Endpoints configurados nos LABs dependentes

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

LAB-03, LAB-07, LAB-08, LAB-09

## Integrações

- LAB-03
- LAB-07
- LAB-08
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
3. Selecione `LAB-10-SOAR-Laboratorial.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Executar com evento fictício e validar o caminho de enriquecimento, autonomia e auditoria.

## Resultado esperado

Caso processado com decisão clara: automático, aprovação humana ou bloqueio.

## Erros comuns

- Subworkflow indisponível.
- IOC obrigatório ausente.
- Decisão pendente.
- Falha de enriquecimento ou auditoria.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Mapear runbooks aprovados.
- Separar ações reais de simulações.
- Definir rollback operacional.
- Exigir aprovação para impactos.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
