# Governança

A governança do Lab Sec Automação foi desenhada para permitir automação sem abrir mão de controle humano, rastreabilidade e segurança operacional.

## Princípios

- Menor privilégio para credenciais, webhooks e tools.
- Deny-by-default para agente e MCP.
- Allowlist explícita de tools permitidas.
- Somente leitura quando a automação não precisa alterar estado.
- Segregação entre teste e produção.
- Classificação por nível de autonomia.
- Aprovação humana para ações sensíveis.
- Auditoria central com `correlation_id`.
- Proteção contra exposição de segredo.
- Segurança por padrão.

## Níveis de autonomia

| Nível | Descrição | Decisão esperada |
| --- | --- | --- |
| Nível 1 | Operações automáticas de baixo risco e somente leitura. | Executar quando estiver na allowlist. |
| Nível 2 | Operações com impacto operacional controlado. | Enviar para aprovação humana. |
| Nível 3 | Operações sensíveis, destrutivas ou fora do escopo. | Bloquear por padrão. |

## Human-in-the-loop

Solicitações de impacto devem registrar:

- solicitante;
- ação pretendida;
- recurso afetado;
- motivo de risco;
- aprovador;
- decisão;
- comentário;
- correlation ID.

O workflow não deve executar silenciosamente ações críticas.

## Rastreabilidade

Todo evento relevante deve preservar ou gerar `correlation_id`. Esse identificador conecta entrada, enriquecimento, decisão de autonomia, aprovação humana, auditoria, persistência e observabilidade.

## Critérios de aceite

Um fluxo só deve ser promovido para produção quando:

- credenciais estão no cofre do n8n;
- webhooks externos estão autenticados;
- endpoints usam HTTPS;
- logs não registram segredos;
- falhas possuem tratamento;
- ações críticas exigem aprovação;
- testes cobrem payload válido, inválido, duplicado e falha externa.
