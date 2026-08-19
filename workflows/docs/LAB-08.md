# ? LAB-08 ? Human-in-the-loop

> Controla aprova??o humana para a??es de impacto.

## Identidade do workflow

| Campo | Valor |
| --- | --- |
| Workflow | LAB-08 — Human-in-the-loop |
| Arquivo | `LAB-08-Human-in-the-loop.json` |
| Status atual | ESTRUTURADO |
| Nodes | 9 |
| Conex?es de origem | 7 |

## Objetivo

Garantir que a??es sens?veis n?o sejam executadas sem decis?o humana expl?cita.

## Responsabilidade

Criar solicita??o de aprova??o, registrar contexto, receber decis?o e normalizar resultado.

## Posi??o na arquitetura

Camada de controle humano.

## Fluxo de dados

Recebe a??o proposta, gera approval ID, aguarda decis?o, classifica aprova??o/rejei??o e encaminha auditoria.

## Entrada

Solicita??o com a??o, recurso, risco, requester e correlation ID.

## Sa?da

Decis?o de aprova??o ou rejei??o com aprovador e contexto.

## Principais nodes

| # | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Solicitação de Aprovação | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração de Aprovação | n8n-nodes-base.code |
| 3 | Validar Nível 2 | n8n-nodes-base.code |
| 4 | Gerar Pacote de Aprovação | n8n-nodes-base.code |
| 5 | Aguardar Decisão Humana | n8n-nodes-base.wait |
| 6 | Normalizar Decisão Humana | n8n-nodes-base.code |
| 7 | Aprovado? | n8n-nodes-base.if |
| 8 | Registrar Aprovação | n8n-nodes-base.code |
| 9 | Registrar Rejeição | n8n-nodes-base.code |

## Credenciais necess?rias

| Node | Tipo n8n | Nome documentacional |
| --- | --- | --- |
| N/A | N/A | Nenhuma obrigat?ria no export atual. |

## Endpoints necess?rios

N?o requer endpoint externo no export atual.

## Depend?ncias

Processo de aprova??o

## Integra??es

LAB-07, LAB-09 e processos de aprova??o.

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

1. Importar `LAB-08-Human-in-the-loop.json` no n8n.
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

A??o sens?vel aprovada, rejeitada ou mantida pendente.

## Erros comuns

Decis?o ausente, aprovador n?o informado, payload incompleto ou expira??o operacional n?o definida.

## Troubleshooting

- Verificar credenciais no cofre do n8n.
- Verificar se o endpoint ainda ? placeholder.
- Conferir o primeiro node com erro na execu??o.
- Validar payload de entrada e `correlation_id`.
- Revisar documenta??o em `docs/troubleshooting.md`.

## Requisitos para produ??o

Definir canal de aprova??o, SLA, trilha de auditoria e pol?tica de expira??o.
