# ? LAB-11 ? Persist?ncia de Auditoria no Elastic

> Prepara persist?ncia de eventos de auditoria no Elastic.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-11 — Persistência de Auditoria no Elastic |
| Arquivo | `LAB-11-Persistencia-Auditoria-Elastic.json` |
| Status atual | ESTRUTURADO / AGUARDANDO ELASTIC |
| Nodes | 8 |
| Conex?es de origem | 6 |

## Objetivo

Enviar auditoria validada para Elastic com controle de seguran?a.

## Responsabilidade

Validar evento, montar documento ECS-like, checar prontid?o e enviar ao ?ndice planejado.

## Posi??o na arquitetura

Camada de persist?ncia de auditoria.

## Fluxo de dados

Recebe auditoria, valida seguran?a, prepara documento, envia quando Elastic estiver configurado e confirma persist?ncia.

## Entrada

Evento produzido pelo LAB-09.

## Sa?da

Status de persist?ncia e metadados de indexa??o.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Evento Seguro do LAB-09 | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração Elastic | n8n-nodes-base.code |
| 3 | Validar Evento para Persistência | n8n-nodes-base.code |
| 4 | Preparar Documento Elastic | n8n-nodes-base.code |
| 5 | Elastic Está Configurado? | n8n-nodes-base.if |
| 6 | Persistir Evento no Elastic | n8n-nodes-base.httpRequest |
| 7 | Registrar Pendência Elastic | n8n-nodes-base.code |
| 8 | Registrar Persistência | n8n-nodes-base.code |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| Persistir Evento no Elastic | httpHeaderAuth | Credencial n8n - Elastic API Key |

## Endpoints necess?rios

ELASTIC_BASE_URL ou `https://SEU-ELASTIC.exemplo.com`.

## Depend?ncias

Elastic, credencial n8n

## Integra??es

Elastic/Elasticsearch.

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

1. Importar `LAB-11-Persistencia-Auditoria-Elastic.json` no n8n.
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

Evento persistido ou mantido aguardando configura??o.

## Erros comuns

Elastic pendente, credencial ausente, evento n?o validado ou falha de indexa??o.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Usar ?ndice dedicado, ILM, controle de acesso, TLS e mascaramento de campos sens?veis.
