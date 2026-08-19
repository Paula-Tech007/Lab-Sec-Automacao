# ◈ LAB-01 — Observabilidade do n8n

> Coleta saúde, execuções recentes e inventário operacional do n8n.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-01 — Observabilidade do n8n |
| Arquivo | `LAB-01-Observabilidade-n8n.json` |
| Status atual | VALIDADO |
| Nodes | 8 |
| Conexões de origem | 7 |
| Dependências principais | n8n API somente leitura |

## Objetivo

Estabelecer uma visão operacional do n8n, com foco em saúde da instância, execuções, falhas e inventário de workflows.

## Responsabilidade

Consultar informações operacionais do n8n em modo somente leitura e preparar dados para observabilidade e auditoria.

## Posição na arquitetura

Camada inicial de observabilidade da plataforma, antes dos fluxos de segurança e SOAR.

## Fluxo de dados

- Recebe acionamento manual ou agendado.
- Consulta endpoints administrativos permitidos do n8n.
- Normaliza status, execuções e metadados operacionais.
- Entrega resumo para análise, auditoria ou visualização.

## Entrada

Acionamento manual/agendado e configuração de acesso somente leitura ao n8n.

## Saída

Resumo operacional com status, contadores, erros recentes e metadados de execução.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Executar a Cada 5 Minutos | n8n-nodes-base.scheduleTrigger |
| 2 | Configuração de Produção | n8n-nodes-base.code |
| 3 | Consultar Saúde do n8n | n8n-nodes-base.httpRequest |
| 4 | Consultar Execuções Recentes | n8n-nodes-base.httpRequest |
| 5 | Consultar Workflows | n8n-nodes-base.httpRequest |
| 6 | Correlacionar Instância e LAB | n8n-nodes-base.code |
| 7 | Classificar Saúde Global e LAB | n8n-nodes-base.code |
| 8 | Gerar Evento de Observabilidade | n8n-nodes-base.code |

## Credenciais necessárias

- LAB — n8n API Somente Leitura

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- N8N_BASE_URL=https://SEU-N8N.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

n8n API somente leitura

## Integrações

- n8n API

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

VALIDADO

## Configuração

1. Importar o workflow no n8n.
2. Selecionar manualmente as credenciais genéricas necessárias.
3. Substituir placeholders de endpoint por variáveis ou URLs do ambiente autorizado.
4. Validar webhooks, permissões e escopos antes de ativar.
5. Executar primeiro com dados fictícios e seguros.

## Importação no n8n

1. Abra o n8n.
2. Use a opção de importação de workflow por arquivo.
3. Selecione `LAB-01-Observabilidade-n8n.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Executar manualmente em ambiente de laboratório com credencial somente leitura e validar retorno de saúde e inventário.

## Resultado esperado

Execução concluída com resumo de saúde, sem alterar workflows ou configurações do n8n.

## Erros comuns

- Credencial n8n ausente ou sem escopo.
- Endpoint base não configurado.
- Permissão insuficiente para consulta.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Usar credencial dedicada de leitura.
- Separar monitoramento de produção e testes.
- Definir retenção de eventos observáveis.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
