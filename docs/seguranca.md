# Segurança

Este repositório foi preparado para publicação sem dados sensíveis. Os workflows usam placeholders e referências documentacionais de credenciais, sem valores reais.

## Regras obrigatórias

- Não salvar chaves, senhas, cookies, sessões ou tokens em workflows.
- Não versionar `.env` real.
- Não versionar chaves privadas ou certificados.
- Não incluir endpoints corporativos reais.
- Não registrar segredos em auditoria ou logs.
- Usar HTTPS em produção.
- Autenticar webhooks externos.
- Aplicar menor privilégio nas credenciais.

## Credenciais n8n

As credenciais devem ser criadas no n8n e selecionadas após importação dos workflows. O JSON versionado pode conter apenas nomes genéricos, nunca valores secretos ou IDs reais de credenciais.

Nomes documentacionais aceitáveis:

| Nome | Uso |
| --- | --- |
| LAB — n8n API Somente Leitura | Consulta de status e execuções. |
| LAB — MISP API | Consulta CTI. |
| LAB — MCP Server Bearer | Autenticação MCP. |
| LAB — Elastic API Key | Persistência no Elastic. |
| LAB — Gemini | Modelo usado pelo agente. |

## Auditoria segura

O LAB-09 valida payloads antes de persistir auditoria. Eventos com campos sensíveis devem ser bloqueados ou redigidos antes da gravação.

## MCP seguro

O MCP deve usar:

- bearer auth via credencial n8n;
- allowlist de tools;
- deny-by-default;
- bloqueio de operações perigosas;
- auditoria de chamadas;
- aprovação humana para ações de impacto.

## Publicação segura

Antes de publicar, execute varredura por padrões de segredo, valide todos os JSONs e confirme ausência de LAB-00, duplicados e arquivos sensíveis.
