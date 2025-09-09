# 2. Especificação Técnica

Esta aplicação seguirá uma **arquitetura monolítica**, usando **Node.js (Express)** no backend, **Quasar Framework (Vue 3)** no frontend e **PostgreSQL** como banco de dados relacional.  

- **Autenticação e gerenciamento de usuários com Clerk (Vue.js)**, integrando o estado de sessão no frontend e a validação de token no backend;
- **Banco de dados PostgreSQL em nuvem via Supabase**, mantendo acesso pelo Prisma ORM.

O **Quasar** foi escolhido por sua competência em criar interfaces responsivas voltadas para desempenho e UX. O **Node.js** oferece uma estrutura leve e eficiente para as regras de negócio e integração com o banco. O **Clerk** centraliza a autenticação/gestão de contas de usuário e o **Supabase** provê PostgreSQL gerenciado em nuvem.

---

# 2.1. Requisitos de Software

A seção de Requisitos de Software apresenta os componentes funcionais e não funcionais do software. Esses requisitos são fundamentais para assegurar que o aplicativo satisfaça as demandas dos usuários.

## 2.1.1. Lista de Requisitos

### Requisitos Funcionais (RF)

> **Cadastro de usuários (RF01):** O sistema deve permitir o registro de novos usuários por meio dos componentes de UI do **Clerk** (Vue), com validação de campos e criação da conta. Os dados essenciais do perfil devem ser integrados ao PostgreSQL (Supabase) quando necessários às regras de negócio.  
>
> **Autenticação de usuários (RF02):** O sistema deve permitir o acesso de usuários através do **Clerk** (e-mail/senha e demais métodos configurados), disponibilizando **token/JWT de sessão** para acesso às funcionalidades protegidas. O backend deve validar esse token em rotas privadas.  
>
> **Criação de projetos/campanhas (RF03):** Devem ser permitidos aos usuários autenticados a criação de novas campanhas, incluindo título, descrição, objetivo financeiro, prazo final e imagem ilustrativa.  
>
> **Edição e exclusão de projetos (RF04):** O sistema deve permitir que os autores editem ou excluam suas próprias campanhas, desde que ainda não tenham sido finalizadas.  
>
> **Listagem de campanhas (RF05):** O sistema deve exibir uma listagem com todas as campanhas ativas, apresentando informações resumidas como título, imagem, e percentual da meta atingida.  
>
> **Visualização de campanha (RF06):** O sistema deve exibir uma página de detalhes da campanha, contendo título, descrição completa, valor arrecadado, criador da campanha, prazo final e botão de apoio.  
>
> **Apoio a campanhas (RF07):** O sistema deve permitir que qualquer usuário autenticado realize contribuições financeiras para campanhas disponíveis.  
>
> **Registro de apoios (RF08):** Cada apoio realizado deve ser registrado no sistema, relacionando o usuário contribuinte, a campanha apoiada, o valor doado e a data da transação.  
>
> **Dashboard do usuário (RF09):** O sistema deve apresentar um painel exclusivo para cada usuário, com informações sobre campanhas criadas, valores arrecadados e apoios realizados.  
>
> **Checkout/Payment Link do Stripe (RF10):** Ao confirmar um apoio, o sistema deve criar/abrir um **Checkout/Payment Link do Stripe** para facilitar a transação.  
>
> **Sistema de Comentários (RF11):** O sistema de comentários deverá possibilitar a participação de usuários autenticados nas campanhas, mostrando o conteúdo do comentário, a data e hora de publicação, além do nome do usuário.

### Requisitos Não-Funcionais (RNF)

> **Interface responsiva (RNF01):** A aplicação deve adaptar-se automaticamente a diferentes tamanhos e resoluções de tela, garantindo usabilidade em desktops.  
>
> **Segurança de autenticação (RNF02):** A autenticação e o gerenciamento de contas devem ser realizados pelo **Clerk**. O backend deve validar **tokens/JWT do Clerk** em rotas privadas. **Senhas não serão armazenadas localmente**.  
>
> **Usabilidade (RNF03):** A interface do sistema deve ser intuitiva, com navegação fluida e acessível, proporcionando uma boa experiência mesmo para usuários sem experiência técnica.  
>
> **Disponibilidade inicial (RNF04):** A aplicação será disponibilizada apenas em idioma português e acessível exclusivamente por navegadores web (sem versão mobile nativa).  
>
> **Integração com serviço de pagamento (RNF05):** A aplicação deve utilizar uma API externa confiável (**Stripe**) para **Checkout/Payment Links** e simulação de pagamentos.  
>
> **Armazenamento persistente (RNF06):** Todos os dados do sistema devem ser armazenados de forma segura e persistente em um **PostgreSQL em nuvem via Supabase**.  
>
> **Documentação do código (RNF07):** O projeto deve conter documentação básica, incluindo comentários explicativos no código-fonte e um arquivo README com instruções de instalação e uso.

## 2.1.2. Representação dos Requisitos

Nesta seção, é abordada a representação dos Requisitos Funcionais (RFs) por meio de Diagramas de Casos de Uso (UML) para o **Sistema Crowdfunding**. Os diagramas apresentam as interações entre os atores (Visitante, Usuário Autenticado e Provedor de Pagamento) e as principais funcionalidades do sistema, organizadas em três cenários: acesso público, operações de usuário autenticado e apoio a campanhas.

---

### Diagrama de Caso de Uso – Acesso Público

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/AcessoPublico.png?raw=true" 
   alt="Figura 1: Casos de Uso para Visitante no Sistema Crowdfunding" width="600">
</p>
<p align="center"><em>Figura 1: Casos de Uso para Visitante no Sistema Crowdfunding</em></p>

Na **Figura 1** é apresentado o conjunto mínimo de funcionalidades disponíveis a qualquer usuário anônimo (Visitante) que acessa a Plataforma sem efetuar login. Agora, o **cadastro** e a **autenticação** são realizados pela **UI do Clerk** integrada ao frontend (Vue/Quasar).

- **Cadastrar usuário:** Exibe a interface de registro do **Clerk**, validando nome, e-mail e senha; conclui com a criação de conta e envio de e-mail de confirmação (quando configurado).
- **Autenticar Usuário:** Permite login via **Clerk**, gerando **token de sessão (JWT)** para as requisições autenticadas.
- **Listar Campanhas:** Apresenta catálogo público de campanhas ativas com filtros.
- **Visualizar Campanha:** Mostra a página detalhada da campanha selecionada.

**Relações entre casos de uso**

- **«include»** listar campanhas → Visualizar campanha.
- **Extensão futura:** Após Cadastrar/Autenticar no **Clerk**, o ator passa a interagir como Usuário Autenticado (Figura 2).

**Visão geral**

Mesmo sem autenticação, a plataforma oferece valor permitindo explorar campanhas e incentiva o cadastro para liberar funcionalidades avançadas, em conformidade com os RF01 a RF06.

---

### Diagrama de Caso de Uso – Usuário Autenticado

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/UsuarioAutenticado.png?raw=true" 
   alt="Figura 2: Casos de Uso para usuário autenticado no Sistema Crowdfunding" width="600">
</p>
<p align="center"><em>Figura 2: Casos de Uso para usuário autenticado no Sistema Crowdfunding</em></p>

Na **Figura 2** é apresentado o diagrama com as funcionalidades para quem já realizou login (sessão do **Clerk** válida). Os casos concentram-se em navegação, apoio a campanhas e comentários, mantendo a integração de pagamento **via Stripe Checkout/Payment Links**.

- **Listar campanhas** → «include» **Visualizar campanha** (RF05 → RF06).
- **Visualizar campanha**: ponto de partida para **Apoiar campanha** (RF07) e **Comentar campanha**.
- **Apoiar campanha** (RF07) inclui:
  - **Registrar apoio** (RF08).
  - **Iniciar Checkout/Payment Link (Stripe)** (RF10).
- **Comentar campanha**: comentários públicos (usuário autenticado via **Clerk**).

**Dependências externas**

- **Clerk** (autenticação e perfil do usuário).
- **Stripe** (Checkout/Payment Links).

**Visão geral**

Após autenticado pelo **Clerk**, o usuário controla o ciclo de vida de suas campanhas e interage com a comunidade, atendendo integralmente os requisitos funcionais.

---

### Diagrama de Caso de Uso – Apoio a Campanhas

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/ApoioCampanhas.png?raw=true" 
   alt="Figura 3: Caso de Uso do Apoio a Campanhas no Sistema Crowdfunding" width="600">
</p>
<p align="center"><em>Figura 3: Caso de Uso do Apoio a Campanhas no Sistema Crowdfunding</em></p>

Na **Figura 3** é apresentado o fluxo completo quando um **Usuário Autenticado** (sessão **Clerk** válida) decide contribuir financeiramente para uma campanha. A **persistência** é feita no **PostgreSQL (Supabase)**.

- **Apoiar campanha:** recebe o valor, valida prazo/status e inicia registro e **abertura do Checkout/Payment Link**.
- **Registrar apoio:** persiste contribuição (usuário, campanha, valor, status) no **Supabase/PostgreSQL**.
- **Iniciar Checkout/Payment Link:** integra **Stripe** para criar/abrir o link de pagamento (**Checkout/Payment Link**) e concluir o pagamento.

**Relações**

- **«include»** Apoiar campanha → Registrar apoio.
- **«include»** Apoiar campanha → Iniciar Checkout/Payment Link.

**Visão geral**

O sistema garante rastreabilidade dos apoios e transparência dos valores, delegando o pagamento ao provedor externo.

---

Com esses três diagramas, temos uma visão completa dos Requisitos Funcionais do **Sistema Crowdfunding**, desde o acesso público até as operações mais específicas de criação e apoio a campanhas.

---

# 2.2. Considerações de Design

Nesta seção, são exploradas as considerações técnicas e práticas que guiarão o desenvolvimento. O banco de dados será **PostgreSQL em nuvem (Supabase)** e a autenticação/gestão de contas será feita pelo **Clerk**.

## 2.2.1. Visão Inicial da Arquitetura

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Arquitetura.png?raw=true" 
   alt="Figura 4: Visão Arquitetura Simples" width="600">
</p>
<p align="center"><em>Figura 4: Visão Arquitetura Simples</em></p>

- **Camada de Interface Gráfica (Frontend):** SPA com **Quasar (Vue 3)** e **Clerk (Vue SDK)** para registro/login/conta e guards de rotas.
- **Camada de Serviço (Backend):** **Node.js + Express**, valida **token/JWT do Clerk** em rotas privadas, implementa regras de negócio, integra **Stripe** e acessa o banco via **Prisma**.
- **Camada de Acesso aos Dados (Persistência):** **PostgreSQL (Supabase)** para armazenamento persistente (usuários, campanhas, apoios, comentários) com integridade e performance.

## 2.2.2. Padrões de Arquitetura

- **RESTful APIs**
- **Aplicação Monolítica**
- **Single Page Application (SPA)**
- **Autenticação baseada em Token (JWT do Clerk)**
- **Separação de Responsabilidades (MVC)**

## 2.2.3. Modelos C4

**Contexto (Nível 1):** incluir **Clerk** como provedor de identidade (autenticação/conta) e **Supabase** como banco PostgreSQL gerenciado. 

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Contexto.png?raw=true" 
   alt="Figura 5: Diagrama de Contexto da Plataforma de Crowdfunding" width="600">
</p>
<p align="center"><em>Figura 5: Diagrama de Contexto da Plataforma de Crowdfunding</em></p>

 
**Contêineres (Nível 2):**

- **Frontend Web:** Quasar/Vue + Clerk (UI e sessão);
- **API Backend:** Express + Prisma, validação de token do Clerk;
- **PostgreSQL (Supabase):** persistência;
- **Gateway de Pagamento/Email:** serviços externos já previstos.

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Conteineres.png?raw=true" 
   alt="Figura 6: Diagrama de Contêineres da Plataforma de Crowdfunding Simplificada" width="600">
</p>
<p align="center"><em>Figura 6: Diagrama de Contêineres da Plataforma de Crowdfunding</em></p>

## 2.2.4. Modelagem Banco de Dados

> Com o uso do **Clerk**, senhas não são armazenadas localmente (apenas metadados do usuário). Pagamentos via **Stripe (Checkout / Payment Links)** 

> O modelo utiliza **enums** para estados de campanha e contribuições, além de **índices** para consultas críticas (por campanha, status e datas).

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/DB.png?raw=true" 
   alt="Figura 7: Diagrama do Banco de Dados da Plataforma de Crowdfunding" width="600">
</p>
<p align="center"><em>Figura 7: Diagrama do Banco de Dados da Plataforma de Crowdfunding</em></p>

* **users:**

  * `id` (PK — uuid), `clerk_user_id` (**único**), `email` (**único**), `name`, `image_url`
  * `role` (**enum** `user|admin`, *default:* `user`)
  * `created_at`, `updated_at` *(sugerir trigger para auto-update)*

* **categories:** categorias pré-definidas para classificar campanhas.

  * `id` (PK — uuid), `name` (**único**), `description`

* **campaigns:** metadados da campanha e integração com Stripe Payment Links.

  * `id` (PK — uuid), `creator_id` (FK → `users.id`), `category_id` (FK → `categories.id`)
  * `slug` (**único**), `title`, `description`, `goal` (numeric(12,2) > 0)
  * `status` (**enum** `draft|active|paused|completed|canceled`)
  * `start_date`, `end_date`, `image_url`
  * **Stripe:** `stripe_product_id`, `stripe_price_id`, `stripe_payment_link_url`
  * `created_at`, `updated_at`
  * **Índices comuns:** `(creator_id)`, `(category_id)`, `(slug)`, `(status)`

* **contributions:** registro de apoios e referência ao fluxo de pagamento no Stripe.

  * `id` (PK — uuid), `user_id` (FK → `users.id`), `campaign_id` (FK → `campaigns.id`)
  * `amount` (numeric(12,2) > 0), `currency` (char(3), *default:* `BRL`)
  * **Stripe:** `stripe_checkout_session_id`, `stripe_payment_intent_id`
  * `status` (**enum** `pending|paid|failed|refunded|canceled`)
  * `is_anonymous` (bool, *default:* `false`), `created_at`
  * **Índices comuns:** `(user_id)`, `(campaign_id)`, `(campaign_id, status)`, `(campaign_id, created_at)`, `(stripe_payment_intent_id)`, `(stripe_checkout_session_id)`

* **comments:** comentários vinculados às campanhas.

  * `id` (PK — uuid), `campaign_id` (FK → `campaigns.id`), `author_user_id` (FK → `users.id`)
  * `content`, `created_at`, `deleted_at` *(soft delete)*
  * **Índices comuns:** `(campaign_id)`, `(author_user_id)`, `(created_at)`

* **webhook\_events:** auditoria e idempotência de webhooks (Stripe).

  * `id` (PK — uuid), `provider` (*default:* `stripe`), `event_id` (**único**), `type`, `payload (jsonb)`
  * `contribution_id` (FK opcional), `received_at` (*default:* `now()`), `processed_at`, `signature_verified` (*default:* `true`)
  * **Índices comuns:** `(provider)`, `(type)`, `(processed_at)`

**Enums utilizadas**

* `campaign_status`: `draft | active | paused | completed | canceled`
* `contribution_status`: `pending | paid | failed | refunded | canceled`
* `user_role`: `user | admin`

**Relacionamentos**

* Um **usuário** pode criar várias **campanhas** (`campaigns.creator_id → users.id`);
* **Campanhas** pertencem a uma **categoria** (`campaigns.category_id → categories.id`);
* **Usuários** podem **contribuir** para várias **campanhas** (`contributions.user_id → users.id`; `contributions.campaign_id → campaigns.id`);
* **Usuários** podem **comentar** em várias **campanhas** (`comments.author_user_id → users.id`; `comments.campaign_id → campaigns.id`);
* **Webhook events** podem referenciar opcionalmente uma **contribution** (`webhook_events.contribution_id → contributions.id`).


---

# 2.3. Stack Tecnológica

## 2.3.1. Linguagens de Programação

- **JavaScript:** Backend com Node.js (regras e integrações).
- **TypeScript:** Frontend com Quasar (Vue 3), tipagem estática e escalabilidade.

## 2.3.2. Frameworks e Bibliotecas

- **Quasar Framework (Vue.js):** UI moderna e responsiva.
- **Clerk (Vue SDK):** Autenticação e gerenciamento de usuários no frontend (sign-in/sign-up/conta) e sessão.
- **Node.js + Express:** API RESTful para usuários/campanhas/apoios/comentários, com **validação de token do Clerk** nas rotas privadas.
- **PostgreSQL (Supabase):** Banco relacional gerenciado em nuvem.
- **Prisma ORM:** Acesso ao PostgreSQL (Supabase) com segurança e produtividade.
- **JWT (JSON Web Token):** Tokens emitidos/geridos pelo **Clerk** para autenticação e controle de sessão.
- **Stripe SDK/API:** Integração de pagamentos (**Checkout/Payment Links**).
- **Axios:** Comunicação HTTP entre Quasar e backend.
- **Vue Router:** Navegação e rotas protegidas para usuários autenticados.

## 2.3.3. Ferramentas de Desenvolvimento e Gestão de Projetos

**Git**, **GitHub** (Issues/Actions/Projects), **ESLint + Prettier**, **Postman**, **GitHub Projects** (gestão de tarefas), **SonarQube** (qualidade/cobertura).

---

# 2.4. Considerações de Segurança

**Autenticação Segura:** Realizada pelo **Clerk** (Vue/SDK). O backend **não armazena senhas** e **valida o token/JWT do Clerk** em todas as rotas privadas, garantindo acesso seguro às funcionalidades.  
**Pagamento Seguro:** Integração com **Stripe** para **Checkout/Payment Links** e conclusão das doações; dados sensíveis de pagamento permanecem no provedor.  
**Persistência em Nuvem:** **Supabase (PostgreSQL)** com conexão segura e políticas de acesso adequadas; apenas dados mínimos de perfil são sincronizados/localizados para relacionamentos internos.

---

## 2.5. Testes

Esta seção define o plano de testes para garantir que todos os requisitos funcionais e não-funcionais sejam atendidos, bem como para validar a estabilidade, usabilidade e segurança da aplicação.

### 2.5.1. Estratégia de Testes

- **Nível de testes**
  - **Unitário**: validar funções e métodos isoladamente.
  - **Integração**: verificar a comunicação entre Backend (API) e **Supabase/PostgreSQL**; entre Backend e **Clerk** (validação de token); **entre Backend e Stripe (Checkout/Payment Links)**; entre Frontend e Backend.
  - **Sistema**: testar o fluxo completo da aplicação em ambiente de homologação.
  - **Aceitação**: testes orientados a requisitos (RF01–RF11) com cenários reais de uso.

- **Abordagem**
  - TDD para camadas críticas do Backend (incluindo middleware de validação do token do **Clerk**).
  - BDD para fluxos de negócio principais.

### 2.5.2. Ferramentas

| Tipo                | Ferramenta        | Descrição                                           |
|---------------------|-------------------|-----------------------------------------------------|
| Unitário (JS/TS)    | Jest + Supertest  | Cobertura de funções, validação de endpoints API    |
| Integração          | Jest + Supertest  | Testes de rotas, middleware e acesso a banco        |
| Cobertura           | SonarQube         | Relatórios de qualidade e cobertura de código       |
| Relatórios de defeitos | GitHub Issues + Allure | Gestão de bugs e dashboards de resultados     |

### 2.5.5. Critérios de Entrada e Saída

- **Entrada**
  - Todo o código está mergido em `develop` e build passa em CI.
  - Cobertura mínima de 80% no SonarQube.

- **Saída**
  - Nenhum bug crítico ou major aberto.
  - Relatório de cobertura e de defeitos gerado e aprovado pelo time.

### 2.5.6. Métricas e Relatórios

- **Cobertura de código**: objetivo ≥ 80% no SonarQube.
- **Taxa de sucesso de testes E2E**: ≥ 90% em fluxo principal.
- **Defeitos por severidade**:
  - _Critical_: 0 abertos no momento de release.
  - _Major_: ≤ 2 bloqueadores.
  - _Minor_: ≤ 5 pendentes.
