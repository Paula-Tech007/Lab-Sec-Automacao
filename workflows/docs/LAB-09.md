# ? LAB-09 ? Auditoria Central

> Normaliza auditoria e bloqueia payloads com padr?es sens?veis.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-09 — Auditoria Central |
| Arquivo | `LAB-09-Auditoria-Central.json` |
| Status atual | ESTRUTURADO |
| Nodes | 7 |
| Conex?es de origem | 6 |

## Objetivo

Registrar decis?es e eventos sem vazar segredos.

## Responsabilidade

Extrair metadados, detectar campos sens?veis, classificar evento e preparar payload seguro.

## Posi??o na arquitetura

Camada central de rastreabilidade.

## Fluxo de dados

Recebe evento, normaliza campos, procura padr?es sens?veis, classifica severidade e retorna auditoria segura.

## Entrada

Evento operacional com origem, status, decis?o, tool, aprova??o e correlation ID.

## Sa?da

Evento de auditoria normalizado ou bloqueado por dado sens?vel.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Evento de Auditoria | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração de Auditoria | n8n-nodes-base.code |
| 3 | Normalizar Evento de Auditoria | n8n-nodes-base.code |
| 4 | Validar Dados Sensíveis | n8n-nodes-base.code |
| 5 | Classificar Evento de Auditoria | n8n-nodes-base.code |
| 6 | Gerar Evento de Auditoria | n8n-nodes-base.code |
| 7 | Evento Seguro para Persistência? | n8n-nodes-base.if |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| N/A | N/A | Nenhuma obrigat?ria no export atual. |

## Endpoints necess?rios

Persist?ncia externa fica para LAB-11.

## Depend?ncias

Contrato de auditoria

## Integra??es

LAB-08, LAB-10, LAB-11 e observabilidade.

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

1. Importar `LAB-09-Auditoria-Central.json` no n8n.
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

Auditoria segura com status, origem, decis?o e valida??o.

## Erros comuns

Workflow de origem ausente, payload com campos sens?veis ou contrato incompleto.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Adicionar persist?ncia dur?vel, reten??o, mascaramento e trilha imut?vel quando aplic?vel.
