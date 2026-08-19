# ◈ LAB-02 — Integração Elastic

> Prepara e envia documentos operacionais para Elasticsearch.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-02 — Integração Elastic |
| Arquivo | `LAB-02-Integracao-Elastic.json` |
| Status atual | ESTRUTURADO / AGUARDANDO ELASTIC |
| Nodes | 8 |
| Conexões de origem | 6 |
| Dependências principais | Elastic, credencial n8n |

## Objetivo

Estruturar o envio de documentos do laboratório para o Elastic, preservando formato auditável e campos mínimos.

## Responsabilidade

Validar payload, montar documento e enviar ao índice configurado quando o Elastic estiver disponível.

## Posição na arquitetura

Camada de persistência operacional para eventos e resultados normalizados.

## Fluxo de dados

- Recebe evento normalizado.
- Valida campos obrigatórios e metadados.
- Monta documento compatível com Elastic.
- Envia para endpoint parametrizado.
- Retorna status de persistência.

## Entrada

Evento operacional normalizado, preferencialmente com correlation_id.

## Saída

Confirmação de indexação ou erro controlado de integração.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Evento do LAB | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração Elastic | n8n-nodes-base.code |
| 3 | Validar Evento de Entrada | n8n-nodes-base.code |
| 4 | Preparar Documento Elastic | n8n-nodes-base.code |
| 5 | Elastic Está Configurado? | n8n-nodes-base.if |
| 6 | Registrar Aguardando Elastic | n8n-nodes-base.code |
| 7 | Enviar ao Elasticsearch | n8n-nodes-base.httpRequest |
| 8 | Validar Indexação Elastic | n8n-nodes-base.code |

## Credenciais necessárias

- LAB — Elastic API Key

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- ELASTIC_BASE_URL=https://SEU-ELASTIC.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

Elastic, credencial n8n

## Integrações

- Elastic / Elasticsearch

## Regras de segurança

- Não inserir API keys, tokens, senhas ou chaves privadas no JSON do workflow.
- Manter credenciais no n8n e com menor privilégio.
- Evitar registro de segredos em logs, auditoria e respostas de erro.
- Validar entrada antes de chamar integrações externas.
- Usar HTTPS em produção.

## Governança aplicada

- Deny-by-default para operações não previstas.
- Allowlist quando houver chamada de tool ou ação operacional.
- Rastreabilidade por `correlation_id` sempre que aplicável.
- Aprovação humana para ações sensíveis ou de impacto.
- Bloqueio para operações fora do escopo do laboratório.

## Status atual

ESTRUTURADO / AGUARDANDO ELASTIC

## Configuração

1. Importar o workflow no n8n.
2. Selecionar manualmente as credenciais genéricas necessárias.
3. Substituir placeholders de endpoint por variáveis ou URLs do ambiente autorizado.
4. Validar webhooks, permissões e escopos antes de ativar.
5. Executar primeiro com dados fictícios e seguros.

## Importação no n8n

1. Abra o n8n.
2. Use a opção de importação de workflow por arquivo.
3. Selecione `LAB-02-Integracao-Elastic.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Executar com Elastic de laboratório configurado e payload fictício seguro.

## Resultado esperado

Documento aceito pelo Elastic e resposta tratada pelo workflow.

## Erros comuns

- Endpoint Elastic ausente.
- Credencial sem permissão de escrita no índice.
- Mapeamento incompatível.
- Payload sem campos obrigatórios.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Criar índice dedicado.
- Aplicar TLS.
- Usar API key com escopo mínimo.
- Definir ILM/retenção.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
