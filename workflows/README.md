# ? Workflows ? Lab Sec Automa??o

?ndice t?cnico dos workflows n8n do laborat?rio. Esta pasta cont?m exatamente LAB-01 a LAB-14, sem LAB-00, sem duplicados e sem sufixos de vers?o.

## Mapa t?cnico

| LAB | Nome | Fun??o | Status | Depend?ncias |
| --- | --- | --- | --- | --- |
| LAB-01 | [Observabilidade do n8n](docs/LAB-01.md) | Coleta sa?de, execu??es recentes e invent?rio operacional do n8n. | VALIDADO | n8n API somente leitura |
| LAB-02 | [Integra??o Elastic](docs/LAB-02.md) | Prepara e envia documentos operacionais para Elasticsearch. | ESTRUTURADO / AGUARDANDO ENDPOINT E CREDENCIAL ELASTIC | Elastic, credencial n8n |
| LAB-03 | [Integra??o MISP](docs/LAB-03.md) | Normaliza IOC e consulta MISP em modo somente leitura. | VALIDADO | MISP, credencial n8n |
| LAB-04 | [Alertas Grafana e Prometheus](docs/LAB-04.md) | Recebe e classifica alertas de observabilidade. | ESTRUTURADO / AGUARDANDO INTEGRA??O GRAFANA/PROMETHEUS | Grafana, Prometheus, webhook autenticado |
| LAB-05 | [MCP Client ? Base Segura](docs/LAB-05.md) | Cliente MCP determin?stico com allowlist e deny-by-default. | ESTRUTURADO / TESTE MCP PENDENTE POR DEPEND?NCIA DE INFRAESTRUTURA | MCP Server, bearer auth |
| LAB-06 | [MCP Server ? Tools Seguras](docs/LAB-06.md) | Exp?e tools MCP seguras, come?ando por consulta de status. | ESTRUTURADO / TESTE MCP PENDENTE POR DEPEND?NCIA DE INFRAESTRUTURA | n8n MCP, bearer auth |
| LAB-07 | [Agente IA Controlado](docs/LAB-07.md) | Classifica solicita??es e define autonomia permitida. | ESTRUTURADO / DEPENDENTE DE GEMINI E MCP | Gemini, MCP |
| LAB-08 | [Human-in-the-loop](docs/LAB-08.md) | Controla aprova??o humana para a??es de impacto. | ESTRUTURADO | Processo de aprova??o |
| LAB-09 | [Auditoria Central](docs/LAB-09.md) | Normaliza auditoria e bloqueia payloads com padr?es sens?veis. | ESTRUTURADO | Contrato de auditoria |
| LAB-10 | [SOAR Laboratorial](docs/LAB-10.md) | Orquestra caso SOAR com enriquecimento, IA, governan?a e auditoria. | ESTRUTURADO | LAB-03, LAB-07, LAB-08, LAB-09 |
| LAB-11 | [Persist?ncia de Auditoria no Elastic](docs/LAB-11.md) | Prepara persist?ncia de eventos de auditoria no Elastic. | ESTRUTURADO / AGUARDANDO ELASTIC | Elastic, credencial n8n |
| LAB-12 | [Observabilidade do Lab Sec](docs/LAB-12.md) | Consolida m?tricas operacionais do laborat?rio. | ESTRUTURADO | Eventos de observabilidade |
| LAB-13 | [Prometheus ? M?tricas do Lab](docs/LAB-13.md) | Formata m?tricas do laborat?rio para consumo Prometheus. | ESTRUTURADO | Prometheus |
| LAB-14 | [Alertas e Dashboard](docs/LAB-14.md) | Classifica alertas e prepara vis?o de dashboard. | ESTRUTURADO | Grafana, Prometheus |

## Leitura recomendada

1. Comece pelo README principal do reposit?rio.
2. Revise este ?ndice para entender a ordem dos LABs.
3. Abra a documenta??o individual antes de importar ou executar cada workflow.
4. Configure credenciais no n8n; n?o edite os JSONs para inserir segredos.
5. Teste primeiro com payloads fict?cios da pasta `examples/`.

## Controles globais

- Credenciais reais devem ficar no cofre do n8n.
- Endpoints reais devem ser configurados apenas no ambiente.
- MCP usa allowlist e deny-by-default.
- A??es sens?veis exigem Human-in-the-loop.
- Auditoria n?o deve persistir segredos.
- HTTPS ? obrigat?rio para integra??es externas em produ??o.
