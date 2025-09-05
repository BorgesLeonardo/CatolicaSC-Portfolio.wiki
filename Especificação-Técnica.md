<html>
<body>
<!--StartFragment--><html><head></head><body><h1>2. Especificação Técnica</h1>
<p>Esta aplicação seguirá uma <strong>arquitetura monolítica</strong>, usando <strong>Node.js (Express)</strong> no backend, <strong>Quasar Framework (Vue 3)</strong> no frontend e <strong>PostgreSQL</strong> como banco de dados relacional.<br>
<strong>Mudanças solicitadas</strong>:</p>
<ul>
<li>
<p><strong>Autenticação e gerenciamento de usuários com Clerk (Vue.js)</strong>, integrando o estado de sessão no frontend e a validação de token no backend;</p>
</li>
<li>
<p><strong>Banco de dados PostgreSQL em nuvem via Supabase</strong>, mantendo acesso pelo Prisma ORM.</p>
</li>
</ul>
<p>O <strong>Quasar</strong> foi escolhido por sua competência em criar interfaces responsivas voltadas para desempenho e UX. O <strong>Node.js</strong> oferece uma estrutura leve e eficiente para as regras de negócio e integração com o banco. O <strong>Clerk</strong> centraliza a autenticação/gestão de contas de usuário e o <strong>Supabase</strong> provê PostgreSQL gerenciado em nuvem.</p>
<hr>
<h1>2.1. Requisitos de Software</h1>
<p>A seção de Requisitos de Software apresenta os componentes funcionais e não funcionais do software. Esses requisitos são fundamentais para assegurar que o aplicativo satisfaça as demandas dos usuários.</p>
<h2>2.1.1. Lista de Requisitos</h2>
<h3>Requisitos Funcionais (RF):</h3>
<blockquote>
<p><strong>Cadastro de usuários (RF01):</strong> O sistema deve permitir o registro de novos usuários por meio dos componentes de UI do <strong>Clerk</strong> (Vue), com validação de campos e criação da conta. Os dados essenciais do perfil devem ser integrados ao PostgreSQL (Supabase) quando necessários às regras de negócio.</p>
<p><strong>Autenticação de usuários (RF02):</strong> O sistema deve permitir o acesso de usuários através do <strong>Clerk</strong> (e-mail/senha e demais métodos configurados), disponibilizando <strong>token/JWT de sessão</strong> para acesso às funcionalidades protegidas. O backend deve validar esse token em rotas privadas.</p>
<p><strong>Criação de projetos/campanhas (RF03):</strong> Devem ser permitidos aos usuários autenticados a criação de novas campanhas, incluindo título, descrição, objetivo financeiro, prazo final e imagem ilustrativa.</p>
<p><strong>Edição e exclusão de projetos (RF04):</strong> O sistema deve permitir que os autores editem ou excluam suas próprias campanhas, desde que ainda não tenham sido finalizadas.</p>
<p><strong>Listagem de campanhas (RF05):</strong> O sistema deve exibir uma listagem com todas as campanhas ativas, apresentando informações resumidas como título, imagem, e percentual da meta atingida.</p>
<p><strong>Visualização de campanha (RF06):</strong> O sistema deve exibir uma página de detalhes da campanha, contendo título, descrição completa, valor arrecadado, criador da campanha, prazo final e botão de apoio.</p>
<p><strong>Apoio a campanhas (RF07):</strong> O sistema deve permitir que qualquer usuário autenticado realize contribuições financeiras para campanhas disponíveis.</p>
<p><strong>Registro de apoios (RF08):</strong> Cada apoio realizado deve ser registrado no sistema, relacionando o usuário contribuinte, a campanha apoiada, o valor doado e a data da transação.</p>
<p><strong>Dashboard do usuário (RF09):</strong> O sistema deve apresentar um painel exclusivo para cada usuário, com informações sobre campanhas criadas, valores arrecadados e apoios realizados.</p>
<p><strong>Geração de QR Code para pagamento (RF10):</strong> Ao confirmar um apoio, o sistema deve gerar um QR Code contendo os dados de pagamento para facilitar a transação via plataformas integradas.</p>
<p><strong>Sistema de Comentários (RF11):</strong> O sistema de comentários deverá possibilitar a participação de usuários autenticados nas campanhas, mostrando o conteúdo do comentário, a data e hora de publicação, além do nome do usuário.</p>
</blockquote>
<h3>Requisitos Não-Funcionais (RNF):</h3>
<blockquote>
<p><strong>Interface responsiva (RNF01):</strong> A aplicação deve adaptar-se automaticamente a diferentes tamanhos e resoluções de tela, garantindo usabilidade em desktops.</p>
<p><strong>Segurança de autenticação (RNF02):</strong> A autenticação e o gerenciamento de contas devem ser realizados pelo <strong>Clerk</strong>. O backend deve validar <strong>tokens/JWT do Clerk</strong> em rotas privadas. <strong>Senhas não serão armazenadas localmente</strong>.</p>
<p><strong>Usabilidade (RNF03):</strong> A interface do sistema deve ser intuitiva, com navegação fluida e acessível, proporcionando uma boa experiência mesmo para usuários sem experiência técnica.</p>
<p><strong>Disponibilidade inicial (RNF04):</strong> A aplicação será disponibilizada apenas em idioma português e acessível exclusivamente por navegadores web (sem versão mobile nativa).</p>
<p><strong>Integração com serviço de pagamento (RNF05):</strong> A aplicação deve utilizar uma API externa confiável (como Mercado Pago) para geração de QR Codes e simulação de pagamentos.</p>
<p><strong>Armazenamento persistente (RNF06):</strong> Todos os dados do sistema devem ser armazenados de forma segura e persistente em um <strong>PostgreSQL em nuvem via Supabase</strong>.</p>
<p><strong>Documentação do código (RNF07):</strong> O projeto deve conter documentação básica, incluindo comentários explicativos no código-fonte e um arquivo README com instruções de instalação e uso.</p>
</blockquote>
<h2>2.1.2. Representação dos Requisitos</h2>
<p>Nesta seção, é abordada a representação dos Requisitos Funcionais (RFs) por meio de Diagramas de Casos de Uso (UML) para o <strong>Sistema Crowdfunding</strong>. Os diagramas apresentam as interações entre os atores (Visitante, Usuário Autenticado e Provedor de Pagamento) e as principais funcionalidades do sistema, organizadas em três cenários: acesso público, operações de usuário autenticado e apoio a campanhas.</p>
<hr>
<h3>Diagrama de Caso de Uso – Acesso Público</h3>
<p>Na <strong>Figura 1</strong> é apresentado o conjunto mínimo de funcionalidades disponíveis a qualquer usuário anônimo (Visitante) que acessa a Plataforma sem efetuar login. Agora, o <strong>cadastro</strong> e a <strong>autenticação</strong> são realizados pela <strong>UI do Clerk</strong> integrada ao frontend (Vue/Quasar).</p>
<ul>
<li>
<p><strong>Cadastrar usuário:</strong> Exibe a interface de registro do <strong>Clerk</strong>, validando nome, e-mail e senha; conclui com a criação de conta e envio de e-mail de confirmação (quando configurado).</p>
</li>
<li>
<p><strong>Autenticar Usuário:</strong> Permite login via <strong>Clerk</strong>, gerando <strong>token de sessão (JWT)</strong> para as requisições autenticadas.</p>
</li>
<li>
<p><strong>Listar Campanhas:</strong> Apresenta catálogo público de campanhas ativas com filtros.</p>
</li>
<li>
<p><strong>Visualizar Campanha:</strong> Mostra a página detalhada da campanha selecionada.</p>
</li>
</ul>
<p><strong>Relações entre casos de uso</strong></p>
<ul>
<li>
<p><strong>«include» listar campanhas → Visualizar campanha.</strong></p>
</li>
<li>
<p><strong>Extensão futura:</strong> Após Cadastrar/Autenticar no <strong>Clerk</strong>, o ator passa a interagir como Usuário Autenticado (Figura 2).</p>
</li>
</ul>
<p><strong>Visão geral</strong></p>
<p>Mesmo sem autenticação, a plataforma oferece valor permitindo explorar campanhas e incentiva o cadastro para liberar funcionalidades avançadas, em conformidade com os RF01 a RF06.</p>
<hr>
<h3>Diagrama de Caso de Uso – Usuário Autenticado</h3>
<p>Na <strong>Figura 2</strong> é apresentado o diagrama com as funcionalidades para quem já realizou login (sessão do <strong>Clerk</strong> válida). Os casos concentram-se em navegação, apoio a campanhas e comentários, mantendo a integração de pagamento por QR Code.</p>
<ul>
<li>
<p><strong>Listar campanhas</strong> → «include» <strong>Visualizar campanha</strong> (RF05 → RF06).</p>
</li>
<li>
<p><strong>Visualizar campanha</strong>: ponto de partida para <strong>Apoiar campanha</strong> (RF07) e <strong>Comentar campanha</strong>.</p>
</li>
<li>
<p><strong>Apoiar campanha</strong> (RF07) inclui:</p>
<ul>
<li>
<p><strong>Registrar apoio</strong> (RF08).</p>
</li>
<li>
<p><strong>Gerar QR Code</strong> (RF10).</p>
</li>
</ul>
</li>
<li>
<p><strong>Comentar campanha</strong>: comentários públicos (usuário autenticado via <strong>Clerk</strong>).</p>
</li>
</ul>
<p><strong>Dependências externas</strong></p>
<ul>
<li>
<p><strong>Clerk</strong> (autenticação e perfil do usuário).</p>
</li>
<li>
<p><strong>Mercado Pago</strong> (QR Code/pagamento).</p>
</li>
</ul>
<p><strong>Visão geral</strong></p>
<p>Após autenticado pelo <strong>Clerk</strong>, o usuário controla o ciclo de vida de suas campanhas e interage com a comunidade, atendendo integralmente os requisitos funcionais.</p>
<hr>
<h3>Diagrama de Caso de Uso – Apoio a Campanhas</h3>
<p>Na <strong>Figura 3</strong> é apresentado o fluxo completo quando um <strong>Usuário Autenticado</strong> (sessão <strong>Clerk</strong> válida) decide contribuir financeiramente para uma campanha. A <strong>persistência</strong> é feita no <strong>PostgreSQL (Supabase)</strong>.</p>
<ul>
<li>
<p><strong>Apoiar campanha:</strong> recebe o valor, valida prazo/status e inicia registro e geração de QR Code.</p>
</li>
<li>
<p><strong>Registrar apoio:</strong> persiste contribuição (usuário, campanha, valor, status) no <strong>Supabase/PostgreSQL</strong>.</p>
</li>
<li>
<p><strong>Gerar QR Code:</strong> integra <strong>Mercado Pago</strong> para criar o QR Code e concluir pagamento.</p>
</li>
</ul>
<p><strong>Relações</strong></p>
<ul>
<li>
<p><strong>«include»</strong> Apoiar campanha → Registrar apoio.</p>
</li>
<li>
<p><strong>«include»</strong> Apoiar campanha → Gerar QR Code.</p>
</li>
</ul>
<p><strong>Visão geral</strong></p>
<p>O sistema garante rastreabilidade dos apoios e transparência dos valores, delegando o pagamento ao provedor externo.</p>
<hr>
<p>Com esses três diagramas, temos uma visão completa dos Requisitos Funcionais do <strong>Sistema Crowdfunding</strong>, desde o acesso público até as operações mais específicas de criação e apoio a campanhas.</p>
<hr>
<h1>2.2. Considerações de Design</h1>
<p>Nesta seção, são exploradas as considerações técnicas e práticas que guiarão o desenvolvimento. O banco de dados será <strong>PostgreSQL em nuvem (Supabase)</strong> e a autenticação/gestão de contas será feita pelo <strong>Clerk</strong>.</p>
<h2>2.2.1. Visão Inicial da Arquitetura</h2>
<ul>
<li>
<p><strong>Camada de Interface Gráfica (Frontend):</strong> SPA com <strong>Quasar (Vue 3)</strong> e <strong>Clerk (Vue SDK)</strong> para registro/login/conta e guards de rotas.</p>
</li>
<li>
<p><strong>Camada de Serviço (Backend):</strong> <strong>Node.js + Express</strong>, valida <strong>token/JWT do Clerk</strong> em rotas privadas, implementa regras de negócio, integra <strong>Mercado Pago</strong> e acessa o banco via <strong>Prisma</strong>.</p>
</li>
<li>
<p><strong>Camada de Acesso aos Dados (Persistência):</strong> <strong>PostgreSQL (Supabase)</strong> para armazenamento persistente (usuários, campanhas, apoios, comentários) com integridade e performance.</p>
</li>
</ul>
<h2>2.2.2. Padrões de Arquitetura</h2>
<ul>
<li>
<p><strong>RESTful APIs</strong></p>
</li>
<li>
<p><strong>Aplicação Monolítica</strong></p>
</li>
<li>
<p><strong>Single Page Application (SPA)</strong></p>
</li>
<li>
<p><strong>Autenticação baseada em Token (JWT do Clerk)</strong></p>
</li>
<li>
<p><strong>Separação de Responsabilidades (MVC)</strong></p>
</li>
</ul>
<h2>2.2.3. Modelos C4</h2>
<p><strong>Contexto (Nível 1):</strong> incluir <strong>Clerk</strong> como provedor de identidade (autenticação/conta) e <strong>Supabase</strong> como banco PostgreSQL gerenciado.<br>
<strong>Contêineres (Nível 2):</strong></p>
<ul>
<li>
<p><strong>Frontend Web:</strong> Quasar/Vue + Clerk (UI e sessão);</p>
</li>
<li>
<p><strong>API Backend:</strong> Express + Prisma, validação de token do Clerk;</p>
</li>
<li>
<p><strong>PostgreSQL (Supabase):</strong> persistência;</p>
</li>
<li>
<p><strong>Gateway de Pagamento/Email:</strong> serviços externos já previstos.</p>
</li>
</ul>
<h2>2.2.4. Modelagem Banco de Dados</h2>
<blockquote>
<p>Com o uso do <strong>Clerk</strong>, <strong>senhas não são armazenadas localmente</strong>. O cadastro local de usuários mantém apenas dados necessários ao domínio.</p>
</blockquote>
<ul>
<li>
<p><strong>users</strong>:</p>
<ul>
<li>
<p><code inline="">id</code> (PK)</p>
</li>
<li>
<p><code inline="">clerk_user_id</code> (<strong>único</strong>) – referência ao usuário no Clerk</p>
</li>
<li>
<p><code inline="">email</code> (<strong>único</strong>), <code inline="">name</code>, <code inline="">image_url</code> (metadados essenciais)</p>
</li>
<li>
<p><code inline="">created_at</code>, <code inline="">updated_at</code></p>
</li>
</ul>
</li>
<li>
<p><strong>categories</strong>: categorias pré-definidas para classificar campanhas.</p>
</li>
<li>
<p><strong>campaigns</strong>: título, descrição, meta, data de término, imagem, FK para <code inline="">users</code> (criador) e <code inline="">categories</code>.</p>
</li>
<li>
<p><strong>contributions</strong>: usuário, campanha, valor, referência de pagamento, URL do QR Code, status, <code inline="">created_at</code>.</p>
</li>
<li>
<p><strong>comments</strong>: campanha, autor (FK <code inline="">users</code>), conteúdo, timestamp.</p>
</li>
</ul>
<p>Relacionamentos permanecem: um usuário pode criar várias campanhas; campanhas pertencem a uma categoria; usuários podem contribuir e comentar em diversas campanhas.</p>
<hr>
<h1>2.3. Stack Tecnológica</h1>
<h2>2.3.1. Linguagens de Programação</h2>
<blockquote>
<ul>
<li>
<p><strong>JavaScript:</strong> Backend com Node.js (regras e integrações).</p>
</li>
<li>
<p><strong>TypeScript:</strong> Frontend com Quasar (Vue 3), tipagem estática e escalabilidade.</p>
</li>
</ul>
</blockquote>
<h2>2.3.2. Frameworks e Bibliotecas</h2>
<blockquote>
<ul>
<li>
<p><strong>Quasar Framework (Vue.js):</strong> UI moderna e responsiva.</p>
</li>
<li>
<p><strong>Clerk (Vue SDK):</strong> Autenticação e gerenciamento de usuários no frontend (sign-in/sign-up/conta) e sessão.</p>
</li>
<li>
<p><strong>Node.js + Express:</strong> API RESTful para usuários/campanhas/apoios/comentários, com <strong>validação de token do Clerk</strong> nas rotas privadas.</p>
</li>
<li>
<p><strong>PostgreSQL (Supabase):</strong> Banco relacional gerenciado em nuvem.</p>
</li>
<li>
<p><strong>Prisma ORM:</strong> Acesso ao PostgreSQL (Supabase) com segurança e produtividade.</p>
</li>
<li>
<p><strong>JWT (JSON Web Token):</strong> Tokens emitidos/geridos pelo <strong>Clerk</strong> para autenticação e controle de sessão.</p>
</li>
<li>
<p><strong>Mercado Pago SDK:</strong> Integração de pagamentos e geração de <strong>QR Codes</strong>.</p>
</li>
<li>
<p><strong>Axios:</strong> Comunicação HTTP entre Quasar e backend.</p>
</li>
<li>
<p><strong>Vue Router:</strong> Navegação e rotas protegidas para usuários autenticados.</p>
</li>
</ul>
</blockquote>
<h2>2.3.3. Ferramentas de Desenvolvimento e Gestão de Projetos</h2>
<blockquote>
<p><strong>Git</strong>, <strong>GitHub</strong> (Issues/Actions/Projects), <strong>ESLint + Prettier</strong>, <strong>Postman</strong>, <strong>GitHub Projects</strong> (gestão de tarefas), <strong>SonarQube</strong> (qualidade/cobertura).</p>
</blockquote>
<hr>
<h1>2.4. Considerações de Segurança</h1>
<p><strong>Autenticação Segura:</strong> Realizada pelo <strong>Clerk</strong> (Vue/SDK). O backend <strong>não armazena senhas</strong> e <strong>valida o token/JWT do Clerk</strong> em todas as rotas privadas, garantindo acesso seguro às funcionalidades.</p>
<p><strong>Pagamento Seguro:</strong> Integração com <strong>Mercado Pago</strong> para gerar <strong>QR Codes únicos</strong> e concluir as doações; dados sensíveis de pagamento permanecem no provedor.</p>
<p><strong>Persistência em Nuvem:</strong> <strong>Supabase (PostgreSQL)</strong> com conexão segura e políticas de acesso adequadas; apenas dados mínimos de perfil são sincronizados/localizados para relacionamentos internos.</p>
<hr>
<h2>2.5 Testes</h2>
<p>Esta seção define o plano de testes para garantir que todos os requisitos funcionais e não-funcionais sejam atendidos, bem como para validar a estabilidade, usabilidade e segurança da aplicação.</p>
<h3>2.5.1 Estratégia de Testes</h3>
<ul>
<li>
<p><strong>Nível de testes</strong></p>
<ul>
<li>
<p><strong>Unitário</strong>: validar funções e métodos isoladamente.</p>
</li>
<li>
<p><strong>Integração</strong>: verificar a comunicação entre Backend (API) e <strong>Supabase/PostgreSQL</strong>; entre Backend e <strong>Clerk</strong> (validação de token); entre Backend e serviço de pagamento; entre Frontend e Backend.</p>
</li>
<li>
<p><strong>Sistema</strong>: testar o fluxo completo da aplicação em ambiente de homologação.</p>
</li>
<li>
<p><strong>Aceitação</strong>: testes orientados a requisitos (RF01–RF11) com cenários reais de uso.</p>
</li>
<li>
<p><strong>End-to-End (E2E)</strong>: simular jornadas de usuário no browser, incluindo <strong>UI do Clerk</strong>, rotas protegidas, geração de QR Code e confirmação de doação.</p>
</li>
</ul>
</li>
<li>
<p><strong>Abordagem</strong></p>
<ul>
<li>
<p>TDD para camadas críticas do Backend (incluindo middleware de validação do token do <strong>Clerk</strong>).</p>
</li>
<li>
<p>BDD para fluxos de negócio principais.</p>
</li>
<li>
<p>Automação sempre que possível; testes manuais apenas para cenários de UI complexos.</p>
</li>
</ul>
</li>
</ul>
<h3>2.5.2 Ferramentas</h3>

Tipo | Ferramenta | Descrição
-- | -- | --
Unitário (JS/TS) | Jest + Supertest | Cobertura de funções, validação de endpoints API
Integração | Jest + Supertest | Testes de rotas, middleware e acesso a banco
E2E | Cypress | Automação de fluxos no frontend (inclui Clerk)
Cobertura | SonarQube | Relatórios de qualidade e cobertura de código
Relatórios de defeitos | GitHub Issues + Allure | Gestão de bugs e dashboards de resultados


<h3>2.5.5 Critérios de Entrada e Saída</h3>
<ul>
<li>
<p><strong>Entrada</strong></p>
<ul>
<li>
<p>Todo o código está mergido em <code inline="">develop</code> e build passa em CI.</p>
</li>
<li>
<p>Cobertura mínima de 80% no SonarQube.</p>
</li>
</ul>
</li>
<li>
<p><strong>Saída</strong></p>
<ul>
<li>
<p>Nenhum bug crítico ou major aberto.</p>
</li>
<li>
<p>Relatório de cobertura e de defeitos gerado e aprovado pelo time.</p>
</li>
</ul>
</li>
</ul>
<h3>2.5.6 Métricas e Relatórios</h3>
<ul>
<li>
<p><strong>Cobertura de código</strong>: objetivo ≥ 80% no SonarQube.</p>
</li>
<li>
<p><strong>Taxa de sucesso de testes E2E</strong>: ≥ 90% em fluxo principal.</p>
</li>
<li>
<p><strong>Defeitos por severidade</strong>:</p>
<ul>
<li>
<p><em>Critical</em>: 0 abertos no momento de release.</p>
</li>
<li>
<p><em>Major</em>: ≤ 2 bloqueadores.</p>
</li>
<li>
<p><em>Minor</em>: ≤ 5 pendentes.</p>
</li>
</ul>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>