# 3. Especificação Técnica

Esta aplicação seguirá uma arquitetura monolítica, usando Node.js (Express) no backend, Quasar Framework (Vue 3) no frontend e PostgreSQL como banco de dados relacional.

* **Autenticação e gerenciamento de usuários** com Clerk (Vue.js), integrando o estado de sessão no frontend e a validação de token no backend;
* **Banco de dados PostgreSQL**, mantendo acesso pelo Prisma ORM.

O Quasar foi escolhido por sua competência em criar interfaces responsivas voltadas para desempenho e UX. O Node.js oferece uma estrutura leve e eficiente para as regras de negócio e integração com o banco. O Clerk centraliza a autenticação/gestão de contas de usuário e o PostgreSQL como banco de dados relacional.

---

# 3.1. Requisitos de Software

A seção de Requisitos de Software apresenta os componentes funcionais e não funcionais do software. Esses requisitos são fundamentais para assegurar que o aplicativo satisfaça as demandas dos usuários.

## 3.1.1. Lista de Requisitos

# Requisitos do Tema Proposto

A seção de Requisitos de Software apresenta os componentes funcionais e não funcionais do software. Esses requisitos são fundamentais para assegurar que o aplicativo satisfaça as demandas dos usuários.

### Requisitos Funcionais (RF)

| Código | Prioridade | Requisito Funcional |
|--------|------------|-------------------|
| RF01 | Must | Cadastro de usuários: O sistema deve permitir registro via interface Clerk com validação de campos e integração automática com PostgreSQL para dados de perfil essenciais. |
| RF02 | Must | Autenticação segura: Sistema de login via Clerk com geração de JWT para sessões e validação de token no backend para rotas protegidas. |
| RF03 | Must | Criação de campanhas: Usuários autenticados podem criar campanhas com título, descrição, meta financeira, prazo, categoria e imagem ilustrativa. |
| RF04 | Should | Gerenciamento de campanhas: Criadores podem editar ou excluir suas campanhas ativas, com controle de permissões baseado em propriedade. |
| RF05 | Must | Listagem pública: Exibição de todas as campanhas ativas com informações resumidas, filtros por categoria e busca textual. |
| RF06 | Must | Visualização detalhada: Página completa da campanha com descrição, progresso, criador, prazo e botão de apoio. |
| RF07 | Must | Sistema de apoio: Usuários autenticados podem realizar contribuições financeiras com valores personalizados. |
| RF08 | Must | Registro de contribuições: Persistência de todos os apoios relacionando usuário, campanha, valor e status da transação. |
| RF09 | Could | Dashboard pessoal: Painel individual com campanhas criadas, valores arrecadados e histórico de apoios realizados. |
| RF10 | Could | Checkout Stripe: Integração com Stripe Checkout para processamento seguro de pagamentos. |
| RF11 | Could | Sistema de comentários: Comentários públicos em campanhas para usuários autenticados com moderação básica. |
| RF12 | Could | Categorização: Sistema de categorias para organização e filtragem de campanhas. |

### Requisitos Não-Funcionais (RNF)

| Código | Prioridade | Requisito Não-Funcional |
|--------|------------|------------------------|
| RNF01 | Must | Responsividade: Interface adaptável para desktops, tablets e smartphones com breakpoints otimizados. |
| RNF02 | Must | Segurança: Autenticação via Clerk, validação de JWT no backend, sanitização de inputs e proteção contra ataques comuns. |
| RNF03 | Must | Usabilidade: Interface intuitiva com navegação fluida, feedback visual e acessibilidade básica (WCAG 2.1 AA). |
| RNF04 | Must | Performance: Carregamento inicial < 2s, lazy loading de imagens, otimização de bundle e cache adequado. |
| RNF05 | Should | Escalabilidade: Arquitetura preparada para crescimento com índices de banco otimizados e estrutura modular. |
| RNF06 | Should | Disponibilidade: Uptime de 99.5% com monitoramento ativo e recuperação automática de falhas. |
| RNF07 | Must | Compatibilidade: Suporte aos navegadores modernos (Chrome, Firefox, Safari, Edge) nas últimas 2 versões. |

## Representação dos Requisitos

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

Na **Figura 3** é apresentado o fluxo completo quando um **Usuário Autenticado** (sessão **Clerk** válida) decide contribuir financeiramente para uma campanha. A **persistência** é feita no **PostgreSQL**.

- **Apoiar campanha:** recebe o valor, valida prazo/status e inicia registro e **abertura do Checkout/Payment Link**.
- **Registrar apoio:** persiste contribuição (usuário, campanha, valor, status) no **PostgreSQL**.
- **Iniciar Checkout/Payment Link:** integra **Stripe** para criar/abrir o link de pagamento (**Checkout/Payment Link**) e concluir o pagamento.

**Relações**

- **«include»** Apoiar campanha → Registrar apoio.
- **«include»** Apoiar campanha → Iniciar Checkout/Payment Link.

**Visão geral**

O sistema garante rastreabilidade dos apoios e transparência dos valores, delegando o pagamento ao provedor externo.

---

Com esses três diagramas, temos uma visão completa dos Requisitos Funcionais do **Sistema Crowdfunding**, desde o acesso público até as operações mais específicas de criação e apoio a campanhas.

---

# 3.2. Considerações de Design

Nesta seção, são exploradas as considerações técnicas e práticas que guiarão o desenvolvimento. O banco de dados será **PostgreSQL** e a autenticação/gestão de contas será feita pelo **Clerk**.

## 3.2.1. Visão Inicial da Arquitetura

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Arquitetura.png?raw=true" 
   alt="Figura 4: Visão Arquitetura Simples" width="600">
</p>
<p align="center"><em>Figura 4: Visão Arquitetura Simples</em></p>

- **Camada de Interface Gráfica (Frontend):** SPA com **Quasar (Vue 3)** e **Clerk (Vue SDK)** para registro/login/conta e guards de rotas.
- **Camada de Serviço (Backend):** **Node.js + Express**, valida **token/JWT do Clerk** em rotas privadas, implementa regras de negócio, integra **Stripe** e acessa o banco via **Prisma**.
- **Camada de Acesso aos Dados (Persistência):** **PostgreSQL** para armazenamento persistente (usuários, campanhas, apoios, comentários) com integridade e performance.

## 3.2.2. Padrões de Arquitetura

- **RESTful APIs**
- **Aplicação Monolítica**
- **Single Page Application (SPA)**
- **Autenticação baseada em Token (JWT do Clerk)**
- **Separação de Responsabilidades (MVC)**

## 3.2.3. Modelos C4

**Contexto (Nível 1):** incluir **Clerk** como provedor de identidade (autenticação/conta) e **Supabase** como banco PostgreSQL gerenciado. 

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Contexto.png?raw=true" 
   alt="Figura 5: Diagrama de Contexto da Plataforma de Crowdfunding" width="600">
</p>
<p align="center"><em>Figura 5: Diagrama de Contexto da Plataforma de Crowdfunding</em></p>

 
**Contêineres (Nível 2):**

- **Frontend Web:** Quasar/Vue + Clerk (UI e sessão);
- **API Backend:** Express + Prisma, validação de token do Clerk;
- **PostgreSQL:** persistência;
- **Gateway de Pagamento/Email:** serviços externos já previstos.

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Conteineres.png?raw=true" 
   alt="Figura 6: Diagrama de Contêineres da Plataforma de Crowdfunding Simplificada" width="600">
</p>
<p align="center"><em>Figura 6: Diagrama de Contêineres da Plataforma de Crowdfunding</em></p>

---

# 3.3. Stack Tecnológica

## 3.3.1. Linguagens de Programação

- **JavaScript:** Backend com Node.js (regras e integrações).
- **TypeScript:** Frontend com Quasar (Vue 3), tipagem estática e escalabilidade.

## 3.3.2. Frameworks e Bibliotecas

- **Quasar Framework (Vue.js):** UI moderna e responsiva.
- **Clerk (Vue SDK):** Autenticação e gerenciamento de usuários no frontend (sign-in/sign-up/conta) e sessão.
- **Node.js + Express:** API RESTful para usuários/campanhas/apoios/comentários, com **validação de token do Clerk** nas rotas privadas.
- **PostgreSQL:** Banco relacional gerenciado em nuvem.
- **Prisma ORM:** Acesso ao PostgreSQL (Supabase) com segurança e produtividade.
- **JWT (JSON Web Token):** Tokens emitidos/geridos pelo **Clerk** para autenticação e controle de sessão.
- **Stripe SDK/API:** Integração de pagamentos (**Checkout/Payment Links**).
- **Axios:** Comunicação HTTP entre Quasar e backend.
- **Vue Router:** Navegação e rotas protegidas para usuários autenticados.

## 3.3.3. Ferramentas de Desenvolvimento e Gestão de Projetos

**Git**, **GitHub** (Issues/Actions/Projects), **ESLint + Prettier**, **Postman**, **GitHub Projects** (gestão de tarefas), **SonarQube** (qualidade/cobertura).

---

# 3.4. Considerações de Segurança

**Autenticação Segura:** Realizada pelo **Clerk** (Vue/SDK). O backend **não armazena senhas** e **valida o token/JWT do Clerk** em todas as rotas privadas, garantindo acesso seguro às funcionalidades.  
**Pagamento Seguro:** Integração com **Stripe** para **Checkout/Payment Links** e conclusão das doações; dados sensíveis de pagamento permanecem no provedor.  
**Persistência em Nuvem:** **PostgreSQL** com conexão segura e políticas de acesso adequadas; apenas dados mínimos de perfil são sincronizados/localizados para relacionamentos internos.

---

## 3.5. Testes

Esta seção define o plano de testes para garantir que todos os requisitos funcionais e não-funcionais sejam atendidos, bem como para validar a estabilidade, usabilidade e segurança da aplicação.

### 3.5.1. Estratégia de Testes

- **Nível de testes**
  - **Unitário**: validar funções e métodos isoladamente.
  - **Integração**: verificar a comunicação entre Backend (API) e **PostgreSQL**; entre Backend e **Clerk** (validação de token); **entre Backend e Stripe (Checkout/Payment Links)**; entre Frontend e Backend.
  - **Sistema**: testar o fluxo completo da aplicação em ambiente de homologação.
  - **Aceitação**: testes orientados a requisitos (RF01–RF11) com cenários reais de uso.

### 3.5.2. Ferramentas

| Tipo                | Ferramenta        | Descrição                                           |
|---------------------|-------------------|-----------------------------------------------------|
| Unitário (JS/TS)    | Jest + Supertest  | Cobertura de funções, validação de endpoints API    |
| Integração          | Jest + Supertest  | Testes de rotas, middleware e acesso a banco        |
| Cobertura           | SonarQube         | Relatórios de qualidade e cobertura de código       |
| Relatórios de defeitos | GitHub Issues + Allure | Gestão de bugs e dashboards de resultados     |

### 3.5.3. Critérios de Entrada e Saída

- **Entrada**
  - Todo o código está mergido em `develop` e build passa em CI.
  - Cobertura mínima de 80% no SonarQube.

- **Saída**
  - Nenhum bug crítico ou major aberto.
  - Relatório de cobertura e de defeitos gerado e aprovado pelo time.

### 3.5.4. Métricas e Relatórios

- **Cobertura de código**: objetivo ≥ 80% no SonarQube.
- **Taxa de sucesso de testes E2E**: ≥ 90% em fluxo principal.
- **Defeitos por severidade**:
  - _Critical_: 0 abertos no momento de release.
  - _Major_: ≤ 2 bloqueadores.
  - _Minor_: ≤ 5 pendentes.
