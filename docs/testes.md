# Testes

Os testes devem ser feitos primeiro em laboratório, usando payloads fictícios e endpoints não produtivos.

## Payloads disponíveis

| Arquivo | Uso |
| --- | --- |
| `examples/payload-ioc.json` | Teste de IOC para MISP/SOAR. |
| `examples/payload-mcp.json` | Teste de chamada MCP somente leitura. |
| `examples/evento-auditoria.json` | Teste de evento seguro de auditoria. |

## Casos mínimos

| Caso | Resultado esperado |
| --- | --- |
| Payload válido | Caminho feliz executado. |
| Payload inválido | Erro controlado. |
| API externa indisponível | Falha tratada e auditável. |
| Evento duplicado | Idempotência ou deduplicação avaliada. |
| Dado sensível no payload | Bloqueio ou redação antes da auditoria. |
| Ação crítica | Encaminhamento para Human-in-the-loop ou bloqueio. |

## Validação de importação

Antes de ativar:

- JSON válido;
- nodes preservados;
- connections preservadas;
- expressões n8n preservadas;
- credenciais selecionadas manualmente;
- placeholders substituídos apenas no ambiente;
- nenhum `pinData` com dado real.

## Critério para produção

Um LAB só deve ser considerado pronto quando credenciais, endpoints, autenticação, logs, auditoria, tratamento de erro e aprovações estiverem validados.
