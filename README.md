<div align="center">

# 🛠️ Sistema T.I. — ITSM

**Plataforma de gestão de serviços de TI (ITSM) inspirada em ITIL: chamados de 4 tipos, SLA em horário útil, aprovações multinível, CMDB, catálogo de serviços, base de conhecimento e integração com GLPI e LDAP/AD.**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0%20async-D71F00?logo=sqlalchemy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-5.4-37814A?logo=celery&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?logo=docker&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

</div>

---

## 📋 Visão geral

Ferramentas de helpdesk genéricas costumam tratar todo chamado do mesmo jeito. O **Sistema T.I.** separa os fluxos que a prática ITIL distingue (**Incidente, Requisição, Problema e Mudança**), calcula SLA **considerando expediente e feriados**, exige aprovação em níveis quando o item do catálogo pede e relaciona chamados aos itens de configuração (CMDB). Foi pensado para um setor de TI universitário que já usa **GLPI** e **Active Directory**.

## ✨ Funcionalidades

| Módulo | O que está implementado | Código |
|---|---|---|
| 🎫 **Chamados ITSM** | Tipos `INCIDENTE`, `REQUISIÇÃO`, `PROBLEMA`, `MUDANÇA`; status, prioridade, urgência e impacto | `models/ticket.py`, `services/ticket_service.py` |
| ⏱️ **SLA** | Calendários com feriados, cálculo em **horário útil** e recálculo automático do status a cada **5 min** (Celery Beat) | `services/sla_service.py`, `tasks/check_sla_status.py` |
| ✅ **Aprovações** | Workflow **multinível** definido no catálogo; aprovação avança de nível, rejeição cancela o chamado; notificação por e-mail | `services/approval_service.py`, `services/approval_notification_service.py` |
| 🧩 **CMDB** | Itens de configuração e relacionamentos entre eles | `models/cmdb.py`, `services/cmdb_service.py` |
| 🛒 **Catálogo de serviços** | Itens solicitáveis com níveis de aprovação | `models/service_catalog.py` |
| 📚 **Base de conhecimento** | Categorias, artigos e feedback dos leitores | `services/knowledge_service.py` |
| 💻 **Ativos e licenças** | Inventário de ativos e controle de licenças | `models/asset.py`, `models/licensing.py` |
| 🔗 **GLPI** | Cliente da REST API: sessão, leitura/criação/atualização de chamados e leitura de ativos | `services/glpi_service.py` |
| 🔐 **Autenticação** | LDAP/AD (`ldap3`) com fallback para contas locais, JWT (`python-jose`) e senhas com bcrypt | `services/auth_service.py`, `core/security.py` |
| 📊 **Dashboard e relatórios** | Resumo do painel, métricas de chamados, exportação **CSV** e relatório de inventário | `services/dashboard_service.py`, `services/report_service.py` |
| 🧾 **Auditoria** | Modelo de log de auditoria | `models/audit.py` |

## 🏗️ Arquitetura

```mermaid
flowchart LR
    U([Usuário / Técnico]) --> NG

    NG["Nginx<br/>reverse proxy"]
    NG -- "/" --> FE["Frontend SPA<br/>React 18 + TS + Vite<br/>React Query · Zustand"]
    NG -- "/api · /ws · /health" --> API

    subgraph DOCKER["docker compose"]
        API["api<br/>FastAPI + Uvicorn"]
        W["celery_worker"]
        B["celery_beat<br/>SLA a cada 5 min"]
        DB[("PostgreSQL 15")]
        R[("Redis 7<br/>cache + broker")]
        L[("OpenLDAP<br/>dev")]
    end

    API --> DB
    API --> R
    API -- "ldap3" --> L
    B --> R --> W --> DB
    API -- "httpx · REST API" --> GLPI[(GLPI)]
    API -- "SMTP" --> MAIL[[E-mail]]
```

### Ciclo de um chamado com aprovação

```mermaid
stateDiagram-v2
    [*] --> Aberto: usuário abre via catálogo
    Aberto --> AguardandoAprovacao: item exige aprovação
    AguardandoAprovacao --> AguardandoAprovacao: aprovado no nível N → cria nível N+1
    AguardandoAprovacao --> EmAtendimento: último nível aprovado
    AguardandoAprovacao --> Cancelado: rejeitado
    Aberto --> EmAtendimento: sem aprovação
    EmAtendimento --> Resolvido
    Resolvido --> [*]
    note right of EmAtendimento: SLA medido em horário útil,<br/>descontando feriados do calendário
```

## 🧰 Stack técnica

| Camada | Tecnologia |
|---|---|
| API | Python 3.11+, FastAPI 0.115, Uvicorn, Pydantic 2 |
| Dados | SQLAlchemy 2.0 async + asyncpg, Alembic (migrations), PostgreSQL 15 |
| Assíncrono | Celery 5.4 + Redis 7, APScheduler |
| Segurança | JWT (`python-jose`), bcrypt (`passlib`), LDAP (`ldap3`) |
| Integrações | GLPI REST API (`httpx`), SMTP |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, React Query, Zustand, Axios, socket.io-client |
| Infra | Docker Compose (Postgres, Redis, OpenLDAP, API, worker, beat), Nginx |
| Testes | pytest + pytest-asyncio |

## 📁 Estrutura

```
sistema-ti/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/routes/     # approvals · assets · auth · cmdb · dashboard · knowledge
│   │   │                   # service_catalog · sla · tickets · users
│   │   ├── core/           # config · database · security · cache
│   │   ├── models/         # 12 modelos SQLAlchemy
│   │   ├── schemas/        # Pydantic
│   │   ├── services/       # regras de negócio + integrações (GLPI, e-mail, LDAP)
│   │   └── tasks/          # Celery: SLA, tickets, LDAP
│   ├── alembic/            # migrations
│   ├── tests/              # SLA em horário útil e fluxo de aprovação
│   └── requirements.txt
├── frontend/src/           # pages · components · stores · services · hooks
├── infra/nginx/nginx.conf
├── docker-compose.yml
└── Documentos/             # documentação e especificação do projeto
```

## 🚀 Como executar

**Com Docker** (sobe Postgres, Redis, OpenLDAP, API, worker e beat):

```bash
git clone https://github.com/felipebandeira23/sistema-ti.git
cd sistema-ti
cp backend/.env.example backend/.env   # troque TODAS as senhas e o SECRET_KEY
docker compose up -d
docker compose logs -f api
```

- API: `http://localhost:8000` · Swagger: `http://localhost:8000/docs`

**Frontend** (fora do compose):

```bash
cd frontend
npm install
npm run dev          # http://localhost:3000
```

**Backend sem Docker:**

```bash
cd backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload
pytest
```

### Variáveis de ambiente (`backend/.env`)

| Grupo | Variáveis | Exemplo |
|---|---|---|
| App | `SECRET_KEY`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `REFRESH_TOKEN_EXPIRE_DAYS` | `chave-aleatoria` |
| Banco / cache | `DATABASE_URL`, `REDIS_URL` | `postgresql+asyncpg://<USER>:<SENHA>@db:5432/<DB>` |
| LDAP | `LDAP_ENABLED`, `LDAP_SERVER`, `LDAP_BASE_DN`, `LDAP_BIND_DN`, `LDAP_BIND_PASSWORD` | `ldap://<HOST>` |
| Admin inicial | `ADMIN_USERNAME`, `ADMIN_PASSWORD` | `admin` / `sua-senha` |
| SMTP | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM_EMAIL` | `smtp.<DOMINIO>` |
| GLPI | `GLPI_ENABLED`, `GLPI_URL`, `GLPI_API_TOKEN` | `https://<HOST-GLPI>` / `seu-token` |

## 📌 Status

🟡 **Em desenvolvimento.** Backend com os módulos acima e testes unitários do cálculo de SLA e do fluxo de aprovação; frontend com páginas para cada módulo. Ainda não há pipeline de CI. Tarefas agendadas de sincronização LDAP diária e fechamento automático de chamados inativos estão previstas (comentadas no Celery Beat), mas não ativas.

---

<div align="center"><sub>Desenvolvido por <a href="https://github.com/felipebandeira23">Felipe Bandeira</a></sub></div>
