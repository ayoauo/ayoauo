<div align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:352931,48:8D7773,100:F684B8&height=220&section=header&text=ayoauo&fontSize=48&fontAlignY=38&fontColor=FFF8FA&desc=software%20systems%20%C2%B7%20data%20%C2%B7%20automation&descSize=17&descAlignY=58&animation=fadeIn"
    width="100%"
    alt="ayoauo header"
  />
</div>

<div align="center">
  <img
    src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=17&duration=3200&pause=850&color=F684B8&center=true&vCenter=true&width=760&lines=data+models+%2F+backend+%2F+APIs+%2F+interfaces;system+architecture+%2F+data+flows+%2F+contracts;deterministic+workflows+%2F+traceable+results;automation+%2F+integrations+%2F+applied+AI"
    alt="Animated engineering focus"
  />
</div>

<p align="center">
  <img src="https://img.shields.io/badge/Python-8D7773?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-C18E94?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-6B555C?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-D6A0A8?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/React-59464D?style=flat-square&logo=react&logoColor=F2EDF0" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-A87580?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
</p>

I build software around data-heavy operational workflows — from data models and state transitions to backend logic, APIs, integrations, and interfaces.

I care about explicit contracts, deterministic behavior, idempotency, auditability, and AI integrations that stay inspectable and bounded.

## Selected work

### Environmental Time-Series Analytics

[![Repository](https://img.shields.io/badge/View_repository-environmental--timeseries--analytics-C18E94?style=for-the-badge&logo=github&logoColor=white&labelColor=4C3A40)](https://github.com/ayoauo/environmental-timeseries-analytics)

Time-series analytics for current and historical environmental measurements, temporal slices, anomaly detection, and AI-assisted answers grounded in stored data.

`Python` · `FastAPI` · `TimescaleDB` · `PostgreSQL` · `React` · `TypeScript` · `Docker`

**Engineering focus:** temporal modeling, SQL-backed retrieval, deterministic synthetic data, explicit API contracts, traceable AI data flow, migrations, tests, and clean-container verification.

---

### Repair Operations Control

[![Repository](https://img.shields.io/badge/View_repository-repair--operations--control-C18E94?style=for-the-badge&logo=github&logoColor=white&labelColor=4C3A40)](https://github.com/ayoauo/repair-operations-control)

Operational control workflow that turns crew messages into structured reports, work events, blockers, project state, attention reasons, and event history.

`Python` · `FastAPI` · `PostgreSQL` · `SQLAlchemy` · `React` · `TypeScript` · `Docker`

**Engineering focus:** raw-to-canonical data processing, validation, idempotency, state transitions, business rules, event history, read APIs, and reproducible verification.

---

### Tender Selection & AI Analysis

[![Repository](https://img.shields.io/badge/View_repository-tender--selection--ai--demo-C18E94?style=for-the-badge&logo=github&logoColor=white&labelColor=4C3A40)](https://github.com/ayoauo/tender-selection-ai-demo)

Tender-processing workflow with configurable hard filters, explainable weighted ranking, bounded AI analysis, document reuse, operational statuses, and action history.

`Python` · `FastAPI` · `SQLAlchemy` · `React` · `TypeScript` · `Docker`

**Engineering focus:** deterministic filtering and ranking, stable tie-breaking, SHA-256 deduplication, typed AI results, validation, status transitions, and auditability.

## Architecture & systems design

I design application architecture around operational data flows, stateful workflows, backend and integration boundaries, API contracts, access control, and modular systems.

Typical scope includes:

- domain and data models, relationships, statuses, and lifecycle rules
- module and service boundaries with explicit responsibilities
- API, integration, and cross-module contracts
- roles, authentication/authorization boundaries, and access-control structure
- state, event, and data flows across application layers
- failure handling, retries, idempotency, traceability, and recovery paths
- technical decomposition from operational process to runnable implementation

Detailed architecture artifacts for closed systems are intentionally kept private; the public repositories focus on implementation patterns and reproducible technical slices.

## Engineering patterns

```text
raw input -> validation -> normalized state -> business rules -> API -> interface
                         |                    |
                         +-> audit trail      +-> bounded AI workflow
```

- deterministic processing and stable ordering where repeatability matters
- preserved raw inputs and decision evidence alongside normalized state
- validation before mutation, with ambiguous or conflicting inputs routed to review or failure states
- idempotent, retry-safe writes and deduplication of reusable content
- bounded AI through typed outputs, validation, fallbacks, and manual-control boundaries
- migrations, automated tests, clean verification runs, and CI

## Core stack

<table>
  <tr>
    <td><strong>Architecture</strong></td>
    <td>Domain modeling · system decomposition · API contracts · state/event flows · access boundaries</td>
  </tr>
  <tr>
    <td><strong>Backend</strong></td>
    <td>Python · FastAPI · Pydantic · SQLAlchemy · async/await</td>
  </tr>
  <tr>
    <td><strong>Data</strong></td>
    <td>PostgreSQL · TimescaleDB · SQL · Alembic · Pandas</td>
  </tr>
  <tr>
    <td><strong>Integrations</strong></td>
    <td>REST API · Webhooks · n8n · MQTT · external APIs</td>
  </tr>
  <tr>
    <td><strong>AI</strong></td>
    <td>AI/LLM integrations · MCP · LangChain · LlamaIndex</td>
  </tr>
  <tr>
    <td><strong>Frontend</strong></td>
    <td>React · TypeScript · JavaScript · HTML · CSS</td>
  </tr>
  <tr>
    <td><strong>Quality</strong></td>
    <td>pytest · integration testing · Ruff · GitHub Actions · CI</td>
  </tr>
  <tr>
    <td><strong>Infrastructure</strong></td>
    <td>Docker · Docker Compose · Nginx · Linux · Git/GitHub</td>
  </tr>
</table>

<details>
<summary><strong>Additional tooling</strong></summary>
<br />

Playwright · Selenium · BeautifulSoup · Google Sheets API · Telegram Bot API · Make · Figma

</details>

<div align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:F684B8,52:8D7773,100:352931&height=105&section=footer"
    width="100%"
    alt="footer"
  />
</div>
