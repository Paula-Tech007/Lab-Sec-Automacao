# ? LAB-07 ? Agente IA Controlado

> Classifica solicita??es e define autonomia permitida.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-07 — Agente IA Controlado |
| Arquivo | `LAB-07-Agente-IA-Controlado.json` |
| Status atual | ESTRUTURADO / DEPENDENTE DE GEMINI E MCP |
| Nodes | 11 |
| Conex?es de origem | 8 |

## Objetivo

Usar IA como apoio ? an?lise sem permitir a??o irrestrita.

## Responsabilidade

Normalizar solicita??o, avaliar risco, classificar autonomia e chamar MCP somente quando permitido.

## Posi??o na arquitetura

Camada de decis?o assistida por IA.

## Fluxo de dados

Recebe objetivo, classifica risco, decide n?vel de autonomia, chama MCP ou envia para governan?a/HITL.

## Entrada

Objetivo, a??o, recurso, tool, argumentos, solicitante e correlation ID.

## Sa?da

Decis?o de autonomia, resultado de consulta ou encaminhamento para aprova??o/bloqueio.

## Principais nodes

| # | Node | Tipo |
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

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| MCP Client Tool — LAB-06 | httpBearerAuth | Credencial n8n - MCP Bearer |

## Endpoints necess?rios

MCP_SERVER_URL; modelo Gemini configurado como credencial n8n.

## Depend?ncias

Gemini, MCP

## Integra??es

Gemini ou LLM compat?vel, MCP Client/Server, LAB-08 e LAB-09.

## Regras de seguran?a

- N?o incluir valores de credencial no workflow.
- N?o registrar segredos em logs ou auditoria.
- Usar HTTPS para integra??es externas em produ??o.
- Selecionar credenciais manualmente no n8n ap?s importa??o.
- Manter princ?pio de menor privil?gio.

## Governan?a aplicada

- Deny-by-default quando houver decis?o de automa??o.
- Allowlist para tools e opera??es autorizadas.
- Correlation ID para rastreabilidade.
- Separa??o entre teste e produ??o quando aplic?vel.
- Human-in-the-loop para a??es de impacto.

## Configura??o

1. Importar `LAB-07-Agente-IA-Controlado.json` no n8n.
2. Revisar nodes e conex?es ap?s importa??o.
3. Selecionar credenciais documentadas, se houver.
4. Configurar endpoints placeholder apenas no ambiente.
5. Executar teste com payload fict?cio quando aplic?vel.

## Importa??o no n8n

Use a op??o de importa??o de workflow do n8n e carregue o JSON correspondente. Ap?s importar, confira credenciais, endpoint, timezone e estado de ativa??o antes de qualquer execu??o real.

## Como testar

- Comece com execu??o manual.
- Use payloads de `examples/` quando o workflow aceitar entrada.
- Verifique sa?da JSON e logs de execu??o.
- Confirme que nenhum segredo aparece em payload, logs ou auditoria.

## Resultado esperado

Solicita??o classificada sem executar a??es cr?ticas silenciosamente.

## Erros comuns

Modelo indispon?vel, MCP indispon?vel, prompt sem objetivo, tool bloqueada ou resposta de IA fora do contrato.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Usar prompts com limites claros, sa?da estruturada, auditoria e Human-in-the-loop para impacto.
