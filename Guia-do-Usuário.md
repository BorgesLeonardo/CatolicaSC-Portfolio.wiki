Bem-vinda(o) ao Guia do Usuário do Just Founders! Este guia explica como navegar, criar campanhas, apoiar projetos e gerenciar sua conta na plataforma.

---

## Acesso à Plataforma
- **URL principal**: [https://www.justfounders.com.br/#/](https://www.justfounders.com.br/#/)
- **Requisitos do navegador**:
  - Google Chrome (recomendado)
  - Mozilla Firefox
  - Microsoft Edge
  - Safari
  - Internet Explorer não é suportado

## Para quem é
- **Apoiadores**: pessoas que querem ajudar iniciativas que acreditam.
- **Criadores**: quem precisa levantar recursos para transformar uma ideia em realidade.

## Comece em 3 passos
1. **Crie sua conta ou entre**  
   Acesse [https://www.justfounders.com.br/#/sign-up](https://www.justfounders.com.br/#/sign-up) ou [https://www.justfounders.com.br/#/sign-in](https://www.justfounders.com.br/#/sign-in).
2. **Explore as campanhas**  
   Entre em [https://www.justfounders.com.br/#/projects](https://www.justfounders.com.br/#/projects) e escolha uma causa.
3. **Apoie ou crie uma campanha**  
   - Para apoiar, abra a campanha e clique em “Contribuir agora”.  
   - Para criar, vá em [https://www.justfounders.com.br/#/projects/new](https://www.justfounders.com.br/#/projects/new).

## Visão geral
- **O que é**: A Just Founders é uma plataforma para conectar idealizadores de campanhas e apoiadores, com contribuições únicas ou assinaturas recorrentes.
- **Como funciona**: Navegue pelos projetos, abra o detalhe de um projeto para entender sua proposta e apoie de forma segura pelo fluxo de checkout. Para criadores, é possível cadastrar e gerenciar campanhas com transparência e foco em resultados.
- **Links oficiais**: A aplicação utiliza rotas com hash (SPA). Base: `https://www.justfounders.com.br/#/`.

## Acesso e conta
- **Criar conta**: acesse [https://www.justfounders.com.br/#/sign-up](https://www.justfounders.com.br/#/sign-up) ou o menu de cadastro.
- **Entrar**: acesse [https://www.justfounders.com.br/#/sign-in](https://www.justfounders.com.br/#/sign-in).
- **Segurança**: a autenticação é feita por provedor confiável; evite compartilhar suas credenciais. Você pode sair a qualquer momento pelo menu da conta.
- **Redirecionamento pós-login**: se você iniciou uma ação que exige login (ex.: apoiar um projeto), ao entrar será redirecionado automaticamente ao destino.
  
  ![Tela de login — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/sign-in.png)
  
  ![Tela de cadastro — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/sign-up.png)

## Navegação e páginas principais
- **Página inicial**: [https://www.justfounders.com.br/#/](https://www.justfounders.com.br/#/) — destaques e atalhos de navegação.
- **Explorar projetos**: [https://www.justfounders.com.br/#/projects](https://www.justfounders.com.br/#/projects) — lista de campanhas disponíveis com ordenações e filtros quando aplicáveis.
- **Detalhe do projeto**: rota base `#/projects/:id` — informações completas, metas e recompensas (quando aplicável). Exemplo:
  [https://www.justfounders.com.br/#/projects/123](https://www.justfounders.com.br/#/projects/123) (substitua `123` pelo ID real).
- **Meus projetos**: [https://www.justfounders.com.br/#/me](https://www.justfounders.com.br/#/me) — visão geral dos seus projetos enquanto criador.
- **Nova campanha**: [https://www.justfounders.com.br/#/projects/new](https://www.justfounders.com.br/#/projects/new) — criação de um novo projeto (etapas guiadas).
- **Favoritos**: [https://www.justfounders.com.br/#/favorites](https://www.justfounders.com.br/#/favorites) — seus projetos salvos.
- **Assinaturas**: [https://www.justfounders.com.br/#/subscriptions](https://www.justfounders.com.br/#/subscriptions) — gerencie e visualize suas assinaturas ativas.
- **Configurações**: [https://www.justfounders.com.br/#/settings](https://www.justfounders.com.br/#/settings) — dados da conta, preferências e privacidade.
- **Ajuda**: [https://www.justfounders.com.br/#/help](https://www.justfounders.com.br/#/help) — central de suporte.
- **Contato**: [https://www.justfounders.com.br/#/contact](https://www.justfounders.com.br/#/contact) — fale com a equipe.
- **FAQ**: [https://www.justfounders.com.br/#/faq](https://www.justfounders.com.br/#/faq) — perguntas frequentes.
- **Guias (criadores)**: [https://www.justfounders.com.br/#/guides](https://www.justfounders.com.br/#/guides) e subseções:
  - [https://www.justfounders.com.br/#/guides/prepare](https://www.justfounders.com.br/#/guides/prepare) — preparando a página
  - [https://www.justfounders.com.br/#/guides/promotion](https://www.justfounders.com.br/#/guides/promotion) — divulgação
  - [https://www.justfounders.com.br/#/guides/goal-deadline](https://www.justfounders.com.br/#/guides/goal-deadline) — meta e prazo
  - [https://www.justfounders.com.br/#/guides/trust](https://www.justfounders.com.br/#/guides/trust) — confiança e credibilidade
  
  ![Página inicial — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Home.png)
  
  ![Lista de campanhas — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/ListaCampanhas.png)

## Apoiar uma campanha (passo a passo)
- **Início**: na página do projeto (`#/projects/:id`), escolha o valor e clique em “Apoiar” (ou similar). Exemplo de detalhe:
  [https://www.justfounders.com.br/#/projects/123](https://www.justfounders.com.br/#/projects/123).
- **Checkout**: siga as instruções do provedor de pagamento. Campos obrigatórios serão destacados; mantenha o navegador aberto até a confirmação.
- **Dicas**:
  - Verifique a conexão e mantenha um e-mail válido para receber confirmações.
  - Caso a janela de pagamento seja fechada por engano, retorne ao projeto e tente novamente.
- **Conclusão**:
  - Sucesso: [https://www.justfounders.com.br/#/contrib/success](https://www.justfounders.com.br/#/contrib/success)
  - Cancelamento: [https://www.justfounders.com.br/#/contrib/cancel](https://www.justfounders.com.br/#/contrib/cancel)
- **Recibos**: você receberá confirmação pelo próprio fluxo e/ou por e-mail, conforme disponibilidade.
- **Privacidade**: pagamentos são processados por parceiro seguro; não armazenamos dados sensíveis do cartão.
  
  ![Detalhe da campanha — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/DetalhesCampanha.png)
  
  ![Modal de contribuição — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/ContribuirCampanha.png)
  
  ![Checkout de pagamento — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Checkout.png)

## Assinaturas recorrentes
- **Assinar**: para projetos que oferecem planos recorrentes, o fluxo inicia no detalhe do projeto e pode solicitar confirmação adicional.
- **Conclusão**:
  - Sucesso: [https://www.justfounders.com.br/#/subscribe/success](https://www.justfounders.com.br/#/subscribe/success)
  - Cancelamento: [https://www.justfounders.com.br/#/subscribe/cancel](https://www.justfounders.com.br/#/subscribe/cancel)
- **Gerenciamento**: [https://www.justfounders.com.br/#/subscriptions](https://www.justfounders.com.br/#/subscriptions) — pause, retome ou cancele (conforme plano e período vigente).

![Assinatura — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Assinatura.png)

## Dashboard
- O Dashboard reúne métricas e atalhos importantes após o login:
  - Total apoiado e arrecadado nas suas campanhas
  - Campanhas ativas e taxa de sucesso
  - Distribuição por categoria
  - Acesso rápido a recebimentos (conectar/abrir painel do provedor)
  - Atalhos para campanhas e contribuições

## Criar sua campanha (passo a passo)
- **Criar**: [https://www.justfounders.com.br/#/projects/new](https://www.justfounders.com.br/#/projects/new) — preencha título, descrição, imagens/vídeos, meta e prazo. Dicas:
  - Use imagens de alta qualidade e descreva claramente o propósito da campanha.
  - Defina uma meta realista e explique como os recursos serão utilizados.
  - Informe recompensas (quando aplicável) e prazos com transparência.
- **Gerenciar**: [https://www.justfounders.com.br/#/me](https://www.justfounders.com.br/#/me) — acompanhe status, edite conteúdo e monitore resultados.
- **Boas práticas**: veja os guias em [https://www.justfounders.com.br/#/guides](https://www.justfounders.com.br/#/guides) para melhorar conversão e confiança.
  
  ![Minhas campanhas — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/MinhasCampanhas.png)
  
  ![Editar campanha — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/EditarCampanha.png)

## Favoritos
- **Salvar**: na lista ou no detalhe do projeto, use a ação “Favoritar” para acompanhar depois.
- **Acessar**: [https://www.justfounders.com.br/#/favorites](https://www.justfounders.com.br/#/favorites) — reúna projetos que você quer acompanhar.
  
  ![Campanhas favoritas — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Favorito.png)

## Dashboard (admin/organizações)
- Alguns perfis verão áreas avançadas:
  - [https://www.justfounders.com.br/#/dashboard](https://www.justfounders.com.br/#/dashboard) — visão geral
  - [https://www.justfounders.com.br/#/dashboard/campaigns](https://www.justfounders.com.br/#/dashboard/campaigns) — campanhas
  - [https://www.justfounders.com.br/#/dashboard/contributions](https://www.justfounders.com.br/#/dashboard/contributions) — contribuições
- O acesso é restrito a contas com permissão.
  
  ![Dashboard — Just Founders](https://github.com/BorgesLeonardo/CatolicaSC-Portfolio/blob/main/imagens/Dashboard.png)

## Conexão de recebíveis
- Criadores podem conectar uma conta de pagamentos para receber:
  - Retorno: [https://www.justfounders.com.br/#/connect/return](https://www.justfounders.com.br/#/connect/return)
  - Atualização: [https://www.justfounders.com.br/#/connect/refresh](https://www.justfounders.com.br/#/connect/refresh)
- Essa integração viabiliza recebimento direto em sua conta no provedor de pagamentos.

## Perfil do Usuário
- **Página**: [https://www.justfounders.com.br/#/settings](https://www.justfounders.com.br/#/settings)
- **Opções comuns**:
  - Atualizar nome, e-mail e preferências
  - Gerenciar privacidade e comunicações
  - Encerrar sessão
  - Atualizar avatar (quando disponível)
  - Alterar senha/recuperar acesso (quando disponível)

## Permissões e Acessos
- **Visitante**: pode navegar e visualizar campanhas públicas.
- **Usuário autenticado**: pode apoiar campanhas, favoritar e gerenciar seu perfil.
- **Criador (proprietário da campanha)**: cria/edita suas campanhas, acessa métricas e recebimentos.
- **Administrador**: acesso ao `Dashboard` administrativo e controles avançados (quando aplicável).

## Ajuda, contato e FAQ
- **Central de suporte**: [https://www.justfounders.com.br/#/help](https://www.justfounders.com.br/#/help)
- **Contato**: [https://www.justfounders.com.br/#/contact](https://www.justfounders.com.br/#/contact)
- **FAQ**: [https://www.justfounders.com.br/#/faq](https://www.justfounders.com.br/#/faq)
- Use esses canais para problemas de acesso, dúvidas de pagamento, denúncias e feedback.

## Políticas e consentimentos
- **Política de Privacidade**: [https://www.justfounders.com.br/#/privacy](https://www.justfounders.com.br/#/privacy)
- **Termos de Uso**: [https://www.justfounders.com.br/#/terms](https://www.justfounders.com.br/#/terms)
- **Política de Cookies**: [https://www.justfounders.com.br/#/cookies](https://www.justfounders.com.br/#/cookies)
- **Consentimento**: ao acessar, você poderá gerenciar preferências de cookies e consentimentos conforme LGPD. Ajustes adicionais podem estar em [https://www.justfounders.com.br/#/settings](https://www.justfounders.com.br/#/settings).

## Glossário rápido
- **Campanha**: o seu projeto de arrecadação.
- **Contribuição**: um apoio único em dinheiro para uma campanha.
- **Assinatura**: apoio recorrente (por exemplo, mensal) a uma campanha.
- **Checkout**: tela segura em que você informa os dados de pagamento.
- **Favoritar**: salvar uma campanha para ver depois em “Favoritos”.

## Dicas e Boas Práticas
- **Criação de campanha**:
  - Seja específico e transparente na descrição.
  - Use imagens/vídeos que contem a história da causa.
  - Defina metas e prazos realistas.
- **Divulgação**:
  - Compartilhe nas suas redes e com comunidades relacionadas.
  - Dê atualizações periódicas sobre o andamento.
- **Transparência com apoiadores**:
  - Explique como os recursos serão usados.
  - Responda comentários e dúvidas com rapidez.
- **Segurança**:
  - Confirme URLs antes de pagar ou compartilhar dados.
  - Use apenas o checkout oficial da plataforma.

## Acessibilidade e compatibilidade
- **Navegadores**: recomendamos versões atualizadas do Chrome, Edge, Firefox ou Safari.
- **Acessibilidade**: usamos boas práticas de contraste, navegação por teclado e textos alternativos sempre que possível. Se notar barreiras, reporte em [https://www.justfounders.com.br/#/contact](https://www.justfounders.com.br/#/contact).

## Dúvidas comuns
- **Não consigo entrar**: verifique e-mail/senha e tente “esqueci minha senha” (quando disponível). Se persistir, contate o suporte.
- **Pagamento não concluiu**: verifique conexão e dados do cartão. Se foi cobrado sem confirmação, aguarde alguns minutos e confira seu e-mail; em seguida, acione o suporte.
- **Não encontro um projeto**: use a página [https://www.justfounders.com.br/#/projects](https://www.justfounders.com.br/#/projects) e filtros/pesquisa (quando disponíveis) ou consulte o criador.
- **Erro de página**: recarregue e tente novamente. Se continuar, informe a URL e o horário aproximado em [https://www.justfounders.com.br/#/contact](https://www.justfounders.com.br/#/contact).

---

## Atualizações do guia
Este guia pode mudar conforme novas funcionalidades são lançadas. Consulte-o periodicamente para conhecer novidades.

Se precisar de ajuda agora, acesse [https://www.justfounders.com.br/#/help](https://www.justfounders.com.br/#/help) ou [https://www.justfounders.com.br/#/contact](https://www.justfounders.com.br/#/contact).


