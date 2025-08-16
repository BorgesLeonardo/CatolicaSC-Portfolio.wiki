# 2. Especificação Técnica

Esta aplicação abordará uma estrutura geral monolítica, utilizando principalmente Node.js no backend, Quasar Framework (baseado em Vue.js) no frontend e PostgreSQL como banco de dados relacional. O Quasar foi escolhido por sua competência em criar interfaces responsivas voltadas para o desempenho e a experiência do usuário.  Em contrapartida, o Node.js proporciona uma estrutura leve e eficiente para administrar as normas de negócio e a interação com o banco de dados.

# 2.1. Requisitos de Software

A seção de Requisitos de Software apresenta os componentes funcionais e não funcionais do software. Esses requisitos são fundamentais para assegurar que o aplicativo satisfaça as demandas dos usuários.

## 2.1.1. Lista de Requisitos

### Requisitos Funcionais (RF):

> **Cadastro de usuários (RF01):** O sistema deve possibilitar que novos usuários efetuem seu registro fornecendo nome completo, endereço de e-mail válido e uma senha segura, validando os campos necessários.
>
> **Autenticação de usuários (RF02):** O sistema deve possibilitar o acesso de usuários através de e-mail e senha, gerando um token de autenticação (JWT) para utilização das funcionalidades limitadas.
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
> **Geração de QR Code para pagamento (RF10):** Ao confirmar um apoio, o sistema deve gerar um QR Code contendo os dados de pagamento para facilitar a transação via plataformas integradas.
>
> **Sistema de Comentários (RF11):** O sistema de comentários deverá possibilitar a participação de usuários autenticados nas campanhas, mostrando o conteúdo do comentário, a data e hora de publicação, além do nome do usuário. 
>

### Requisitos Não-Funcionais (RNF):

> **Interface responsiva (RNF01):** A aplicação deve adaptar-se automaticamente a diferentes tamanhos e resoluções de tela, garantindo usabilidade em desktops.
>
> **Segurança básica (RNF02):** As senhas dos usuários devem ser armazenadas de forma segura utilizando criptografia com bcrypt, e o sistema deve utilizar JWT para autenticação e controle de sessão.
>
> **Usabilidade (RNF03):** A interface do sistema deve ser intuitiva, com navegação fluida e acessível, proporcionando uma boa experiência mesmo para usuários sem experiência técnica.
>
> **Disponibilidade inicial (RNF04):** A aplicação será disponibilizada apenas em idioma português e acessível exclusivamente por navegadores web (sem versão mobile nativa).
>
> Integração com serviço de pagamento (RNF05): A aplicação deve utilizar uma API externa confiável (como Mercado Pago) para geração de QR Codes e simulação de pagamentos.
>
> **Armazenamento persistente (RNF06):** Todos os dados do sistema (usuários, campanhas e apoios) devem ser armazenados de forma segura e persistente em um banco de dados relacional PostgreSQL.
>
> **Documentação do código (RNF07):** O projeto deve conter documentação básica, incluindo comentários explicativos no código-fonte e um arquivo README com instruções de instalação e uso.
>

### 2.1.2. Representação dos Requisitos

Nesta seção, é abordada a representação dos Requisitos Funcionais (RFs) por meio de Diagramas de Casos de Uso (UML) para o **Sistema Crowdfunding**. Os diagramas apresentam as interações entre os atores (Visitante, Usuário Autenticado e Provedor de Pagamento) e as principais funcionalidades do sistema, organizadas em três cenários: acesso público, operações de usuário autenticado e apoio a campanhas.

---

### Diagrama de Caso de Uso – Acesso Público

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/acessopublico.png?raw=true" 
   alt="Figura 1: Casos de Uso para Visitante no Sistema Crowdfunding" width="600">
</p>
<p align="center"><em>Figura 1: Casos de Uso para Visitante no Sistema Crowdfunding</em></p>

Na **Figura 1** é apresentado o conjunto mínimo de funcionalidades disponíveis a qualquer usuário anônimo (Visitante) que acessa a Plataforma de Crowdfunding sem efetuar login. O foco está na descoberta de campanhas e no primeiro contato do usuário com o sistema, oferecendo caminhos para registro e autenticação.

* **Cadastrar usuário:** Exibe formulário de registro, validando nome, e-mail e senha; conclui com a criação de conta e envio de e-mail de confirmação.
* **Autenticar Usuário:** Permite login via e-mail e senha, gerando token JWT para sessões subsequentes.
* **Listar Campanhas:** Apresenta catálogo público de campanhas ativas com filtros de busca (categoria, meta, data). É o ponto de partida para a navegação de conteúdo.
* **Visualizar Campanha:** Mostra página detalhada da campanha selecionada (descrição, meta, valor arrecadado, criador). Está ligada à listagem por relação «include».

**Relações entre casos de uso**

* **«include» listar campanhas → Visualizar campanha:** o detalhamento de uma campanha só pode ser alcançado após a sua seleção na listagem pública.
* **Extensão futura:** Após Cadastrar usuário ou **Autenticar usuário**, o ator deixa de ser “Visitante” e passa a interagir como Usuário Autenticado, liberando os casos de uso retratados na Figura 2.

**Visão geral **

Neste diagrama evidencia que, mesmo sem autenticação, a plataforma já oferece valor ao público, permitindo a exploração das campanhas, enquanto incentiva o cadastro para liberar funcionalidades avançadas. Dessa forma, atende-se ao fluxo de prospecção de novos usuários e garante-se transparência sobre os projetos publicados, em conformidade com os requisitos funcionais RF01 a RF06.

---

### Diagrama de Caso de Uso – Usuário Autenticado

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/usuarioautenticado.png?raw=true"
   alt="Figura 2: Casos de Uso para Usuário Autenticado no Sistema Crowdfunding" width="600">
</p>
<p align="center"><em>Figura 2:  Casos de Uso para Usuário Autenticado no Sistema Crowdfunding</em></p>

Na **Figura 2** é apresentado o diagrama que evidencia as funcionalidades disponíveis a um usuário que já tenha realizado login na Plataforma de Crowdfunding. Os casos de uso concentram-se em três frentes: navegação geral, apoio a campanhas e interação via comentários, com integração de pagamento por QR Code junto ao provedor Mercado Pago. Abaixo, a descrição de cada função representada.

* **Listar campanhas:** apresenta a lista de campanhas ativas, com possibilidade de filtro e ordenação. A partir dessa listagem há relação «include» com Visualizar campanha (RF06), pois o detalhamento parte da lista.
* **Visualizar campanha:** exibe a página completa da campanha selecionada (título, descrição, valor arrecadado, meta, prazo, criador). É o ponto de partida para Apoiar campanha (RF07) e pode habilitar comentar campanha (RF10).
* **Apoiar campanha:** permite ao usuário efetuar uma contribuição financeira na campanha. Este caso inclui:
-  **Registrar apoio:** persistência da transação, vinculando usuário, campanha, valor e data.
-  **Gerar QR Code:** emissão do QR Code de pagamento para concluir a doação.
* **Comentar campanha:** possibilita inserir e consultar comentários públicos da campanha, incentivando a interação entre criadores e apoiadores.

**Relações entre casos de uso**
* **«include» Listar campanhas → Visualizar campanha:** o detalhamento depende da navegação pela lista (RF05 → RF06).
* **«include» Apoiar campanha → Registrar apoio:** toda contribuição registrada deve ser persistida com rastreabilidade (RF07 → RF08).
* **«include» Apoiar campanha → Gerar QR Code:** a etapa de pagamento por QR Code faz parte do fluxo principal (RF07 → RF09).
* **«extend» Visualizar campanha → Comentar campanha:** comentários ficam disponíveis como extensão do detalhamento (RF06 → RF10).

**Dependências externas**
* Gerar QR Code (RF09) integra-se ao ator externo Mercado Pago, que recebe a solicitação de geração do QR Code e retorna o código («Solicitar QR Code» / «Devolver QR Code»), sem que a plataforma armazene dados sensíveis de pagamento.

**Visão geral**

Com esse conjunto de casos de uso, a Figura 2 demonstra que, após autenticado, o usuário ganha controle total sobre o ciclo de vida de suas campanhas e mantém acesso irrestrito à descoberta, apoio e interação com campanhas da comunidade, atendendo integralmente aos requisitos funcionais identificados para a plataforma de crowdfunding simplificada.

---

### Diagrama de Caso de Uso – Apoio a Campanhas

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/apoiocampanha.png?raw=true" 
   alt="Figura 3: Caso de Uso para Apoio a Campanhas no Sistema Crowdfunding" width="600">
</p>
<p align="center"><em>Figura 3: Caso de Uso para Apoio à Campanhas e Pagamento na Plataforma Crowdfunding</em></p>

Na **Figura 3** é apresentado o fluxo completo que ocorre quando um **Usuário Autenticado** decide contribuir financeiramente para uma campanha publicada na **Plataforma de Crowdfunding**. O processo envolve tanto a gravação da intenção de apoio quanto a geração de um QR Code dinâmico via **Mercado Pago**, serviço externo que atua como gateway de pagamento.

* **Apoiar campanha:** Caso de uso principal. Recebe o valor que o usuário deseja contribuir, válida disponibilidade da campanha (prazo e status) e inicia as operações complementares de registro da transação e geração do meio de pagamento.
* **Registrar apoio:** Incluído em Apoiar campanha. Persiste a contribuição no banco de dados, vinculando usuário, campanha, valor e status (“pendente”, “pago”, “cancelado”). Atualiza o total arrecadado da campanha após confirmação.
* **Gerar QR Code:** Incluído em Apoiar campanha. Encapsula a integração com o **Mercado Pago**: envia requisição (Solicitar QR Code) contendo valor, descrição e identificadores internos; recebe a resposta (Devolver QR Code) e retorna o código ao usuário para que conclua o pagamento.

**Relações entre casos de uso**

* **«include» apoiar campanha → Registrar apoio:** o registro da doação é obrigatório para que o sistema acompanhe o progresso financeiro de cada campanha.
* **«include» apoiar campanha → Gerar QR Code:** a contribuição somente pode ser paga após a geração de um meio de pagamento válido.
* **Comunicação externa Gerar QR Code ↔ Mercado Pago:** a plataforma consome a API do provedor de pagamento para criar um QR Code e, posteriormente, receber notificações de status da transação.

**Visão geral**

O diagrama demonstra como a plataforma orquestra internamente a experiência de doação, garantindo rastreabilidade dos apoios e transparência nos valores arrecadados, enquanto delega o tratamento financeiro a um serviço especializado (Mercado Pago). Esse desenho atende de forma integrada aos requisitos funcionais RF07, RF08 e RF10, assegurando uma operação segura e auditável para criadores de campanhas e apoiadores.
Com esses três diagramas, temos uma visão completa dos Requisitos Funcionais do **Sistema Crowdfunding**, desde o acesso público até as operações mais específicas de criação e apoio a campanhas.


---

Com esses três diagramas, temos uma visão completa dos Requisitos Funcionais do **Sistema Crowdfunding**, desde o acesso público até as operações mais específicas de criação e apoio a campanhas.


# 2.2. Considerações de Design
>
Nesta seção, são exploradas as considerações técnicas e práticas que guiarão o desenvolvimento da aplicação web de crowdfunding simplificado. Serão abordados aspectos relacionados à arquitetura de software monolítica, usabilidade, experiência do usuário e design visual intuitivo e responsivo. O banco de dados será implementado utilizando PostgreSQL, com armazenamento persistente, e a aplicação contará com integração ao sistema de pagamento Mercado Pago para realizar transações seguras via QR Codes.
>
## 2.2.1. Visão Inicial da Arquitetura

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/arquitetura.png?raw=true" 
   alt="Figura 4: Visão Arquitetura Simples" width="600">
</p>
<p align="center"><em>Figura 4: Visão Arquitetura Simples</em></p>
 
A **Figura 4** apresenta uma visão simplificada da arquitetura proposta para o sistema de crowdfunding. Nesse modelo, os usuários interagem com a plataforma através de navegadores web, enviando requisições para acessar as funcionalidades disponíveis.
>
A aplicação será estruturada de forma monolítica, processando as requisições de maneira integrada e fornecendo respostas eficazes para as funcionalidades definidas. Para isso, o sistema será dividido em três camadas principais que colaboram entre si:

- **Camada de Interface Gráfica (Frontend):** responsável pela interação direta com os usuários, implementando uma interface visual moderna, intuitiva e responsiva utilizando o framework Quasar (Vue.js). Nesta camada serão aplicadas regras básicas de validação e apresentação das informações ao usuário final.

- **Camada de Serviço (Backend):** desenvolvida em Node.js com Express, esta camada realiza o processamento lógico das requisições, conecta a aplicação ao banco de dados PostgreSQL e integra serviços externos essenciais, como o sistema de pagamento Mercado Pago, para gerar QR Codes e gerenciar transações financeiras.

- **Camada de Acesso aos Dados (Persistência):** utiliza PostgreSQL para o armazenamento persistente das informações relacionadas a usuários, campanhas e contribuições financeiras, garantindo recuperação rápida e confiável dos dados necessários para a operação contínua da aplicação. A interação com o banco de dados será facilitada pelo uso do Prisma ORM.



## 2.2.2. Padrões de Arquitetura

- **RESTful APIs** 
- **Aplicação Monolítica**
- **Single Page Application (SPA)** 
- **Autenticação baseada em Token (JWT)** 
- **Separação de Responsabilidades (MVC)** 

## 2.2.3. Modelos C4

Os modelos C4[2] (Context, Containers, Components, Code) oferecem uma estrutura robusta para detalhar a arquitetura de um sistema em diferentes níveis de abstração.

---

### Contexto (Context) – Nível 1  

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/contexto.png?raw=true" 
   alt="Figura 5: Diagrama de Contexto da Plataforma de Crowdfunding Simplificada" width="600">
</p>
<p align="center"><em>Figura 5: Diagrama de Contexto da Plataforma de Crowdfunding Simplificada</em></p>

A **Figura 5** apresenta o diagrama de contexto da **Plataforma de Crowdfunding Simplificada**, destacando o ator principal e os sistemas externos que interagem com a plataforma.  
Os elementos identificados são:

- **Usuário** («person»): acessa via navegador para criar projetos e realizar doações.  
- **Plataforma de Crowdfunding Simplificada** («system»): permite criação de projetos, gerenciamento de doações e geração de QR Codes.  
- **PostgreSQL** («external_system»): banco relacional que armazena usuários, projetos e doações.  
- **Gateway de Pagamento** («external_system»): serviço externo para geração de QR Codes e processamento de transações.  
- **Serviço de Email** («external_system»): serviço externo de envio de confirmações de cadastro e pagamento.  
- **Data Warehouse** («external_system»): armazena dados históricos em esquema estrela para análises de BI.   

### Contêineres (Containers) – Nível 2  

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/conteineres.png?raw=true" 
   alt="Figura 6: Diagrama de Contêineres da Plataforma de Crowdfunding Simplificada" width="600">
</p>
<p align="center"><em>Figura 6: Diagrama de Contêineres da Plataforma de Crowdfunding Simplificada</em></p>

A **Figura 6** detalha a arquitetura em contêineres da plataforma, mostrando os componentes de infraestrutura e suas interações.  
Os contêineres destacados são:

- **Frontend Web** («container»): Vue.js + Quasar; interface responsiva para criação/visualização de projetos e início de doações.  
- **Serviço de ETL** («container»): Node.js; processos agendados de extração, transformação e carga de dados do PostgreSQL para o Data Warehouse.  
- **Serviço de Doações** («container»): Node.js + Express; CRUD de doações, geração de QR Codes e confirmação de pagamento.  
- **Serviço de Autenticação** («container»): Node.js + Express; gerencia cadastro, login e tokens JWT.  
- **Serviço de Projetos** («container»): Node.js + Express; CRUD de projetos e consulta de detalhes.  
- **Adaptador de Email** («container»): Node.js; envia emails de confirmação via SMTP/REST.  
- **Adaptador de Pagamento** («container»): Node.js; integra com o Gateway de Pagamento para geração e validação de QR Codes.  
- **PostgreSQL** («container»): banco relacional interno que armazena usuários, projetos e doações.  
- **Data Warehouse** («container»): PostgreSQL/OLAP; armazena dados históricos em esquema estrela para relatórios e dashboards de BI.  
- **Gateway de Pagamento** («external_container»): serviço externo de geração de QR Codes e processamento de transações.  
- **Serviço de Email** («external_container»): serviço externo de envio de notificações e confirmações por email.  
- **Analista de BI** («person»): consome relatórios e dashboards gerados a partir do Data Warehouse.  

---

### Componentes (Components) – Nível 3


**API Backend**

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/backendC4.png?raw=true" 
   alt="Figura 7: Diagrama de Componentes do API Backend" width="600">
</p>
<p align="center"><em>Figura 7: Diagrama de Componentes do API Backend</em></p>

O container **API Backend** é composto pelos seguintes componentes:

- **ControllerUsuario [Express Controller]**  
  - Gerencia login, cadastro e perfil de usuários.  
  - Invoca **AuthService** para geração/validação de JWT.  
  - Interage com **UserModel** para persistência de dados.

- **AuthMiddleware [Express Middleware]**  
  - Valida o JWT em rotas protegidas, garantindo que apenas usuários autenticados acessem recursos restritos.

- **ControllerProjeto [Express Controller]**  
  - Exponibiliza operações CRUD para campanhas.  
  - Aplica regras de negócio definidas em **ProjectService**.

- **ControllerDoacao [Express Controller]**  
  - Gerencia o fluxo de doação e confirmação de pagamento.  
  - Solicita geração de QR Code via **QRCodeService** e aplica regras de **DonationService**.

- **AuthService [Service]**  
  - Responsável pela geração e validação de tokens JWT.

- **UserModel [ORM Model]**  
  - Define o esquema de persistência de usuários no banco de dados.

- **ProjectService [Service]**  
  - Contém as regras de negócio para criação, leitura, atualização e exclusão de campanhas.

- **ProjectModel [ORM Model]**  
  - Define o esquema de persistência de campanhas.

- **DonationService [Service]**  
  - Contém as regras de negócio para processamento de doações.

- **DonationModel [ORM Model]**  
  - Define o esquema de persistência de doações.

- **QRCodeService [Service]**  
  - Geração de QR Codes para transações de doação.

---

**Frontend Web**

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/frontendC4.png?raw=true" 
   alt="Figura 8: Diagrama de Componentes do API Backend" width="600">
</p>

<p align="center"><em>Figura 8: Diagrama de Componentes do Frontend Web </em></p>
 
O container **Frontend Web** inclui os seguintes componentes:

- **LoginView [Vue Component]**  
  - Formulário de login e obtenção de token JWT (POST /auth/login).

- **DashboardView [Vue Component]**  
  - Painel do usuário com resumo de campanhas e doações (GET /users/{id}/dashboard).

- **CampaignListView [Vue Component]**  
  - Lista de campanhas ativas (GET /campaigns).

- **CampaignDetailView [Vue Component]**  
  - Detalhes de campanha e botão de apoio (GET /campaigns/{id}).

- **CreateCampaignForm [Vue Component]**  
  - Formulário de criação/edição de campanhas (POST/PUT /campaigns).

- **DonateForm [Vue Component]**  
  - Formulário de doação com geração de QR Code (POST /donations).

- **CommentSection [Vue Component]**  
  - Área de comentários vinculada a cada campanha (POST/GET /campaigns/{id}/comments).

- **ApiClient [Service]**  
  - Encapsula todas as chamadas REST ao API Backend.

---

**Data Warehouse**
<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/warehouse.png?raw=true" 
   alt="Figura 9: Diagrama de Componentes do API Backend" width="600">
</p>
<p align="center"><em>Figura 9: Diagrama de Componentes do Data Warehouse</em></p>

O container **Data Warehouse** é composto pelos seguintes componentes:

- **ETLJob [Batch Job]**  
  - Extrai dados do banco de produção e carrega as dimensões e fatos no DW.

- **DimUsers [Dimension Table]**  
  - Armazena atributos de usuários para análise histórica.

- **DimCampaigns [Dimension Table]**  
  - Armazena atributos de campanhas para análise histórica.

- **FactDonations [Fact Table]**  
  - Registra fatos de doações para relatórios e métricas.

- **ReportingService [Service]**  
  - API analítica que consulta dimensões e fatos e gera dashboards.

## 2.2.4. Modelagem Banco de Dados
>
Nesta seção, está o diagrama entidade-relacionamento que reflete a estrutura principal do nosso sistema de crowdfunding simplificado. Cada tabela foi projetada para garantir integridade referencial, rastreabilidade e facilidade de consulta:

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/diagramabancodados.png?raw=true" 
   alt="Figura 10: Diagrama de Contêineres da Plataforma de Crowdfunding Simplificada" width="600">
</p>
<p align="center"><em>Figura 10: Diagrama de Contêineres da Plataforma de Crowdfunding Simplificada</em></p>

- **users**: armazena informações dos usuários cadastrados, incluindo nome completo, e-mail e senha criptografada, além dos timestamps de criação e atualização.
- **categories**: lista as categorias pré-definidas (Artes, Tecnologia, Inovação etc.) para classificar cada campanha.
- **campaigns**: representa as campanhas/projetos criados pelos usuários. Cada campanha possui título, descrição, meta de valor, data de término, link de imagem e está associada a um usuário (criador) e a uma categoria.
- **contributions**: registra cada apoio financeiro realizado em uma campanha, vinculando usuário e campanha, armazenando valor, referência do provedor de pagamento, URL do QR Code, status do pagamento e data de criação.
- **comments**: reúne os comentários feitos pelos usuários em cada campanha, com conteúdo livre e timestamp.

Os relacionamentos estão definidos da seguinte forma:
- Um **usuário** pode criar várias **campaigns**.
- Cada **campaign** pertence a uma **category**.
- Usuários podem fazer várias **contributions** em diferentes **campaigns**.
- Usuários podem adicionar múltiplos **comments** em campanhas, registrando interações e feedback.

## 2.2.5. Modelagem do Banco de Dados (Schema Estrela)

Nesta seção apresentamos o esquema estrela do Data Warehouse, projetado para oferecer alta performance analítica e manter a integridade referencial das informações.

<p align="center">
  <img src="https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/diagramaWareHouse.png?raw=true" 
   alt="Figura 11: Diagrama de Contêineres da Plataforma de Crowdfunding Simplificada" width="600">
</p>
<p align="center"><em>Figura 11: Diagrama Estrela do Data Warehouse</em></p>

No centro do modelo está a tabela de fatos **fact_contributions**, que armazena cada contribuição financeira feita pelos usuários. Ela referencia as dimensões temporais, de usuário, de campanha e de categoria, além de registrar meios e status de pagamento e o valor de cada aporte.

Ao redor da tabela de fatos, temos quatro dimensões:

- **dimension_date**: oferece diferentes níveis de granularidade temporal (dia, mês, trimestre, ano, semana e dia da semana), permitindo análises de linhas do tempo e tendências.

- **dimension_user**: contém informações sobre os usuários cadastrados (identificador, nome, e-mail e data de registro), habilitando cortes analíticos por perfil de contribuinte.

- **dimension_category**: lista todas as categorias de campanhas (por exemplo “Tecnologia”, “Artes”, “Inovação”), facilitando a segmentação por tema.

- **dimension_campaign**: reúne metadados de cada projeto (identificador, criador, categoria, título, descrição, meta financeira, datas de início e fim e link de imagem), possibilitando análise de desempenho por campanha.

Esse modelo estrela garante que consultas a grandes volumes de dados — como total de contribuições por período, participação de usuários por categoria ou evolução de metas financeiras — sejam executadas com eficiência e clareza.  

# 2.3. Stack Tecnológica

## 2.3.1. Linguagens de Programação

> - **JavaScript:** Linguagem amplamente utilizada no desenvolvimento web, aplicada no backend com Node.js. Sua flexibilidade permite criar aplicações interativas, com foco na lógica de negócio e comunicação com o banco de dados.
>
> - **TypeScript:** Utilizado no frontend com Quasar (Vue 3), proporciona tipagem estática, melhorando a legibilidade e escalabilidade do código, além de oferecer maior segurança durante o desenvolvimento.
>
## 2.3.2. Frameworks e Bibliotecas

> - **Quasar Framework (Vue.js):** Framework baseado em Vue.js utilizado no desenvolvimento do frontend. Permite a criação de interfaces modernas, responsivas e com excelente performance, além de oferecer integração com diversos recursos como temas escuros, responsividade e animações.
>
> - **Node.js + Express:** Utilizados no backend para criação da API RESTful que gerencia usuários, campanhas e apoios. O Express facilita a estruturação das rotas e middleware.
>
> - **PostgreSQL:** Banco de dados relacional utilizado para armazenar de forma estruturada e persistente os dados da aplicação, como usuários, campanhas e doações.
>
> - **Prisma ORM:** Ferramenta de mapeamento objeto-relacional que facilita o acesso e manipulação do banco de dados PostgreSQL, reduzindo erros e acelerando o desenvolvimento backend.
>
> - **Bcrypt.js:** Biblioteca utilizada para criptografar as senhas dos usuários de forma segura antes de armazená-las no banco de dados.
>
> - **JWT (JSON Web Token):** Utilizado para autenticação e controle de sessão dos usuários, garantindo a segurança das operações privadas da plataforma.
>
> - **Mercado Pago SDK:** Biblioteca responsável pela integração com o sistema de pagamento, permitindo a geração de QR Codes para doações e simulações de pagamento.
>
> - **Axios:** Utilizado no frontend para comunicação HTTP entre o Quasar e o backend Node.js.
>
> - **Vue Router:** Biblioteca que permite a navegação entre páginas no frontend, com rotas protegidas para usuários autenticados.
>
## 2.3.3. Ferramentas de Desenvolvimento e Gestão de Projetos

> **Git:** Ferramenta de controle de versão utilizada para gerenciar o histórico de alterações do código-fonte e facilitar o trabalho colaborativo.
>
> **GitHub:** Plataforma utilizada para hospedagem do repositório do projeto, documentação (README.md), controle de atividades (Issues), automações (Actions) e versionamento.
>
> **ESLint + Prettier:** Ferramentas de análise e padronização de código para garantir um estilo limpo, legível e uniforme entre os desenvolvedores.
>
> **Postman:** Utilizado para testar manualmente as rotas da API, verificar retornos esperados e simular autenticações e requisições.
>
> **GitHub Projects:** Utilizado para gestão de tarefas, organização de entregas e acompanhamento das fases do projeto.

# 2.4. Considerações de Segurança

**Autenticação Segura:** Utilizar métodos de autenticação para garantir que o usuário tenha acesso seguro à sua conta. Isso inclui a verificação de sua identidade protegida por técnicas de autenticação. É utilizada a integração com a tecnologia JWT (JSON Web Token) e criptografia de senhas com Bcrypt para garantir a autenticação segura dos usuários.

**Pagamento Seguro:** Utilizar métodos de verificação para garantir que o usuário tenha acesso seguro à área de apoio financeiro aos projetos. Isso inclui a geração de QR Codes únicos vinculados à conta autenticada do usuário. É utilizada a integração com a tecnologia Mercado Pago para garantir um método de pagamento seguro e confiável.

## 2.5 Testes

Esta seção define o plano de testes para garantir que todos os requisitos funcionais e não-funcionais sejam atendidos, bem como para validar a estabilidade, usabilidade e segurança da aplicação.

### 2.5.1 Estratégia de Testes

- **Nível de testes**  
  - **Unitário**: validar funções e métodos isoladamente.  
  - **Integração**: verificar a comunicação entre Backend (API) e Banco de Dados; entre Backend e serviço de pagamento; entre Frontend e Backend.  
  - **Sistema**: testar o fluxo completo da aplicação em ambiente de homologação.  
  - **Aceitação**: testes orientados a requisitos (RF01–RF11) com cenários reais de uso.  
  - **End-to-End (E2E)**: simular jornadas de usuário no browser, validando UI, geração de QR Code e confirmação de doação.

- **Abordagem**  
  - Test Driven Development (TDD) para camadas críticas do Backend.  
  - Behavior Driven Development (BDD) para fluxos de negócio principais.  
  - Automação sempre que possível; testes manuais apenas para cenários de UI complexos.

### 2.5.2 Ferramentas

| Tipo                   | Ferramenta               | Descrição                                        |
|------------------------|--------------------------|--------------------------------------------------|
| Unitário (JS/TS)       | Jest + Supertest         | Cobertura de funções, validação de endpoints API |
| Integração             | Jest + Supertest         | Testes de rotas, middleware e acesso a banco     |
| E2E                    | Cypress                  | Automação de fluxos no frontend                  |
| Cobertura              | SonarCube                | Relatórios de qualidade e cobertura de código    |
| Relatórios de defeitos | GitHub Issues + Allure   | Gestão de bugs e dashboards de resultados        |

### 2.5.3 Ambiente de Testes

- **Staging**: container Docker com Node.js 18, Quasar CLI, PostgreSQL 14.  
- **Dados**: base de dados limpa com scripts de seed contendo:  
  - 5 usuários válidos  
  - 3 campanhas ativas  
  - 10 registros de apoio (doações)  
- **Configurações**: variáveis de ambiente iguais à produção, exceto API Keys de pagamento (modo sandbox).

### 2.5.4 Casos de Teste Principais

| ID    | Descrição                              | Pré-condição                         | Passos Principais                                                                                              | Resultado Esperado                                          | Critério de Aceitação            |
|-------|----------------------------------------|--------------------------------------|----------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|----------------------------------|
| TC01  | Cadastro de usuário válido             | Ninguém logado                       | 1. Acessar `/signup`<br>2. Preencher nome, e-mail e senha válidos<br>3. Enviar formulário                       | Retorno 201, `users.created=true` e e-mail de confirmação enviado | ✔ Email de confirmação enviado    |
| TC02  | Cadastro com e-mail inválido           | Ninguém logado                       | 1. Acessar `/signup`<br>2. Preencher e-mail `teste@x`<br>3. Enviar                                               | Retorno 400, mensagem “E-mail inválido”                    | ✔ Validação de formato de e-mail |
| TC03  | Login com credenciais corretas         | Usuário pré-cadastrado               | 1. Acessar `/login`<br>2. Informar e-mail e senha corretos<br>3. Enviar                                         | Retorno 200, token JWT no corpo                             | ✔ Token válido gerado             |
| TC04  | Criação de campanha                    | Usuário autenticado                  | 1. POST em `/campaigns` com título, descrição, meta, prazo e imagem<br>2. Verificar retorno                     | Retorno 201, `campaign.id` definido e status “active”       | ✔ Dados salvos no BD              |
| TC05  | Apoio a campanha via QR Code (fluxo)   | Usuário autenticado e campanha ativa | 1. Acessar detalhes da campanha<br>2. Clicar em “Apoiar”<br>3. Simular pagamento no sandbox                     | QR Code gerado, doação registrada em `donations`            | ✔ Registro no banco               |
| TC06  | Edição de campanha por autor           | Usuário criou campanha               | 1. Autenticar como autor<br>2. PATCH em `/campaigns/:id` alterando título                                       | Retorno 200, campo `title` atualizado                       | ✔ Atualização refletida no BD     |
| TC07  | Comentário em campanha                 | Usuário autenticado                  | 1. POST em `/campaigns/:id/comments` com texto válido                                                          | Retorno 201, `comment.id` definido e conteúdo persistido     | ✔ Comentário exibido na UI        |
| TC08  | Listagem de todas campanhas ativas     | Diversas campanhas criadas           | 1. GET em `/campaigns`                                                                                          | Retorno 200, lista com todas as campanhas ativas            | ✔ Array não vazio                 |

### 2.5.5 Critérios de Entrada e Saída

- **Entrada**  
  - Todo o código está mergido em `develop` e build passa em CI.  
  - Cobertura mínima de 80% no SonarCube.

- **Saída**  
  - Nenhum bug crítico ou major aberto.  
  - Relatório de cobertura e de defeitos gerado e aprovado pelo time.

### 2.5.6 Métricas e Relatórios

- **Cobertura de código**: objetivo ≥ 80% no SonarCube.  
- **Taxa de sucesso de testes E2E**: ≥ 90% em fluxo principal.  
- **Defeitos por severidade**:  
  - *Critical*: 0 abertos no momento de release.  
  - *Major*: ≤ 2 bloqueadores.  
  - *Minor*: ≤ 5 pendentes.  