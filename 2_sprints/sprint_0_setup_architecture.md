# Sprint 0 — Fundação da Arquitetura Monorepo

O objetivo deste sprint é construir o esqueleto funcional do projeto AIDO, utilizando uma estrutura de **monorepo** para gerenciar os pacotes de frontend, backend e código compartilhado. Ao final, teremos a fundação do nosso backend (`agent-py`) com os agentes se comunicando e os pontos de HITL definidos, prontos para serem consumidos pela UI via o protocolo AG-UI.

---

## 1. Backlog da Tarefa 📋

| ID     | Sub-tarefa                                                                                                | Status |
| :----- | :-------------------------------------------------------------------------------------------------------- | :----- |
| S0-T01 | **Usar o 'Better T-Stack' para gerar a estrutura inicial do monorepo.**                                     | [ ]    |
| S0-T02 | Dentro do monorepo, estruturar o pacote `agent-py` com as pastas para os agentes.                           | [ ]    |
| S0-T03 | Implementar o esqueleto do `aido_orchestrator` (Root Agent).                                                | [ ]    |
| S0-T04 | Implementar o `TranscriptionAgent` como um `SequentialAgent`.                                               | [ ]    |
| S0-T05 | Implementar o `ManualWriterAgent` como um `LoopAgent`.                                                      | [ ]    |
| S0-T06 | No `agent-py`, envolver os agentes com o middleware `ADKAgent` da biblioteca `ag_ui_adk`.                  | [ ]    |
| S0-T07 | Expor os agentes "envelopados" via endpoints FastAPI usando `add_adk_fastapi_endpoint`.                     | [ ]    |
| S0-T08 | Configurar o `turbo.json` e os scripts no `package.json` raiz para gerenciar os workspaces `ui` e `agent-py`. | [ ]    |

---

## 2. Visão Geral da Solução 🚀

A solução consiste em usar o `pnpm` e o `Turborepo` para criar um monorepo. No backend (`agent-py`), os agentes ADK (`aido_orchestrator`, etc.) serão envolvidos pela classe `ADKAgent` do pacote `ag_ui_adk`. Isso os tornará compatíveis com o protocolo AG-UI. Um servidor `FastAPI` será usado para expor cada agente em um endpoint HTTP, tornando-os acessíveis para o frontend.

---

## 3. Implementação Detalhada 🧱

-   **Estrutura de Código**:
    -   O comando `pnpm create better-t-stack@latest` criará a base do monorepo em `aido-monorepo/`.
    -   A pasta `packages/agent-py/src/agents/` será criada manualmente para abrigar os agentes ADK.
    -   Um arquivo `packages/agent-py/src/main.py` será criado para configurar o servidor FastAPI e os endpoints dos agentes.
-   **Fluxo de Execução**:
    1.  O `main.py` importa os agentes ADK (ex: `aido_orchestrator`).
    2.  Cada agente ADK é instanciado e passado para o construtor do middleware `ADKAgent`.
    3.  A função `add_adk_fastapi_endpoint(app, adk_agent_wrapper, path="/orchestrator")` é chamada para criar um endpoint HTTP para o agente.
-   **Novas Dependências**:
    -   `pnpm`, `turborepo` (Node.js)
    -   `google-adk`, `fastapi`, `uvicorn`, `ag-ui-adk` (Python, no `agent-py`)

---

## 4. Problemas Encontrados e Correções 🔧

| Situação                                     | Causa Raiz                                                                    | Correção Aplicada                                                                                                |
| :------------------------------------------- | :---------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| Falha ao carregar agentes no `adk web`.        | O ADK CLI espera ser executado no diretório **pai** das pastas dos agentes.     | Executar `adk web` a partir da raiz do monorepo (`aido-monorepo/`), não de dentro de `packages/agent-py`.            |
| Ambiguidade de nomes entre projeto e pacotes. | Nomear o backend com o mesmo nome do projeto (`Aido`) causa confusão.           | Adotar nomes descritivos para os pacotes, como `agent-py` para o backend e `ui` para o frontend.                 |

---

## 5. Boas Práticas Aplicadas ✅

-   **Estrutura**: Adoção de um **Monorepo** com `Turborepo` para centralizar o gerenciamento de pacotes.
-   ** desacoplamento**: O uso do middleware `ADKAgent` e de um servidor API desacopla o frontend do backend, permitindo que evoluam de forma independente.
-   **Segurança**: Utilização de um arquivo `.env.example` no pacote `agent-py` para nunca comitar chaves de API.

---

## 6. Checklist de Entrega 📦

-   [ ] A estrutura de pastas do monorepo foi criada com sucesso em `aido-monorepo/`.
-   [ ] Os pacotes `ui` e `agent-py` existem dentro da pasta `packages/`.
-   [ ] O `package.json` raiz e o `turbo.json` estão configurados.
-   [ ] O servidor FastAPI no `agent-py` sobe e expõe pelo menos um endpoint de agente que responde a requisições HTTP.

---

## 7. Próximos Passos 🔮

-   **Sprint 1 (Testes e Refinamento):** Adicionar testes automatizados (`pytest`) para validar a arquitetura do pacote `agent-py`, incluindo os endpoints da API.

---

## 8. Referências 📚

-   **Arquitetura de Referência**: `@eng_contexto/1_arquitetura/adk_architecture.md`
-   **Exemplo Prático (Dojo)**: `@eng_contexto/5_projetos/ag-ui/dojo/agentic_chat/`
-   **Turborepo Docs**: [https://turbo.build/repo/docs](https://turbo.build/repo/docs)

---

<!-- Tarefa pronta para iniciar a implementação. -->
