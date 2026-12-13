# tas

> *Integrante do ecossistema **MultiVerso IO · IO Santos Group** — documentação técnica mantida pelo **Agente CLIO** (`Pantheon IO · penta-spec-cli`).*

<div align="center">

**Projeto de software tas estruturado e documentado automaticamente pelo Agente CLIO.**

![Version](https://img.shields.io/badge/version-1.0.0-4f46e5)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Tested-0A9EDC?logo=pytest&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![CLIO](https://img.shields.io/badge/CLIO_Docs-Pantheon_IO-059669)

</div>

---

## 📖 Sumário

- [Visão Geral](#-visão-geral)
- [Arquitetura & Fluxo](#-arquitetura--fluxo)
- [Stack & Tecnologias Reais](#-stack--tecnologias-reais)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Endpoints HTTP Detectados](#-endpoints-http-detectados)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Documentação Completa (`docs/`)](#-documentação-completa-docs)
- [Como Executar Localmente](#-como-executar-localmente)
- [Testes & Qualidade](#-testes--qualidade)

---

## 🌟 Visão Geral

Projeto de software tas estruturado e documentado automaticamente pelo Agente CLIO.

| Dimensão | Estado Mapeado no Repositório |
| :--- | :--- |
| **Stack Principal** | `Python` |
| **Versão** | `1.0.0` |
| **Base de Código** | `31` arquivo(s)-fonte · `2` arquivo(s) de teste |
| **Containerização** | Docker Compose + Dockerfiles disponíveis |
| **Endpoints / Scripts** | `4` rota(s) HTTP · `0` script(s) · `0` comando(s) CLI |

---

## 🏗️ Arquitetura & Fluxo

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["tas (Python)"]
        app["app (25 arq.)"]
        scripts["scripts (7 arq.)"]
    end
    USER --> app
    app --> scripts
    subgraph INFRA["Dados, Mensageria & IA"]
        PG["PostgreSQL / pgvector"]
        REDIS["Redis Cache / PubSub"]
    end
    scripts -.-> PG
    scripts -.-> REDIS
```

---

## 🛠️ Stack & Tecnologias Reais

| Categoria / Tecnologia | Status no Repositório |
| :--- | :--- |
| **Docker** | Detectado nos manifestos e código-fonte real |
| **FastAPI** | Detectado nos manifestos e código-fonte real |
| **PostgreSQL** | Detectado nos manifestos e código-fonte real |
| **Pydantic** | Detectado nos manifestos e código-fonte real |
| **Pytest** | Detectado nos manifestos e código-fonte real |
| **Python** | Detectado nos manifestos e código-fonte real |
| **Redis** | Detectado nos manifestos e código-fonte real |

---

## 📁 Estrutura de Pastas

| Módulo | Caminho | Arquivos | Docker | Papel Identificado |
| :--- | :--- | :---: | :---: | :--- |
| **app** | `app/` | 25 | Não | Módulo `app` |
| **scripts** | `scripts/` | 7 | Não | Módulo `scripts` |

```text
tas/
├── app/
│   ├── api/
│   ├── core/
│   ├── db/
│   ├── engines/
│   ├── schemas/
│   ├── services/
│   ├── __init__.py
│   └── main.py
├── scripts/
│   ├── .keep
│   ├── deploy_start.sh
│   ├── init_db.py
│   ├── mass_ingest.py
│   ├── start.sh
│   ├── sync_user_db.py
│   ├── test_ingest.py
│   └── test_recommend.py
├── tests/
│   └── .keep
├── .env
├── .env.example
├── a.py
├── docker-compose.yml
├── Dockerfile
├── gunicorn_conf.py
├── README_TAS.md
├── requirements.txt
├── requirements_prod.txt
└── run_tas.py
```

---

## 🔌 Endpoints HTTP Detectados

| Método | Rota | Arquivo |
| :---: | :--- | :--- |
| `GET` | `/health` | `app/main.py` |
| `POST` | `/track` | `app/api/v1/endpoints/events.py` |
| `POST` | `/` | `app/api/v1/endpoints/recommend.py` |
| `POST` | `/update_profile` | `app/api/v1/endpoints/user.py` |

---

## 🔐 Variáveis de Ambiente

Configure estas variáveis em um arquivo `.env` local (nunca versione segredos no Git):

```env
DATABASE_URL=
```

---

## 📚 Documentação Completa (`docs/`)

| Guia | Descrição |
| :--- | :--- |
| [**docs/ARCHITECTURE.md**](docs/ARCHITECTURE.md) | Topologia do sistema, diagrama Mermaid, responsabilidades dos módulos e superfícies de integração. |
| [**docs/CONTRIBUTING.md**](docs/CONTRIBUTING.md) | Fluxo de contribuição, padrões de commit e checklist de validação Zero-Trust. |

---

## 💻 Como Executar Localmente

### Python

```bash
# 1. Crie e ative o ambiente virtual
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1 | Linux/macOS: source .venv/bin/activate

# 2. Instale as dependências
pip install -r requirements.txt  # ou pip install -e .
```

### Com Docker Compose

```bash
cp .env.example .env
docker compose up --build
```

---

## ✅ Testes & Qualidade

```bash
python -m pytest -v
penta-spec doctor -p .
```

---

<div align="center">
Desenvolvido por <b>IO Santos Group / MultiVerso IO</b> · Documentado pelo <b>Agente CLIO (Pantheon IO)</b> em 2026-12-13 23:21 UTC
</div>
