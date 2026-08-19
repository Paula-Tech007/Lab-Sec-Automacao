# Arquitetura

O Lab Sec Automação é organizado como uma malha de workflows n8n com responsabilidades separadas. O desenho evita concentração excessiva de lógica em um único fluxo e facilita auditoria, revisão e evolução incremental.

## Camadas

| Camada | Responsabilidade | LABs |
| --- | --- | --- |
| Entrada e saúde | Receber eventos, coletar status e separar teste/produção. | LAB-01, LAB-04 |
| Enriquecimento CTI | Normalizar IOC e consultar MISP em modo somente leitura. | LAB-03 |
| MCP | Consumir e expor tools seguras com autenticação e allowlist. | LAB-05, LAB-06 |
| IA governada | Classificar intenção, risco e autonomia permitida. | LAB-07 |
| Aprovação humana | Controlar ações sensíveis antes de qualquer efeito operacional. | LAB-08 |
| Auditoria | Registrar decisões, status, origem e correlation ID sem segredos. | LAB-09 |
| SOAR | Orquestrar caso, contexto, decisão, aprovação e auditoria. | LAB-10 |
| Observabilidade | Persistir eventos, expor métricas e alimentar dashboards. | LAB-11, LAB-12, LAB-13, LAB-14 |

## Fluxo conceitual

```mermaid
flowchart TD
  A[Eventos / Alertas / IOC] --> B[n8n]
  B --> C[Validacao e normalizacao]
  C --> D[MISP - CTI somente leitura]
  C --> E[Observabilidade]
  D --> F[SOAR]
  E --> F
  F --> G[Agente IA Controlado]
  G --> H[MCP Client]
  H --> I[MCP Server]
  G --> J{Governanca de Autonomia}
  J --> K[Nivel 1 - automatico]
  J --> L[Nivel 2 - aprovacao humana]
  J --> M[Nivel 3 - bloqueado]
  L --> N[Human-in-the-loop]
  K --> O[Auditoria]
  N --> O
  M --> O
  I --> O
  O --> P[Elastic]
  O --> Q[Prometheus]
  P --> R[Grafana]
  Q --> R
```

## Fronteiras de segurança

- Credenciais ficam no cofre do n8n.
- Endpoints reais não são versionados.
- MCP usa allowlist e deny-by-default.
- Ações sensíveis passam por Human-in-the-loop.
- Auditoria bloqueia ou redige campos com padrão sensível.
- HTTPS é obrigatório para integrações externas em produção.

## Integrações principais

- MISP: consulta de IOC e contexto CTI.
- Elastic: persistência de auditoria e eventos.
- Prometheus: métricas de execução, erro e saúde.
- Grafana: dashboards e alertas.
- MCP: tools controladas para automação assistida.
- IA: análise e classificação, sem autoridade final irrestrita.
