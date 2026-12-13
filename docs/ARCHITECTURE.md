# Arquitetura Técnica — tas

> **Versão:** `1.0.0` | **Stack Principal:** `Python`

## 1. Visão Topológica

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

## 2. Responsabilidade dos Módulos

### `app/`
- **Arquivos mapeados:** 25
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `app`

### `scripts/`
- **Arquivos mapeados:** 7
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `scripts`

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 4
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 1

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*
