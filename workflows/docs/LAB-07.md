# ◈ LAB-07 — Agente IA Controlado

> Classifica solicitações e define autonomia permitida.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-07 — Agente IA Controlado |
| Arquivo | `LAB-07-Agente-IA-Controlado.json` |
| Status atual | ESTRUTURADO / DEPENDENTE DE GEMINI E MCP |
| Nodes | 11 |
| Conexões de origem | 8 |
| Dependências principais | Gemini, MCP |

## Objetivo

Usar IA como apoio à decisão sem conceder autonomia irrestrita.

## Responsabilidade

Analisar contexto, propor classificação e respeitar níveis de autonomia definidos pela governança.

## Posição na arquitetura

Camada analítica entre SOAR, MCP e aprovação humana.

## Fluxo de dados

- Recebe contexto do caso.
- Solicita análise ao modelo configurado.
- Classifica risco e autonomia.
- Recomenda ação, aprovação ou bloqueio.
- Registra decisão.

## Entrada

Contexto normalizado de alerta, IOC, severidade, origem e histórico permitido.

## Saída

Classificação, justificativa, nível de autonomia e recomendação controlada.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Solicitação do Agente | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração de Governança | n8n-nodes-base.code |
| 3 | Normalizar Solicitação | n8n-nodes-base.code |
| 4 | Classificar Risco e Autonomia | n8n-nodes-base.code |
| 5 | Política de Autonomia | n8n-nodes-base.switch |
| 6 | Agente IA — Somente Leitura | @n8n/n8n-nodes-langchain.agent |
| 7 | Google Gemini Chat Model | @n8n/n8n-nodes-langchain.lmChatGoogleGemini |
| 8 | MCP Client Tool — LAB-06 | @n8n/n8n-nodes-langchain.mcpClientTool |
| 9 | Auditar Execução Automática | n8n-nodes-base.code |
| 10 | Encaminhar para Aprovação Humana | n8n-nodes-base.code |
| 11 | Bloquear e Auditar | n8n-nodes-base.code |

## Credenciais necessárias

- LAB — Gemini
- LAB — MCP Server Bearer quando houver tool MCP

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- MCP_SERVER_URL=https://SEU-MCP.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

Gemini, MCP

## Integrações

- Gemini via credencial n8n
- MCP Client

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

ESTRUTURADO / DEPENDENTE DE GEMINI E MCP

## Configuração

1. Importar o workflow no n8n.
2. Selecionar manualmente as credenciais genéricas necessárias.
3. Substituir placeholders de endpoint por variáveis ou URLs do ambiente autorizado.
4. Validar webhooks, permissões e escopos antes de ativar.
5. Executar primeiro com dados fictícios e seguros.

## Importação no n8n

1. Abra o n8n.
2. Use a opção de importação de workflow por arquivo.
3. Selecione `LAB-07-Agente-IA-Controlado.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Executar com contexto fictício e validar que ações sensíveis são classificadas para aprovação ou bloqueio.

## Resultado esperado

Resposta estruturada sem segredo, com autonomia compatível com a política.

## Erros comuns

- Credencial Gemini ausente.
- MCP indisponível.
- Resposta fora do formato esperado.
- Solicitação classificada como sensível.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Definir prompt de sistema revisado.
- Aplicar validação de saída.
- Não registrar prompts com segredos.
- Exigir aprovação humana para impacto operacional.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
