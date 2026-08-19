# ◈ LAB-08 — Human-in-the-loop

> Controla aprovação humana para ações de impacto.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-08 — Human-in-the-loop |
| Arquivo | `LAB-08-Human-in-the-loop.json` |
| Status atual | ESTRUTURADO |
| Nodes | 9 |
| Conexões de origem | 7 |
| Dependências principais | Processo de aprovação |

## Objetivo

Inserir decisão humana explícita antes de ações sensíveis ou de impacto operacional.

## Responsabilidade

Gerar solicitação de aprovação, registrar aprovador, decisão, comentário e resultado.

## Posição na arquitetura

Camada de controle entre classificação de autonomia e execução de ação.

## Fluxo de dados

- Recebe solicitação de aprovação.
- Monta contexto mínimo para decisão.
- Aguarda aprovação ou rejeição.
- Registra decisão e aprovador.
- Retorna autorização ou bloqueio.

## Entrada

Caso, ação proposta, justificativa, severidade, requester e correlation_id.

## Saída

Decisão aprovada/rejeitada com trilha de auditoria.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Solicitação de Aprovação | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração de Aprovação | n8n-nodes-base.code |
| 3 | Validar Nível 2 | n8n-nodes-base.code |
| 4 | Gerar Pacote de Aprovação | n8n-nodes-base.code |
| 5 | Aguardar Decisão Humana | n8n-nodes-base.wait |
| 6 | Normalizar Decisão Humana | n8n-nodes-base.code |
| 7 | Aprovado? | n8n-nodes-base.if |
| 8 | Registrar Aprovação | n8n-nodes-base.code |
| 9 | Registrar Rejeição | n8n-nodes-base.code |

## Credenciais necessárias

- Credencial de canal de aprovação, se integrado no n8n

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- N8N_BASE_URL=https://SEU-N8N.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

Processo de aprovação

## Integrações

- n8n Webhook
- Canal de aprovação configurado localmente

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
3. Selecione `LAB-08-Human-in-the-loop.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Simular solicitação de aprovação e validar que nenhuma ação sensível ocorre sem decisão.

## Resultado esperado

Aprovação ou rejeição registrada com correlation_id e aprovador.

## Erros comuns

- Solicitação sem ação proposta.
- Aprovador ausente.
- Timeout de decisão.
- Canal de aprovação não configurado.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Definir matriz de aprovação.
- Registrar identidade do aprovador.
- Configurar timeout seguro.
- Auditar decisão sem incluir segredos.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
