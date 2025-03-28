# 2. Especificação Técnica

Esta aplicação abordará uma estrutura geral monolítica, utilizando principalmente Node.js no backend, Quasar Framework (baseado em Vue.js) no frontend e PostgreSQL como banco de dados relacional. O Quasar foi escolhido por sua competência em criar interfaces responsivas voltadas para o desempenho e a experiência do usuário.  Em contrapartida, o Node.js proporciona uma estrutura leve e eficiente para administrar as normas de negócio e a interação com o banco de dados.

# 2.1. Requisitos de Software

## 2.1.1. Lista de Requisitos

### Requisitos Funcionais (RF):

> **Cadastro de usuários (RF01):** O sistema deve permitir que novos usuários se cadastrem informando nome, e-mail e senha.
>
> **Autenticação de usuários (RF02):** O sistema deve permitir que usuários façam login utilizando e-mail e senha.
>
> **Criação de projetos/campanhas (RF03):** O usuário autenticado deve poder cadastrar campanhas com título, descrição, meta de valor, data final e imagem.
>
> **Edição e exclusão de projetos (RF04):** O usuário deve poder editar ou excluir suas próprias campanhas.
>
> **Listagem de campanhas (RF05):** O sistema deve listar todas as campanhas disponíveis com informações básicas (título, imagem, porcentagem da meta).
>
> **Visualização de campanha (RF06):** O sistema deve exibir detalhes de uma campanha selecionada (descrição completa, valor arrecadado, autor, etc...).
>
> **Apoio a campanhas (RF07):** O sistema deve permitir que usuários apoiem campanhas com valores financeiros.
>
> **Registro de apoios (RF08):** O sistema deve registrar cada apoio feito, vinculando-o ao usuário e à campanha correspondente.
>
> **Dashboard do usuário (RF09):** O sistema deve exibir ao usuário logado um painel com seus projetos e apoios realizados.
>
> **Geração de QR Code para pagamento (RF10):** O sistema deve gerar um QR Code com base no valor de apoio e dados da campanha.

### Requisitos Não-Funcionais (RNF):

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