# ◈ LAB-03 — Integração MISP

> Normaliza IOC e consulta MISP em modo somente leitura.

## Visão rápida

| Campo | Valor |
| --- | --- |
| Workflow | LAB-03 — Integração MISP |
| Arquivo | `LAB-03-Integracao-MISP.json` |
| Status atual | VALIDADO |
| Nodes | 6 |
| Conexões de origem | 5 |
| Dependências principais | MISP, credencial n8n |

## Objetivo

Enriquecer indicadores de compromisso com contexto CTI obtido do MISP.

## Responsabilidade

Normalizar IOC, detectar tipo, consultar restSearch em somente leitura e retornar contexto classificado.

## Posição na arquitetura

Camada de Cyber Threat Intelligence usada por análises e pelo SOAR laboratorial.

## Fluxo de dados

- Recebe IOC.
- Normaliza e valida tipo.
- Consulta MISP restSearch.
- Padroniza resposta.
- Gera contexto CTI auditável.

## Entrada

IOC fictício ou real do ambiente operacional, sem segredo associado.

## Saída

Contexto CTI com match, categoria, ameaça, tags e metadados permitidos.

## Principais nodes

| Ordem | Node | Tipo |
| --- | --- | --- |
| 1 | Receber Indicador | n8n-nodes-base.executeWorkflowTrigger |
| 2 | Configuração MISP | n8n-nodes-base.code |
| 3 | Validar e Tipar Indicador | n8n-nodes-base.code |
| 4 | Consultar IOC no MISP | n8n-nodes-base.httpRequest |
| 5 | Normalizar Resposta MISP | n8n-nodes-base.code |
| 6 | Classificar Contexto CTI | n8n-nodes-base.code |

## Credenciais necessárias

- LAB — MISP API

Os valores reais devem ser cadastrados no cofre de credenciais do n8n. Este repositório não publica segredos nem IDs reais de credenciais.

## Endpoints necessários

- MISP_BASE_URL=https://SEU-MISP.exemplo.com

Configure endpoints reais apenas no ambiente local ou na instância n8n após a importação. Use HTTPS em produção.

## Dependências

MISP, credencial n8n

## Integrações

- MISP restSearch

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

VALIDADO

## Configuração

1. Importar o workflow no n8n.
2. Selecionar manualmente as credenciais genéricas necessárias.
3. Substituir placeholders de endpoint por variáveis ou URLs do ambiente autorizado.
4. Validar webhooks, permissões e escopos antes de ativar.
5. Executar primeiro com dados fictícios e seguros.

## Importação no n8n

1. Abra o n8n.
2. Use a opção de importação de workflow por arquivo.
3. Selecione `LAB-03-Integracao-MISP.json`.
4. Reassocie credenciais pelo nome documentacional.
5. Revise endpoints e variáveis antes da primeira execução.

## Como testar

Usar `examples/payload-ioc.json` e validar que a consulta ocorre em modo somente leitura.

## Resultado esperado

IOC normalizado, consulta executada e resposta CTI estruturada.

## Erros comuns

- IOC ausente.
- Tipo de indicador não suportado.
- Credencial MISP inválida.
- Resposta MISP fora do contrato esperado.

## Troubleshooting

- Verifique se o JSON foi importado sem erro.
- Confirme que as credenciais foram selecionadas manualmente no n8n.
- Revise placeholders de endpoint antes de executar.
- Analise mensagens de erro sem registrar valores sensíveis.
- Consulte `docs/troubleshooting.md` para diagnóstico transversal.

## Requisitos para produção

- Usar chave somente leitura.
- Validar TLS.
- Limitar campos retornados.
- Auditar correlation_id e origem.

Antes de produção, revisar autenticação, TLS, escopo de permissões, retenção, auditoria, observabilidade e processo de aprovação humana.
