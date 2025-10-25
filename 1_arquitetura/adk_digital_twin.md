# Gêmeo Digital da Arquitetura de Agentes AIDO (Backend)

*Última Atualização: [Data da atualização]*

## Introdução

Este documento é um "espelho" vivo da arquitetura de agentes do backend do AIDO, que reside no pacote `packages/agent-py` do monorepo. Seu propósito é refletir o estado **"as-is"** (como está) da implementação.

---

## 1. Visão Geral da Comunicação dos Agentes

```mermaid
graph TD
    subgraph "Pacote: agent-py"
        Root("🤖 aido_orchestrator");
        TA("🔊 transcription_agent");
        MWA("✍️ manual_writer_agent");

        Root -- "Chama (A2A)" --> TA;
        TA -- "Retorna Texto" --> Root;
        Root -- "Chama (A2A)" --> MWA;
        MWA -- "Retorna Markdown" --> Root;
    end
```

---

## 2. Registro de Agentes

*Localização Base: `packages/agent-py/src/agents/`*

### 2.1. `aido_orchestrator`

- **Caminho:** `aido_orchestrator/agent.py`
- **Tipo de Agente:** `google.adk.agents.Agent`
- **Responsabilidade Principal:** Orquestrar o fluxo de trabalho, gerenciar a comunicação com a UI (AG-UI) e ser o único ponto de contato com o sistema de arquivos e o banco de dados para escrita.

### 2.2. `transcription_agent`

- **Caminho:** `transcription_agent/agent.py`
- **Tipo de Agente:** `google.adk.agents.SequentialAgent`
- **Responsabilidade Principal:** Converter um arquivo de mídia em texto.

### 2.3. `manual_writer_agent`

- **Caminho:** `manual_writer_agent/agent.py`
- **Tipo de Agente:** `google.adk.agents.LoopAgent`
- **Responsabilidade Principal:** Gerar um rascunho de manual em Markdown a partir de um texto.

---

## 3. Protocolos e Contratos

- **A2A (Agent-to-Agent):**
    - **Implementação:** Todos os agentes rodam dentro do mesmo serviço `agent-py`. A comunicação é feita através de chamadas de função Python diretas entre os módulos, orquestradas pelo `aido_orchestrator`.
    - **Contrato de Dados:** *[a ser preenchido com os schemas Pydantic ou exemplos de JSON para as mensagens entre os agentes]*

- **Shared Types:**
    - **Localização:** `packages/shared-types/`
    - **Propósito:** Garantir a consistência dos tipos de dados (ex: payloads de HITL) entre o frontend (`packages/ui`) e o backend (`packages/agent-py`).

---

## 4. Estado e Persistência

- **Serviço:** `[a ser preenchido, ex: DatabaseSessionService]`
- **Banco de Dados:** `[a ser preenchido, ex: PostgreSQL]`
- **Schema Principal:** *[a ser preenchido com os detalhes das tabelas/modelos de dados para as sessões]*
