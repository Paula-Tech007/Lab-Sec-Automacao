# ? LAB-01 ? Observabilidade do n8n

> Coleta sa?de, execu??es recentes e invent?rio operacional do n8n.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-01 — Observabilidade do n8n |
| Arquivo | `LAB-01-Observabilidade-n8n.json` |
| Status atual | VALIDADO |
| Nodes | 8 |
| Conex?es de origem | 7 |

## Objetivo

Medir sa?de operacional do n8n, separar execu??es de teste e produ??o e gerar base de observabilidade para o laborat?rio.

## Responsabilidade

Consultar endpoints do n8n, consolidar m?tricas, identificar erro, lentid?o e escopo de workflows LAB.

## Posi??o na arquitetura

Camada de entrada e observabilidade da inst?ncia n8n.

## Fluxo de dados

Coleta configura??o, consulta sa?de, execu??es e workflows, consolida m?tricas e prepara resumo operacional.

## Entrada

Execu??o manual ou chamada de subworkflow; n?o requer payload obrigat?rio.

## Sa?da

Objeto JSON com sa?de, m?tricas, detalhes de workflows LAB, janela de coleta e pol?ticas.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Executar a Cada 5 Minutos | n8n-nodes-base.scheduleTrigger |
| 2 | Configuração de Produção | n8n-nodes-base.code |
| 3 | Consultar Saúde do n8n | n8n-nodes-base.httpRequest |
| 4 | Consultar Execuções Recentes | n8n-nodes-base.httpRequest |
| 5 | Consultar Workflows | n8n-nodes-base.httpRequest |
| 6 | Correlacionar Instância e LAB | n8n-nodes-base.code |
| 7 | Classificar Saúde Global e LAB | n8n-nodes-base.code |
| 8 | Gerar Evento de Observabilidade | n8n-nodes-base.code |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| Consultar Execuções Recentes | httpHeaderAuth | Credencial n8n - API Somente Leitura |
| Consultar Workflows | httpHeaderAuth | Credencial n8n - API Somente Leitura |

## Endpoints necess?rios

N8N_BASE_URL ou `https://SEU-N8N.exemplo.com`.

## Depend?ncias

n8n API somente leitura

## Integra??es

n8n API.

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

1. Importar `LAB-01-Observabilidade-n8n.json` no n8n.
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

M?tricas de sa?de e execu??o calculadas sem expor segredos.

## Erros comuns

Credencial n8n ausente, endpoint n?o configurado, resposta de API inesperada ou pagina??o incompleta.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Usar credencial somente leitura, HTTPS, timeout, segrega??o teste/produ??o e reten??o adequada de execu??es.
