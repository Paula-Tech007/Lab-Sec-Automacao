# ? LAB-02 ? Integra??o Elastic

> Prepara e envia documentos operacionais para Elasticsearch.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-02 — Integração Elastic |
| Arquivo | `LAB-02-Integracao-Elastic.json` |
| Status atual | ESTRUTURADO / AGUARDANDO ENDPOINT E CREDENCIAL ELASTIC |
| Nodes | 8 |
| Conex?es de origem | 6 |

## Objetivo

Padronizar envio de documentos do laborat?rio para Elastic sem armazenar chave no workflow.

## Responsabilidade

Validar endpoint, montar documento de ingest?o, enviar ao ?ndice e confirmar resposta.

## Posi??o na arquitetura

Camada de persist?ncia operacional.

## Fluxo de dados

Recebe payload, prepara documento, verifica endpoint, envia ao Elastic quando configurado e retorna status.

## Entrada

Objeto JSON operacional produzido por outro LAB.

## Sa?da

Status de indexa??o e metadados do documento persistido.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Evento do LAB | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração Elastic | n8n-nodes-base.code |
| 3 | Validar Evento de Entrada | n8n-nodes-base.code |
| 4 | Preparar Documento Elastic | n8n-nodes-base.code |
| 5 | Elastic Está Configurado? | n8n-nodes-base.if |
| 6 | Registrar Aguardando Elastic | n8n-nodes-base.code |
| 7 | Enviar ao Elasticsearch | n8n-nodes-base.httpRequest |
| 8 | Validar Indexação Elastic | n8n-nodes-base.code |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| Enviar ao Elasticsearch | httpHeaderAuth | Credencial n8n - Elastic API Key |

## Endpoints necess?rios

ELASTIC_BASE_URL ou `https://SEU-ELASTIC.exemplo.com`.

## Depend?ncias

Elastic, credencial n8n

## Integra??es

Elasticsearch API.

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

1. Importar `LAB-02-Integracao-Elastic.json` no n8n.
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

Documento indexado ou bloqueado at? endpoint/credencial estarem prontos.

## Erros comuns

Endpoint pendente, credencial incorreta, falha TLS, erro 401/403 ou ?ndice inexistente.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Habilitar HTTPS, ?ndice dedicado, reten??o, ILM, escopo m?nimo da chave e tratamento de falhas.
