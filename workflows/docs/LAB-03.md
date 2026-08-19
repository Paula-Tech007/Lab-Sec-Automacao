# ? LAB-03 ? Integra??o MISP

> Normaliza IOC e consulta MISP em modo somente leitura.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-03 — Integração MISP |
| Arquivo | `LAB-03-Integracao-MISP.json` |
| Status atual | VALIDADO |
| Nodes | 6 |
| Conex?es de origem | 5 |

## Objetivo

Enriquecer indicadores com contexto MISP preservando leitura segura.

## Responsabilidade

Detectar tipo de indicador, validar tipos permitidos, consultar MISP e normalizar atributos/eventos.

## Posi??o na arquitetura

Camada de enriquecimento CTI.

## Fluxo de dados

Recebe IOC, detecta tipo, chama restSearch, normaliza resposta e retorna contexto CTI.

## Entrada

Campos `value`, `indicator` ou `ioc`; opcionalmente tipo, fonte e correlation ID.

## Sa?da

Objeto com indicador normalizado, resultado MISP, atributos encontrados e auditoria de consulta.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Indicador | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração MISP | n8n-nodes-base.code |
| 3 | Validar e Tipar Indicador | n8n-nodes-base.code |
| 4 | Consultar IOC no MISP | n8n-nodes-base.httpRequest |
| 5 | Normalizar Resposta MISP | n8n-nodes-base.code |
| 6 | Classificar Contexto CTI | n8n-nodes-base.code |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| Consultar IOC no MISP | httpHeaderAuth | Credencial n8n - MISP API Key |

## Endpoints necess?rios

MISP_BASE_URL ou `https://SEU-MISP.exemplo.com`.

## Depend?ncias

MISP, credencial n8n

## Integra??es

MISP attributes/restSearch.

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

1. Importar `LAB-03-Integracao-MISP.json` no n8n.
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

Consulta somente leitura conclu?da e contexto CTI normalizado.

## Erros comuns

IOC ausente, tipo n?o permitido, credencial MISP inv?lida, TLS ou resposta MISP fora do esperado.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Usar chave com escopo m?nimo, HTTPS, limites de resultado, timeout e pol?tica de compartilhamento CTI aprovada.
