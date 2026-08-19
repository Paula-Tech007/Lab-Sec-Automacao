# ◈ LAB-09 — Auditoria Central

> Normaliza auditoria e bloqueia payloads com padrões sensíveis.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-09 — Auditoria Central |
| Arquivo | `LAB-09-Auditoria-Central.json` |
| Status atual | ESTRUTURADO |
| Nodes | 7 |
| Conexões de origem | 6 |
| Dependências principais | Contrato de auditoria |

## Objetivo

Centralizar eventos de auditoria com validação contra exposição de segredos.

## Responsabilidade

Receber eventos, validar campos, detectar padrões sensíveis e preparar registro auditável.

## Posição na arquitetura

Camada transversal usada por MISP, MCP, IA, SOAR e observabilidade.

## Fluxo de dados

- Recebe evento auditável.
- Valida schema mínimo.
- Procura padrões sensíveis.
- Classifica resultado.
- Retorna evento limpo ou bloqueado.

## Entrada

Evento com origem, ação, status, correlation_id e metadados não sensíveis.

## Saída

Evento de auditoria normalizado ou erro de segurança controlado.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Evento de Auditoria | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração de Auditoria | n8n-nodes-base.code |
| 3 | Normalizar Evento de Auditoria | n8n-nodes-base.code |
| 4 | Validar Dados Sensíveis | n8n-nodes-base.code |
| 5 | Classificar Evento de Auditoria | n8n-nodes-base.code |
| 6 | Gerar Evento de Auditoria | n8n-nodes-base.code |
| 7 | Evento Seguro para Persistência? | n8n-nodes-base.if |

## Credenciais necessárias

- Não exige segredo no fluxo base

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- N8N_BASE_URL=https://SEU-N8N.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

Contrato de auditoria

## Integrações

- Subworkflows n8n
- Persistência posterior via LAB-11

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
3. Selecione `LAB-09-Auditoria-Central.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Usar `examples/evento-auditoria.json` e validar schema e bloqueio de campos sensíveis.

## Resultado esperado

Evento aceito quando não contém segredo e rejeitado quando viola política.

## Erros comuns

- correlation_id ausente.
- Campo obrigatório vazio.
- Payload contendo padrão sensível.
- Origem não informada.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Definir schema versionado.
- Mascarar valores sensíveis.
- Integrar com Elastic.
- Definir retenção e trilha de acesso.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
