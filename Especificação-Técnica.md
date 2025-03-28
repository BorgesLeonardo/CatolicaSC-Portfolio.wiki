# 2. Especificação Técnica

Esta aplicação abordará uma estrutura geral monolítica, utilizando principalmente Node.js no backend, Quasar Framework (baseado em Vue.js) no frontend e PostgreSQL como banco de dados relacional. O Quasar foi escolhido por sua competência em criar interfaces responsivas voltadas para o desempenho e a experiência do usuário.  Em contrapartida, o Node.js proporciona uma estrutura leve e eficiente para administrar as normas de negócio e a interação com o banco de dados.

# 2.1. Requisitos de Software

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

### Requisitos Não-Funcionais (RNF):

> **Interface responsiva (RNF01):** A aplicação deve adaptar-se automaticamente a diferentes tamanhos e resoluções de tela, garantindo usabilidade em desktops, tablets e smartphones.
>
> **Segurança básica (RNF02):** As senhas dos usuários devem ser armazenadas de forma segura utilizando criptografia com bcrypt, e o sistema deve utilizar JWT para autenticação e controle de sessão.
>
> **Usabilidade (RNF03):** A interface do sistema deve ser intuitiva, com navegação fluida e acessível, proporcionando uma boa experiência mesmo para usuários sem experiência técnica.
>
> **Disponibilidade inicial (RNF04):** A aplicação será disponibilizada apenas em idioma português e acessível exclusivamente por navegadores web (sem versão mobile nativa).
> **Escalabilidade limitada (RNF05):** Por se tratar de um projeto educacional, a arquitetura do sistema não será preparada inicialmente para suportar alta demanda de acessos simultâneos.
>
> Integração com serviço de pagamento (RNF06): A aplicação deve utilizar uma API externa confiável (como Mercado Pago ou Gerencianet) para geração de QR Codes e simulação de pagamentos.
>
> **Armazenamento persistente (RNF07):** Todos os dados do sistema (usuários, campanhas e apoios) devem ser armazenados de forma segura e persistente em um banco de dados relacional PostgreSQL.
>
> **Documentação do código (RNF08):** O projeto deve conter documentação básica, incluindo comentários explicativos no código-fonte e um arquivo README com instruções de instalação e uso.
>

### 2.1.2. Representação dos Requisitos

# 2.2. Considerações de Design

## 2.2.1. Visão Inicial da Arquitetura

## 2.2.2. Padrões de Arquitetura

## 2.2.3. Modelos C4

## 2.2.4. Modelagem Banco de Dados

# 2.3. Stack Tecnológica

## 2.3.1. Linguagens de Programação

## 2.3.2. Frameworks e Bibliotecas

## 2.3.3. Ferramentas de Desenvolvimento e Gestão de Projetos

# 2.4. Considerações de Segurança