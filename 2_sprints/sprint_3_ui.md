# Sprint 3 - Interface Interativa com AG-UI e CopilotKit

O objetivo deste sprint é construir a interface de usuário (UI) dedicada para o AIDO, que viverá no pacote `packages/ui`. Usaremos o framework **CopilotKit** para implementar o protocolo AG-UI, criando uma UI rica e interativa que se comunica em tempo real com nossos agentes no backend.

---

## 1. Backlog da Tarefa 📋

| ID     | Sub-tarefa                                                                                                | Status |
| :----- | :-------------------------------------------------------------------------------------------------------- | :----- |
| S3-T01 | Adicionar as dependências do CopilotKit (`@copilotkit/react-core`, `@copilotkit/react-ui`) ao `package.json` do pacote `ui`. | [ ]    |
| S3-T02 | Envolver a aplicação React com o provider `<CopilotKit runtimeUrl=...>` apontando para o nosso backend.     | [ ]    |
| S3-T03 | Desenvolver o componente para HITL 1 (Aprovação), usando `useCopilotAction` para enviar a decisão.         | [ ]    |
| S3-T04 | Desenvolver o componente para HITL 2 (Editor), usando `useCopilotReadable` para ler o estado do agente.    | [ ]    |
| S3-T05 | Implementar a sincronização de estado do editor de volta para o agente.                                    | [ ]    |

---

## 2. Visão Geral da Solução 🚀

A solução utilizará o **CopilotKit** para criar a ponte entre o frontend em React e o backend em Python/ADK. O componente principal `<CopilotKit>` gerenciará a conexão. Usaremos hooks específicos para cada tipo de interação:
-   `useCopilotAction`: Para criar ferramentas de frontend que o agente pode chamar (ex: `aprovar_transcricao`).
-   `useCopilotReadable`: Para que a UI possa ler e reagir a mudanças de estado no agente em tempo real (ex: exibir o rascunho do manual).

---

## 3. Implementação Detalhada 🧱

-   **Estrutura de Código**:
    -   `packages/ui/src/app/layout.tsx`: Onde o provider `<CopilotKit>` será configurado.
    -   `packages/ui/src/components/TranscriptionCard.tsx`: Componente para o HITL 1, que conterá um `useCopilotAction` para `aprovar` ou `rejeitar`.
    -   `packages/ui/src/components/ManualEditor.tsx`: Componente para o HITL 2, que usará `useCopilotReadable` para obter o texto do agente.
-   **Fluxo de Execução (HITL 2 - Editor)**:
    1.  O `aido_orchestrator` atualiza uma variável de estado (ex: `draft_markdown`).
    2.  O hook `useCopilotReadable('draft_markdown')` no frontend recebe o novo valor e o renderiza no editor.
    3.  O usuário edita o texto, e o estado local do componente é atualizado.
    4.  Ao clicar em "Salvar", uma ação `useCopilotAction` chamada `salvar_manual` é invocada, enviando o conteúdo final para o backend.
-   **Novas Dependências**:
    -   `@copilotkit/react-core`, `@copilotkit/react-ui`.

---

## 4. Problemas Encontrados e Correções 🔧

| Situação                                      | Causa Raiz                                                                                             | Correção Aplicada                                                                                                                                                            |
| :-------------------------------------------- | :----------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Sincronização de estado complexa entre UI e Agente. | Tentar implementar manualmente a comunicação bidirecional.                                             | Adotar o `CopilotKit`, que abstrai a complexidade com hooks como `useCopilotReadable` e `useCopilotAction`.                                                                  |
| CORS (Cross-Origin Resource Sharing) errors.  | O servidor de desenvolvimento do frontend (`Vite`/`Next.js`) e o backend (`FastAPI`) rodam em portas diferentes. | Configurar o middleware `CORSMiddleware` no FastAPI para permitir requisições da origem do frontend.                                                                        |

---

## 5. Boas Práticas Aplicadas ✅

-   **Componentização**: A UI será construída com componentes React reutilizáveis.
-   **Estado Declarativo**: O uso dos hooks do `CopilotKit` permite que a UI reaja de forma declarativa às mudanças de estado no backend.
-   **Protocolo Definido**: A comunicação segue o protocolo AG-UI, um padrão robusto para interação entre humanos e agentes.

---

## 6. Checklist de Entrega 📦

-   [ ] O componente de aprovação da transcrição (HITL 1) é renderizado e envia a decisão para o agente.
-   [ ] O editor de markdown (HITL 2) é populado com o conteúdo do `manual_writer_agent` via `useCopilotReadable`.
-   [ ] As edições do usuário no editor são sincronizadas de volta para o estado do `aido_orchestrator`.
-   [ ] Clicar em "Salvar Manual" dispara a `useCopilotAction` correta no backend.

---

## 7. Próximos Passos 🔮

-   **Sprint 4 (Deploy com Docker e Google Cloud Run):** Com os pacotes `agent-py` e `ui` funcionais e integrados, o próximo passo é preparar para o deploy na nuvem.

---

## 8. Referências 📚

-   **Referência Local (Dojo)**: `@eng_contexto/5_projetos/ag-ui/dojo/`
-   **Referência Local (ADK Training)**: `@eng_contexto/5_projetos/adk_training/31_react_vite_adk_integration/`
-   **CopilotKit Documentation**: `https://docs.copilotkit.ai/`

---

<!-- Tarefa pronta para iniciar a implementação. -->
