<div align="center">

# ◈ Lab Sec Automação

### Laboratório de Automação, Inteligência e Orquestração de Segurança

**Automação de segurança com n8n, MISP, MCP, IA governada, SOAR e observabilidade.**

**Desenvolvido por Paula Sabino**<br>
GitHub: [@Paula-Tech007](https://github.com/Paula-Tech007)

![n8n](https://img.shields.io/badge/n8n-Automation-ff6d5a?style=for-the-badge&logo=n8n&logoColor=white)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-SOC-00f5ff?style=for-the-badge)
![MISP](https://img.shields.io/badge/MISP-CTI-7c3aed?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-Tools-39ff14?style=for-the-badge)
![AI Agents](https://img.shields.io/badge/AI_Agents-Governed-f72585?style=for-the-badge)
![SOAR](https://img.shields.io/badge/SOAR-Lab-ffb703?style=for-the-badge)
![Elastic](https://img.shields.io/badge/Elastic-Observability-005571?style=for-the-badge&logo=elastic&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-Metrics-e6522c?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Dashboards-f46800?style=for-the-badge&logo=grafana&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-white?style=for-the-badge)

`SOC` ◆ `Threat Intelligence` ◆ `n8n` ◆ `MCP` ◆ `Human-in-the-loop` ◆ `Audit by design`

<p align="center">
  <img src="assets/lab-sec-cover.png" alt="Capa do Lab Sec Automação com identidade cyberpunk de automação e segurança" width="900">
</p>

</div>

---

## ⚡ Resumo executivo

O **Lab Sec Automação** é um laboratório técnico de cibersegurança construído em n8n para demonstrar como orquestrar automações SOC/SOAR com governança, auditoria, observabilidade e agentes de IA sob controle.

O projeto reúne 14 workflows, de **LAB-01** a **LAB-14**, cobrindo observabilidade do n8n, integração MISP, cliente e servidor MCP, agente controlado, aprovação humana, auditoria central, SOAR laboratorial, persistência no Elastic, métricas Prometheus e dashboards Grafana.

Este repositório foi preparado para publicação segura: não distribui credenciais reais, não contém endpoints corporativos reais e não inclui payloads de produção em `pinData`.

## Visão geral

A proposta é oferecer uma base de portfólio e estudo para automação de segurança com foco em três perguntas práticas:

- Como automatizar análise e enriquecimento sem perder controle operacional?
- Como permitir IA e MCP sem abrir espaço para execução irrestrita de ações?
- Como registrar decisões, aprovações e falhas sem expor segredos?

## ◈ Destaques

<p align="center">
  <img src="assets/lab-sec-destaques.png" alt="Destaques do Lab Sec Automação: SOC, CTI, IA governada, MCP, SOAR e observabilidade" width="900">
</p>

- Arquitetura orientada a governança, auditoria e menor privilégio.
- Integração entre n8n, MISP, MCP, IA controlada, SOAR e observabilidade.
- Human-in-the-loop para ações sensíveis, com rastreabilidade por `correlation_id`.
- Workflows documentados individualmente para estudo, portfólio e evolução segura.

## Objetivo do projeto

Demonstrar uma arquitetura de automação segura para SOC, threat intelligence e SOAR, preservando separação de responsabilidades entre coleta, enriquecimento, decisão, aprovação, auditoria e observabilidade.

O laboratório não substitui uma implantação produtiva. Ele fornece uma estrutura auditável e extensível para evoluir automações reais com menor privilégio, deny-by-default e Human-in-the-loop para ações sensíveis.

## Arquitetura

<p align="center">
  <img src="assets/lab-sec-arquitetura.png" alt="Imagem conceitual da arquitetura do Lab Sec Automação" width="900">
</p>

```mermaid
flowchart TD
  A[Eventos / Alertas / IOC] --> B[n8n]
  B --> C[MISP / Elastic / Observabilidade]
  C --> D[SOAR]
  D --> E[Agente IA Controlado]
  E --> F[MCP]
  F --> G{Governanca de Autonomia}
  G --> H[Nivel 1 - Automatico]
  G --> I[Nivel 2 - Aprovacao Humana]
  G --> J[Nivel 3 - Bloqueado]
  H --> K[Auditoria]
  I --> K
  J --> K
  K --> L[Elastic / Prometheus / Grafana]
```

O diagrama também está disponível em [`diagrams/arquitetura.mmd`](diagrams/arquitetura.mmd).

## Tecnologias

| Tecnologia | Papel no laboratório |
| --- | --- |
| n8n | Orquestração visual, triggers, credenciais e execução dos fluxos. |
| MISP | Enriquecimento de indicadores e contexto CTI. |
| MCP | Exposição e consumo de tools controladas. |
| Agentes de IA | Apoio à análise, sempre com governança de autonomia. |
| Human-in-the-loop | Aprovação explícita para ações de impacto. |
| SOAR | Orquestração laboratorial de caso, decisão e resposta controlada. |
| Elastic | Persistência e busca de eventos/auditoria. |
| Prometheus | Métricas operacionais e de saúde. |
| Grafana | Dashboards e alertas. |

## Pilares do projeto

| Pilar | Aplicação |
| --- | --- |
| n8n | Workflows numerados e importáveis. |
| Automação | Processamento de eventos, IOCs, métricas e decisões. |
| Cyber Threat Intelligence | Consulta e classificação de indicadores. |
| MISP | Integração `restSearch` em modo somente leitura. |
| MCP | Tools com allowlist, autenticação e bloqueio por padrão. |
| Agentes de IA | Assistência controlada, sem autoridade final irrestrita. |
| Human-in-the-loop | Decisões humanas para ações sensíveis. |
| SOAR | Encadeamento de enriquecimento, decisão, aprovação e auditoria. |
| Auditoria | Registro central com proteção contra segredos. |
| Elastic | Persistência planejada de eventos. |
| Prometheus | Métricas de execução, erro, latência e saúde. |
| Grafana | Visualização e alertas. |
| Segurança | Menor privilégio, HTTPS e credenciais no n8n. |
| Governança | Níveis de autonomia, rastreabilidade e bloqueio de risco. |
| Observabilidade | Saúde do n8n, do laboratório, MCP, IA e aprovações. |
| APIs e integrações | Endpoints parametrizados e credenciais fora do Git. |

## Mapa dos workflows

| LAB | Nome | Função | Status | Dependências principais |
| --- | --- | --- | --- | --- |
| LAB-01 | Observabilidade do n8n | Coleta saúde, execuções e inventário operacional do n8n. | VALIDADO | n8n API somente leitura |
| LAB-02 | Integração Elastic | Prepara documento e envio ao Elasticsearch. | ESTRUTURADO / AGUARDANDO ELASTIC | Elastic, credencial n8n |
| LAB-03 | Integração MISP | Normaliza IOC e consulta MISP em somente leitura. | VALIDADO | MISP, credencial n8n |
| LAB-04 | Alertas Grafana e Prometheus | Recebe e classifica alertas de observabilidade. | ESTRUTURADO / AGUARDANDO GRAFANA/PROMETHEUS | Grafana, Prometheus |
| LAB-05 | MCP Client — Base Segura | Consome tools MCP permitidas com allowlist. | ESTRUTURADO / TESTE MCP PENDENTE | MCP Server, bearer auth |
| LAB-06 | MCP Server — Tools Seguras | Expõe tool segura `consultar_status_lab`. | ESTRUTURADO / TESTE MCP PENDENTE | n8n MCP, bearer auth |
| LAB-07 | Agente IA Controlado | Classifica solicitação e autonomia permitida. | ESTRUTURADO / DEPENDENTE DE GEMINI E MCP | Gemini, MCP |
| LAB-08 | Human-in-the-loop | Gera aprovação, registra decisão e aprovador. | ESTRUTURADO | Processo de aprovação |
| LAB-09 | Auditoria Central | Normaliza auditoria e bloqueia payload com padrões sensíveis. | ESTRUTURADO | Contrato de auditoria |
| LAB-10 | SOAR Laboratorial | Orquestra caso, contexto, IA, governança e auditoria. | ESTRUTURADO | LAB-03, LAB-07, LAB-08, LAB-09 |
| LAB-11 | Persistência de Auditoria no Elastic | Prepara persistência de eventos de auditoria. | ESTRUTURADO / AGUARDANDO ELASTIC | Elastic, credencial n8n |
| LAB-12 | Observabilidade do Lab Sec | Consolida métricas do laboratório. | ESTRUTURADO | Eventos de observabilidade |
| LAB-13 | Prometheus — Métricas do Lab | Formata métricas para Prometheus. | ESTRUTURADO | Prometheus |
| LAB-14 | Alertas e Dashboard | Classifica alertas e prepara visão de dashboard. | ESTRUTURADO | Grafana, Prometheus |

## Status dos LABs

O repositório contém exatamente **LAB-01 a LAB-14**, sem lacunas, sem duplicados e sem LAB-00.

| Estado | LABs |
| --- | --- |
| Validado | LAB-01, LAB-03 |
| Estruturado | LAB-08, LAB-09, LAB-10, LAB-12, LAB-13, LAB-14 |
| Estruturado com dependência externa | LAB-02, LAB-04, LAB-05, LAB-06, LAB-07, LAB-11 |

## Fluxo operacional ponta a ponta

```text
Evento / IOC / alerta
  -> normalizacao e validacao
  -> enriquecimento MISP quando aplicavel
  -> consolidacao SOAR
  -> avaliacao por agente controlado
  -> classificacao de autonomia
  -> execucao de consulta, aprovacao humana ou bloqueio
  -> auditoria central
  -> persistencia, metricas, alertas e dashboard
```

## Governança

O desenho segue segurança por padrão:

- menor privilégio para credenciais e tools;
- deny-by-default para MCP e agente;
- allowlist explícita de tools permitidas;
- somente leitura quando aplicável;
- segregação entre teste e produção;
- classificação por nível de autonomia;
- aprovação humana para ações de impacto;
- bloqueio de operações críticas;
- auditoria central com `correlation_id`;
- proteção contra exposição de segredos em logs e auditoria.

## Níveis de autonomia

| Nível | Escopo | Decisão |
| --- | --- | --- |
| Nível 1 | Operações automáticas de baixo risco e somente leitura. | Pode executar quando estiver na allowlist. |
| Nível 2 | Operações que criam efeito operacional controlado. | Exige decisão ou aprovação humana. |
| Nível 3 | Operações sensíveis, destrutivas ou fora do escopo. | Bloqueio por padrão. |

## Human-in-the-loop

O **LAB-08** recebe solicitações de aprovação, gera contexto operacional, aguarda decisão, registra aprovador, decisão e comentário. Ele não executa silenciosamente ações sensíveis.

Esse controle é obrigatório para ações como bloqueio, isolamento, alteração de regra, contenção, notificação de impacto ou qualquer operação com risco operacional.

## MCP

A arquitetura MCP é dividida em dois LABs:

- **LAB-05 — MCP Client — Base Segura**: valida solicitação, aplica allowlist e chama apenas tools permitidas.
- **LAB-06 — MCP Server — Tools Seguras**: expõe tools controladas, começando por `consultar_status_lab`.

Controles previstos:

- Bearer Auth via credencial n8n;
- tool discovery controlado;
- deny-by-default;
- bloqueio de termos perigosos;
- HTTPS obrigatório em produção;
- auditoria de chamadas.

## MISP

O **LAB-03** normaliza indicadores, detecta tipo, consulta o endpoint `restSearch` do MISP e transforma a resposta em contexto CTI. A integração é somente leitura e deve usar credencial do n8n.

Nenhuma URL real de MISP é publicada. Use `MISP_BASE_URL` ou o placeholder `https://SEU-MISP.exemplo.com` durante a configuração.

## SOAR

O **LAB-10** funciona como orquestrador laboratorial:

```text
Evento -> enriquecimento -> IA -> autonomia -> acao/aprovacao/bloqueio -> auditoria -> observabilidade
```

Ele não deve executar contenção real sem runbook aprovado, credenciais de menor privilégio e Human-in-the-loop ativo.

## Auditoria

O **LAB-09** centraliza auditoria e valida padrões sensíveis antes de persistir eventos. Auditoria deve registrar metadados operacionais, decisões, status, origem e `correlation_id`, mas não deve gravar segredos, cookies, sessões, chaves ou tokens.

## Observabilidade

A observabilidade é distribuída entre:

- **LAB-01**: saúde do n8n, execuções, sucesso, erro, duração e separação produção/teste;
- **LAB-12**: métricas consolidadas do Lab Sec;
- **LAB-13**: exposição/formatação de métricas Prometheus;
- **LAB-14**: classificação de alertas e preparação de dashboard.

Métricas esperadas incluem taxa de erro, execuções lentas, chamadas MCP, falhas de IA, aprovações pendentes, aprovações aceitas e rejeições.

## Elastic

O Elastic é usado como destino planejado para eventos operacionais e auditoria. LAB-02 e LAB-11 estão estruturados, mas dependem de endpoint e credencial reais configurados no n8n.

## Prometheus

O Prometheus recebe métricas do laboratório para observabilidade contínua. LAB-13 está estruturado para essa camada e deve ser conectado ao ambiente de métricas escolhido.

## Grafana

O Grafana consome métricas e eventos para dashboard e alertas. LAB-04 e LAB-14 cobrem recebimento, classificação e preparação visual dos alertas.

## Segurança

Este repositório segue as seguintes regras:

- nenhuma credencial real é distribuída;
- nenhuma chave é armazenada nos workflows publicados;
- endpoints reais foram sanitizados;
- credenciais devem ser configuradas localmente no n8n;
- HTTPS deve ser usado em produção;
- webhooks externos devem ter autenticação;
- segredos não devem ir para logs ou auditoria;
- operações sensíveis usam controle de autonomia e Human-in-the-loop.

## Instalação

```bash
git clone <URL_DO_REPOSITORIO>
cd lab-sec-automacao
```

Depois importe os arquivos de `workflows/` no n8n e selecione manualmente as credenciais necessárias em cada node.

## Configuração

1. Revise `.env.example`.
2. Crie `.env` apenas no ambiente local, se necessário.
3. Configure endpoints reais no ambiente ou nos nodes após importação.
4. Crie credenciais no n8n.
5. Importe os workflows.
6. Teste primeiro com payloads fictícios de `examples/`.

## Credenciais

Nomes documentacionais aceitáveis no n8n:

| Credencial | Uso |
| --- | --- |
| LAB — n8n API Somente Leitura | Consulta de saúde, workflows e execuções. |
| LAB — MISP API | Consulta de IOC no MISP. |
| LAB — MCP Server Bearer | Autenticação MCP. |
| LAB — Elastic API Key | Envio ao Elastic. |
| LAB — Gemini | Agente IA controlado. |

O valor real da credencial deve ficar no cofre do n8n, nunca no Git.

## Variáveis

`.env.example` lista variáveis sem valores:

| Variável | Uso |
| --- | --- |
| `N8N_BASE_URL` | URL base do n8n. |
| `MISP_BASE_URL` | URL base do MISP. |
| `MCP_SERVER_URL` | URL do MCP Server. |
| `ELASTIC_BASE_URL` | URL base do Elastic. |
| `GRAFANA_BASE_URL` | URL base do Grafana. |
| `PROMETHEUS_BASE_URL` | URL base do Prometheus. |
| `N8N_API_KEY` | Chave da API n8n, quando não gerenciada apenas pelo cofre do n8n. |
| `MISP_API_KEY` | Chave MISP, preferencialmente como credencial n8n. |
| `MCP_BEARER_TOKEN` | Token MCP, preferencialmente como credencial n8n. |
| `GEMINI_API_KEY` | Chave Gemini, preferencialmente como credencial n8n. |
| `ELASTIC_API_KEY` | Chave Elastic, preferencialmente como credencial n8n. |

## Testes

Use os exemplos seguros:

- `examples/payload-ioc.json`
- `examples/payload-mcp.json`
- `examples/evento-auditoria.json`

Critérios mínimos:

- JSON importa no n8n;
- credenciais corretas selecionadas;
- endpoints apontam para laboratório;
- payload inválido retorna erro controlado;
- auditoria recebe `correlation_id`;
- ações sensíveis exigem aprovação.

## Troubleshooting

| Sintoma | Primeira verificação |
| --- | --- |
| Erro 401/403 | Credencial errada, ausente ou sem escopo. |
| Endpoint placeholder em execução | Configuração real ainda não aplicada no ambiente. |
| Tool MCP recusada | Tool fora da allowlist ou bloqueada por governança. |
| Evento bloqueado pela auditoria | Payload contém campo com padrão sensível. |
| Dashboard sem dados | Prometheus/Grafana ainda não conectados. |

## Limitações atuais

- LAB-05/LAB-06 dependem de infraestrutura MCP para teste ponta a ponta.
- LAB-07 depende de Gemini e MCP.
- LAB-11 depende de Elastic configurado.
- LAB-04/LAB-14 dependem de Grafana/Prometheus configurados.
- Produção exige revisão de autenticação, retenção, observabilidade, idempotência e runbooks.

## Roadmap

- [ ] Validar MCP Client/Server em ambiente dedicado.
- [ ] Conectar LAB-11 ao Elastic de laboratório.
- [ ] Publicar dashboard Grafana documentado.
- [ ] Adicionar runbooks de resposta com aprovação humana.
- [ ] Criar testes de regressão para importação dos workflows.
- [ ] Expandir catálogo de tools MCP somente leitura.

## Estrutura do repositório

```text
lab-sec-automacao/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── SECURITY-REVIEW.md
├── diagrams/
│   └── arquitetura.mmd
├── docs/
│   ├── arquitetura.md
│   ├── governanca.md
│   ├── seguranca.md
│   ├── instalacao.md
│   ├── configuracao.md
│   ├── testes.md
│   └── troubleshooting.md
├── examples/
│   ├── payload-ioc.json
│   ├── payload-mcp.json
│   └── evento-auditoria.json
└── workflows/
    ├── LAB-01-Observabilidade-n8n.json
    ├── LAB-02-Integracao-Elastic.json
    ├── LAB-03-Integracao-MISP.json
    ├── LAB-04-Alertas-Grafana-Prometheus.json
    ├── LAB-05-MCP-Client-Base-Segura.json
    ├── LAB-06-MCP-Server-Tools-Seguras.json
    ├── LAB-07-Agente-IA-Controlado.json
    ├── LAB-08-Human-in-the-loop.json
    ├── LAB-09-Auditoria-Central.json
    ├── LAB-10-SOAR-Laboratorial.json
    ├── LAB-11-Persistencia-Auditoria-Elastic.json
    ├── LAB-12-Observabilidade-Lab-Sec.json
    ├── LAB-13-Prometheus-Metricas-Lab.json
    └── LAB-14-Alertas-Dashboard.json
```

## ◈ Autoria

**Paula Sabino**<br>
Analista de Automação e Segurança

Projeto concebido, arquitetado e desenvolvido por Paula Sabino, com foco em automação de segurança, Cyber Threat Intelligence, governança de IA, MCP, SOAR e observabilidade.

GitHub: https://github.com/Paula-Tech007

## Licença

© 2026 Paula Sabino

Licensed under the MIT License. Consulte [`LICENSE`](LICENSE).

## Aviso de segurança

Este projeto é um laboratório. Não conecte a produção sem revisar credenciais, autenticação de webhooks, TLS, escopo de permissões, logs, retenção, auditoria, runbooks e aprovação humana para ações sensíveis.

**Prioridade do projeto:** segurança > integridade dos workflows > documentação > visual > publicação.
