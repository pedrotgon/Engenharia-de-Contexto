# AIDO - Plano Arquitetural Completo (Monorepo)

## Introdução

Este documento é o "plano mestre" para a reconstrução do projeto AIDO. O objetivo é criar um sistema de IA multi-agente, escalável e interativo, utilizando uma estrutura de **monorepo** para garantir a manutenibilidade e a eficiência do desenvolvimento full-stack.

---

## 1. Arquitetura Geral da Aplicação

A arquitetura holística do sistema foi desenhada para separar claramente as responsabilidades entre a interface do usuário, o backend dos agentes e a infraestrutura de dados, permitindo interações humanas (Human-in-the-Loop) em pontos-chave.

```mermaid
graph TD
    subgraph "Monorepo (Repositório Único)"
        direction LR
        subgraph "packages/ui (Frontend)"
            UI(💻 Aplicação React / AG-UI);
        end
        subgraph "packages/agent-py (Backend)"
            direction TB
            API(🌐 API Gateway - FastAPI);
            subgraph "src/agents/"
                Root("🤖 aido_orchestrator");
                TA("🔊 transcription_agent");
                MWA("✍️ manual_writer_agent");
            end
        end
        subgraph "packages/shared-types (Tipos Compartilhados)"
            Types(📝 Definições TypeScript)
        end
    end

    User(👤 Usuário) --> UI;
    UI -- "AG-UI" --> API;
    API -- "Encaminha" --> Root;
    Root -- "A2A" --> TA & MWA;

    UI -.-> Types;
    API -.-> Types;
```

---

## 2. Plano de Sprints

A construção será dividida em entregas de valor claras e incrementais.

### Sprint 0: Fundação da Arquitetura Monorepo
- **Objetivo:** Construir o esqueleto funcional do projeto, com a estrutura de monorepo, os agentes se comunicando e os pontos de interação humana definidos.
- **Entregas:** Estrutura de monorepo com `Turborepo`, pacote `agent-py` com os 3 agentes, pacote `ui` para o frontend, e o pacote `shared-types`.

### Sprint 1: Testes e Refinamento
- **Objetivo:** Solidificar a base do Sprint 0 com testes automatizados para garantir robustez.
- **Entregas:** Ambiente de testes com `pytest`, testes unitários e de integração para o backend, e refinamento dos prompts do LLM.

### Sprint 2: Memória e Persistência
- **Objetivo:** Dar memória de longo prazo ao AIDO.
- **Entregas:** Integração com um banco de dados **Postgres** usando `SQLAlchemy` e o `DatabaseSessionService` do ADK.

### Sprint 3: Interface de Usuário (UI) Interativa
- **Objetivo:** Construir a aplicação frontend dedicada que implementa os pontos de HITL.
- **Entregas:** Componentes React para o "Card de Aprovação" e para o "Editor Interativo", com a lógica de comunicação via **AG-UI** e **Shared State**.

### Sprint 4: Deploy em Nuvem
- **Objetivo:** Preparar e implantar o AIDO em um ambiente de produção escalável.
- **Entregas:** `Dockerfile` para o serviço `agent-py`, deploy no **Google Cloud Run**, e configuração do auto-scaling.
