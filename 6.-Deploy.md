## Deploy (Produção)

Ambiente de produção do backend provisionado em AWS com as seguintes características:

- Infraestrutura: instância EC2 com Ubuntu, IP Elástico associado.
- Domínio: `api.catolicasc-portfolio.com` apontado para o IP Elástico (registro A/ALIAS).
- Servidor web: NGINX atuando como proxy reverso (TLS/HTTP → Node.js).
- Orquestração do processo Node: PM2.
- Deploy: automatizado a partir do repositório (pipeline de CI/CD dispara build, migrações Prisma e reload do PM2).

Endpoint de verificação (health check) público:

- `https://api.catolicasc-portfolio.com/health` — retorna `{"ok": true}` quando o serviço está saudável.

Observações:

- As variáveis de ambiente sensíveis (Stripe, Clerk, S3, etc.) são configuradas no servidor e não são commitadas no repositório. Consulte também o `backend/README.md` para detalhes de configuração de Stripe, Webhooks e S3.
- O serviço Node escuta na porta interna padrão (ex.: 3333) e o NGINX faz o proxy externo 80/443 → aplicação, mantendo os headers de segurança e gzip.

## Deploy (Produção) — Frontend (Vercel)

Frontend hospedado na Vercel como SPA (Quasar/Vue), com rewrites configurados para rotas client-side:

- Diretório raiz do projeto: `frontend`
- Comando de build: `quasar build`
- Diretório de saída: `dist/spa`
- Rewrites: conforme `vercel.json`, todas as rotas relevantes retornam `index.html` (SPA routing)

Variáveis de ambiente (Vercel → Project Settings → Environment Variables):

- `VITE_API_BASE_URL=https://api.catolicasc-portfolio.com`

Pós-deploy:

- Validar a URL pública do frontend e a navegação entre rotas (SPA)
- Validar integração com a API abrindo uma página de detalhe de campanha e verificando carregamento de dados
- Em caso de CORS, conferir `FRONTEND_ORIGIN` no backend para incluir o domínio público do frontend

## Links Públicos

- Frontend: [catolica-sc-portfolio.vercel.app](https://catolica-sc-portfolio.vercel.app/#/)
- Backend (health): [api.catolicasc-portfolio.com/health](https://api.catolicasc-portfolio.com/health)

