# Sprint 1 - Testes e Refinamento da Arquitetura

Com a arquitetura de micro-agentes interativos definida no Sprint 0, o objetivo deste sprint é **solidificar e validar** essa fundação. O foco não é em novas funcionalidades, mas em garantir que a base seja robusta, confiável e pronta para as próximas camadas de complexidade (banco de dados e UI). Vamos adicionar testes automatizados e refinar a lógica interna dos agentes.

---

## 1. Backlog da Tarefa 📋

| ID     | Sub-tarefa                                                                                             | Status |
| :----- | :----------------------------------------------------------------------------------------------------- | :----- |
| S1-T01 | Configurar o ambiente de testes com `pytest` e `pytest-mock` no pacote `agent-py`.                     | [ ]    |
| S1-T02 | Escrever testes unitários para as ferramentas de cada agente.                                          | [ ]    |
| S1-T03 | Criar um teste de integração para o fluxo A2A, mockando as chamadas de LLM para isolar a lógica do fluxo. | [ ]    |
| S1-T04 | Criar um teste de API para o endpoint FastAPI usando `TestClient`.                                      | [ ]    |
| S1-T05 | Documentar o processo de execução dos testes (`make test`) no `README.md` do pacote `agent-py`.          | [ ]    |

---

## 2. Visão Geral da Solução 🚀

A solução se concentra em introduzir o `pytest` como framework de testes para o pacote `agent-py`. Serão criados **testes unitários** para a lógica de negócio isolada e **testes de integração** para validar os fluxos de comunicação. Crucialmente, usaremos o `TestClient` do FastAPI para testar a camada de API, garantindo que o middleware `ADKAgent` está funcionando corretamente e que os agentes estão acessíveis via HTTP.

---

## 3. Implementação Detalhada 🧱

-   **Estrutura de Código**:
    -   A pasta `packages/agent-py/tests/` conterá os arquivos de teste.
    -   `tests/test_tools.py`: Testes unitários para ferramentas individuais.
    -   `tests/test_flow.py`: Testes de integração para o `SequentialAgent`, mockando as respostas do LLM.
    -   `tests/test_api.py`: Testes para a API FastAPI, usando `TestClient` para enviar requisições HTTP aos endpoints dos agentes e validar as respostas.
-   **Fluxo de Execução (Teste de API)**:
    1.  O `TestClient` é instanciado com o `app` FastAPI.
    2.  Uma requisição `POST` é enviada para o endpoint (ex: `/orchestrator`).
    3.  O teste verifica se o status da resposta é `200 OK`.
    4.  O teste verifica se o corpo da resposta contém os eventos AG-UI esperados (ex: `text_chunk`).
-   **Novas Dependências**:
    -   `pytest`, `pytest-mock`, `pytest-asyncio`, `httpx` (usado pelo `TestClient`).

---

## 4. Problemas Encontrados e Correções 🔧

| Situação                                               | Causa Raiz                                                                    | Correção Aplicada                                                                                                                               |
| :----------------------------------------------------- | :---------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| Testes de integração são lentos e não-determinísticos. | Dependência de chamadas reais ao LLM.                                         | Utilizar `pytest-mock` para substituir as chamadas de LLM (`agent.run()`) por respostas fixas, garantindo testes rápidos e previsíveis.         |
| Testar a comunicação com o frontend.                   | A UI não está disponível no ambiente de teste do backend.                      | Simular o frontend fazendo requisições HTTP diretas aos endpoints da API com o `TestClient`, validando o contrato do protocolo AG-UI.             |

---

## 5. Boas Práticas Aplicadas ✅

-   **Pirâmide de Testes**: Foco em uma base sólida de testes unitários rápidos, complementados por testes de integração e de API mais abrangentes.
-   **Mocking**: Uso de `mocks` para isolar os componentes sob teste, evitando dependências de serviços externos (LLMs, APIs).
-   **Testes de Contrato**: Os testes de API validam o "contrato" entre o frontend e o backend, garantindo que a comunicação via protocolo AG-UI não quebre.

---

## 6. Checklist de Entrega 📦

-   [ ] O comando `make test` (ou `pytest`) executa com sucesso dentro do pacote `agent-py`.
-   [ ] Os testes de API validam com sucesso o endpoint do `aido_orchestrator`.
-   [ ] A cobertura de testes para a lógica de negócio principal é superior a 80%.

---

## 7. Próximos Passos 🔮

-   **Sprint 2 (Memória e Persistência):** Com a base testada, estaremos prontos para introduzir o banco de dados Postgres.

---

## 8. Referências 📚

-   **Referência Local ADK**: `@eng_contexto/5_projetos/adk_training/10_evaluation_testing/`
-   **FastAPI - Testing**: `https://fastapi.tiangolo.com/tutorial/testing/`
-   **Pytest Documentation**: `https://docs.pytest.org/`

---

<!-- Tarefa pronta para iniciar a implementação. -->
