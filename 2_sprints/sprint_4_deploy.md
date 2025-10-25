# Sprint 4 - Deploy do Monorepo com Docker e Google Cloud Run

Com os pacotes `agent-py` e `ui` funcionais e integrados, o objetivo deste sprint é preparar o AIDO para produção. Vamos containerizar o serviço de backend e criar um processo de deploy para a nuvem usando os serviços gerenciados e escaláveis do Google Cloud Run.

---

## 1. Backlog da Tarefa 📋

| ID     | Sub-tarefa                                                                                                                     | Status |
| :----- | :----------------------------------------------------------------------------------------------------------------------------- | :----- |
| S4-T01 | Criar um `Dockerfile` multi-stage na raiz do pacote `agent-py`.                                                                | [ ]    |
| S4-T02 | Configurar o Turborepo para otimizar o build da imagem Docker.                                                                 | [ ]    |
| S4-T03 | Criar scripts IaC (Terraform/gcloud) para provisionar a infraestrutura no GCP: Cloud Run, Cloud SQL, Secret Manager.           | [ ]    |
| S4-T04 | Configurar o `Secret Manager` no GCP para armazenar senhas de banco de dados e chaves de API.                                | [ ]    |
| S4-T05 | Fazer o deploy do serviço `agent-py` no Cloud Run, injetando os segredos como variáveis de ambiente.                           | [ ]    |
| S4-T06 | Fazer o deploy do frontend (`ui`) em um serviço de hospedagem estática (ex: Vercel, Netlify, ou GCS+CDN).                     | [ ]    |
| S4-T07 | Configurar a variável de ambiente no frontend (`NEXT_PUBLIC_COPILOT_RUNTIME_URL`) para apontar para a URL do Cloud Run.      | [ ]    |

---

## 2. Visão Geral da Solução 🚀

A solução de deploy será baseada em containers Docker e no Google Cloud Platform (GCP). O backend Python (`agent-py`) será empacotado em uma imagem Docker e hospedado no **Cloud Run**. A infraestrutura (Cloud SQL, Secret Manager) será provisionada usando **Infraestrutura como Código (IaC)**. O frontend React (`ui`) será hospedado em um serviço otimizado para sites estáticos (como Vercel), e sua variável de ambiente `NEXT_PUBLIC_COPILOT_RUNTIME_URL` será configurada para apontar para a URL pública do nosso serviço no Cloud Run.

---

## 3. Implementação Detalhada 🧱

-   **Estrutura de Código**:
    -   `packages/agent-py/Dockerfile`: Definirá os passos para construir a imagem do backend.
    -   `infra/`: Nova pasta na raiz para os scripts IaC (ex: `main.tf` para Terraform).
-   **Fluxo de Deploy**:
    1.  Executar `terraform apply` para provisionar a infraestrutura.
    2.  O pipeline de CI/CD (ex: GitHub Actions) é acionado.
    3.  O CI constrói a imagem Docker do `agent-py` e a envia para o Google Artifact Registry.
    4.  O CI aciona um novo deploy no Cloud Run com a nova imagem.
    5.  O CI faz o build do `ui` e o deploy para a Vercel, configurando a variável de ambiente com a URL do backend.
-   **Novas Dependências**:
    -   `Docker`, `Terraform` (ferramentas de CI/CD).

---

## 4. Problemas Encontrados e Correções 🔧

| Situação                                      | Causa Raiz                                                                                             | Correção Aplicada                                                                                                                                                                                           |
| :-------------------------------------------- | :----------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Credenciais e segredos expostos no container.  | Copiar o arquivo `.env` ou "hard-codificar" segredos no `Dockerfile`.                                  | **NUNCA** incluir segredos na imagem Docker. Carregar os segredos no container em tempo de execução a partir do **Google Secret Manager**, injetando-os como variáveis de ambiente no serviço do Cloud Run. |
| Frontend não consegue se conectar ao backend.   | A `runtimeUrl` do CopilotKit no frontend aponta para `localhost` em produção.                          | Criar uma variável de ambiente no serviço de hospedagem do frontend (ex: `NEXT_PUBLIC_COPILOT_RUNTIME_URL` na Vercel) e configurá-la com a URL pública do serviço do Cloud Run. |

---

## 5. Boas Práticas Aplicadas ✅

-   **Infraestrutura como Código (IaC)**: Provisionar a infraestrutura de nuvem de forma declarativa e versionada.
-   **Builds Otimizados**: Uso do `Turborepo` e Docker multi-stage para builds rápidos e imagens enxutas.
-   **Gerenciamento de Segredos**: Uso do Google Secret Manager para armazenar e injetar segredos de forma segura.
-   **CI/CD**: Automação completa do processo de build, teste e deploy.

---

## 6. Checklist de Entrega 📦

-   [ ] O serviço `agent-py` está em execução no Cloud Run e acessível via URL segura.
-   [ ] A UI está acessível publicamente e se comunica com sucesso com o backend no Cloud Run.
-   [ ] As credenciais do banco de dados e as chaves de API estão sendo carregadas a partir do Secret Manager.
-   [ ] O sistema completo funciona no ambiente de nuvem do início ao fim.

---

## 7. Próximos Passos 🔮

-   **Pós-Sprint 4:** Configurar um pipeline de CI/CD (GitHub Actions ou Cloud Build) para automatizar o processo de build e deploy a cada novo commit no repositório.
-   **Monitoramento e Observabilidade:** Configurar o Cloud Monitoring para criar dashboards e alertas sobre a saúde e o desempenho do serviço `agent-py`.

---

## 8. Referências 📚

-   **Referência Local ADK**: `@eng_contexto/5_projetos/adk_training/23_production_deployment/`
-   **Google Cloud Run Docs**: `https://cloud.google.com/run/docs`
-   **Terraform GCP Provider**: `https://registry.terraform.io/providers/hashicorp/google/latest/docs`

---

<!-- Tarefa pronta para iniciar a implementação. -->
