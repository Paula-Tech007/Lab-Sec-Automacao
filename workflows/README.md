# ◈ Workflows — Lab Sec Automação

Índice técnico dos workflows n8n do laboratório. Esta pasta contém exatamente LAB-01 a LAB-14, sem LAB-00, sem duplicados e sem sufixos de versão.

## Mapa técnico

| LAB | Nome | Função | Status | Dependências |
| --- | --- | --- | --- | --- |
| LAB-01 | [Observabilidade do n8n](docs/LAB-01.md) | Coleta saúde, execuções recentes e inventário operacional do n8n. | VALIDADO | n8n API somente leitura |
| LAB-02 | [Integração Elastic](docs/LAB-02.md) | Prepara e envia documentos operacionais para Elasticsearch. | ESTRUTURADO / AGUARDANDO ELASTIC | Elastic, credencial n8n |
| LAB-03 | [Integração MISP](docs/LAB-03.md) | Normaliza IOC e consulta MISP em modo somente leitura. | VALIDADO | MISP, credencial n8n |
| LAB-04 | [Alertas Grafana e Prometheus](docs/LAB-04.md) | Recebe e classifica alertas de observabilidade. | ESTRUTURADO / AGUARDANDO GRAFANA/PROMETHEUS | Grafana, Prometheus, webhook autenticado |
| LAB-05 | [MCP Client — Base Segura](docs/LAB-05.md) | Cliente MCP determinístico com allowlist e deny-by-default. | ESTRUTURADO / TESTE MCP PENDENTE | MCP Server, bearer auth |
| LAB-06 | [MCP Server — Tools Seguras](docs/LAB-06.md) | Expõe tools MCP seguras, começando por consulta de status. | ESTRUTURADO / TESTE MCP PENDENTE | n8n MCP, bearer auth |
| LAB-07 | [Agente IA Controlado](docs/LAB-07.md) | Classifica solicitações e define autonomia permitida. | ESTRUTURADO / DEPENDENTE DE GEMINI E MCP | Gemini, MCP |
| LAB-08 | [Human-in-the-loop](docs/LAB-08.md) | Controla aprovação humana para ações de impacto. | ESTRUTURADO | Processo de aprovação |
| LAB-09 | [Auditoria Central](docs/LAB-09.md) | Normaliza auditoria e bloqueia payloads com padrões sensíveis. | ESTRUTURADO | Contrato de auditoria |
| LAB-10 | [SOAR Laboratorial](docs/LAB-10.md) | Orquestra caso SOAR com enriquecimento, IA, governança e auditoria. | ESTRUTURADO | LAB-03, LAB-07, LAB-08, LAB-09 |
| LAB-11 | [Persistência de Auditoria no Elastic](docs/LAB-11.md) | Prepara persistência de eventos de auditoria no Elastic. | ESTRUTURADO / AGUARDANDO ELASTIC | Elastic, credencial n8n |
| LAB-12 | [Observabilidade do Lab Sec](docs/LAB-12.md) | Consolida métricas operacionais do laboratório. | ESTRUTURADO | Eventos de observabilidade |
| LAB-13 | [Prometheus — Métricas do Lab](docs/LAB-13.md) | Formata métricas do laboratório para consumo Prometheus. | ESTRUTURADO | Prometheus |
| LAB-14 | [Alertas e Dashboard](docs/LAB-14.md) | Classifica alertas e prepara visão de dashboard. | ESTRUTURADO | Grafana, Prometheus |

## Leitura recomendada

1. Comece pelo README principal do repositório.
2. Revise este índice para entender a ordem dos LABs.
3. Abra a documentação individual antes de importar ou executar cada workflow.
4. Configure credenciais no n8n; não edite os JSONs para inserir segredos.
5. Teste primeiro com payloads fictícios da pasta `examples/`.

## Controles globais

- Credenciais reais devem ficar no cofre do n8n.
- Endpoints reais devem ser configurados apenas no ambiente.
- MCP usa allowlist e deny-by-default.
- Ações sensíveis exigem Human-in-the-loop.
- Auditoria não deve persistir segredos.
- HTTPS é obrigatório para integrações externas em produção.
