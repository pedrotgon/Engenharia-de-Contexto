# Sprint 2 - Memória e Persistência com Postgres

Com a arquitetura de monorepo validada no Sprint 1, o objetivo deste sprint é dar "memória de longo prazo" ao AIDO. Vamos integrar o pacote `agent-py` com um banco de dados PostgreSQL para persistir o estado das sessões e os artefatos gerados, que serão então expostos à UI através do protocolo AG-UI.

---

## 1. Backlog da Tarefa 📋

| ID     | Sub-tarefa                                                                                                             | Status |
| :----- | :--------------------------------------------------------------------------------------------------------------------- | :----- |
| S2-T01 | Adicionar as dependências (`psycopg2-binary`, `SQLAlchemy`) ao `pyproject.toml` do `agent-py`.                         | [ ]    |
| S2-T02 | Criar os módulos `db.py` e `models.py` para gerenciar a conexão e o esquema do banco de dados.                         | [ ]    |
| S2-T03 | Implementar uma `DatabaseSessionService` customizada do ADK que use a sessão do SQLAlchemy.                            | [ ]    |
| S2-T04 | Configurar o middleware `ADKAgent` para usar a nova `DatabaseSessionService` em vez da padrão (em memória).           | [ ]    |
| S2-T05 | Criar testes de integração que usem um banco de dados de teste para validar a persistência e recuperação de estado.      | [ ]    |

---

## 2. Visão Geral da Solução 🚀

A solução envolve a substituição do `InMemorySessionService` padrão do ADK por uma implementação persistente que utiliza PostgreSQL via `SQLAlchemy`. O ponto crucial da integração é na instanciação do middleware `ADKAgent`, onde forneceremos nossa `DatabaseSessionService` customizada. Isso garante que todo o estado gerenciado pelo agente (e, por consequência, exposto à UI pelo protocolo AG-UI) seja automaticamente lido e escrito no banco de dados, criando uma memória persistente para as sessões dos usuários.

---

## 3. Implementação Detalhada 🧱

-   **Estrutura de Código**:
    -   `packages/agent-py/src/shared/db.py`: Conterá a `engine` do SQLAlchemy e a lógica de sessão.
    -   `packages/agent-py/src/shared/models.py`: Definirá as tabelas (`Session`, `Event`, etc.) como classes SQLAlchemy.
    -   `packages/agent-py/src/services/database_session_service.py`: Conterá a implementação da `SessionService`.
-   **Fluxo de Execução**:
    1.  No `main.py`, a `DatabaseSessionService` é instanciada.
    2.  Ao criar o wrapper `ADKAgent`, passamos o serviço de sessão: `chat_agent = ADKAgent(adk_agent=sample_agent, session_service=my_db_session_service)`.
    3.  Agora, quando o CopilotKit no frontend solicita uma execução, o `ADKAgent` usa o serviço de banco de dados para carregar/salvar o estado da sessão, em vez de usar a memória.
-   **Novas Dependências**:
    -   `sqlalchemy`, `psycopg2-binary`, `alembic`.

---

## 4. Problemas Encontrados e Correções 🔧

| Situação                                         | Causa Raiz                                                                 | Correção Aplicada                                                                                                                                    |
| :----------------------------------------------- | :------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| Vazamento de conexões com o banco de dados.      | Sessões do SQLAlchemy não são fechadas corretamente.                        | Implementar um `context manager` (ex: `with session_scope() as session: ...`) que garante que `session.close()` seja chamado mesmo em caso de erros. |
| Dificuldade em atualizar o esquema do banco (schema). | Alterações manuais no banco de dados são propensas a erros.                | Adotar a ferramenta `Alembic` para gerenciar "migrações" do banco de dados, permitindo que as alterações no esquema sejam versionadas e aplicadas de forma programática. |

---

## 5. Boas Práticas Aplicadas ✅

-   **ORM (Object-Relational Mapping)**: Uso do `SQLAlchemy` para mapear objetos Python a tabelas do banco de dados.
-   **Migrations**: Adoção do `Alembic` para um gerenciamento de schema de banco de dados versionado e automatizado.
-   **Injeção de Dependência**: A `DatabaseSessionService` é "injetada" no `ADKAgent`, desacoplando o middleware da implementação específica de persistência.

---

## 6. Checklist de Entrega 📦

-   [ ] O pacote `agent-py` consegue se conectar a um banco de dados Postgres.
-   [ ] O estado de uma sessão persiste no banco de dados entre reinicializações do servidor.
-   [ ] A UI consegue recuperar e continuar uma sessão anterior ao recarregar a página.

---

## 7. Próximos Passos 🔮

-   **Sprint 3 (Interface Interativa com AG-UI):** Com os dados persistidos, o pacote `ui` poderá listar as sessões anteriores e implementar os fluxos de interação humana de forma mais robusta.

---

## 8. Referências 📚

-   **Referência Local ADK**: `@eng_contexto/5_projetos/adk_training/08_state_memory/`
-   **SQLAlchemy ORM**: `https://docs.sqlalchemy.org/en/20/orm/`
-   **Alembic Tutorial**: `https://alembic.sqlalchemy.org/en/latest/tutorial.html`

---

<!-- Tarefa pronta para iniciar a implementação. -->
