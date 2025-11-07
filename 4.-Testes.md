## Especificação Técnica dos Testes


### Por que testamos (motivos)

- **Confiabilidade do produto**: garantir que fluxos essenciais funcionem sempre, evitando quebras em produção.
- **Prevenção de regressões**: toda mudança é verificada contra comportamentos estabilizados.
- **Velocidade com segurança**: automação permite evoluir rápido sem aumentar o risco técnico.
- **Qualidade percebida**: menos erros visíveis ao usuário, mais confiança da operação e stakeholders.
- **Rastreabilidade**: saber “o que testamos” e “o que ficou de fora” por módulo/fluxo.
- **Manutenibilidade**: testes como documentação viva, facilitando refatorações.
- **Redução de custo**: encontrar o erro cedo é mais barato que após o deploy.
- **Base para métricas**: cobertura e análise estática orientam melhorias contínuas.
- **Segurança essencial**: autenticação/autorização e operações sensíveis verificadas.
- **Onboarding rápido**: novos membros entendem comportamento esperado lendo/rodando testes.


### Visão Geral

Este repositório adota qualidade contínua em modo push direto.

- A cada push, a CI executa lint, testes e análise estática, publicando resultados e bloqueando deploy quando a saúde está abaixo do combinado.
- **Meta mínima de cobertura**: ≥ 80% (global combinando backend + frontend).
- Sonar (via SonarCloud) monitora bugs, code smells, duplicação e vulnerabilidades (**Quality Gate**).

Stacks e ferramentas adotadas:
- **Backend (Node/Express + Prisma + TypeScript):** Jest + ts-jest | cobertura lcov/html (threshold 80% global).
  - Arquivo: `backend/jest.config.js` (thresholds, inclusões/exclusões, setup).
  - Scripts: `npm run test`, `npm run test:coverage`, `npm run test:ci`.
- **Frontend (Vue 3 + Quasar + TypeScript):** Vitest + jsdom | cobertura lcov/html (unit).
  - Arquivo: `frontend/vitest.config.ts` (coverage em `coverage-unit/`).
  - Scripts: `npm run test`, `npm run test:unit`.
- **Sonar**: configuração em `sonar-project.properties` (fontes, testes e relatórios de cobertura).


### O que testamos (escopo funcional)

- **Fluxos críticos do usuário**
  - Backend: autenticação/autorização (middlewares), criação/edição de projetos, contribuições/pagamentos (serviços e webhooks), listagens e filtros, uploads.
  - Frontend: navegação principal (rotas públicas e autenticadas), formulários essenciais (criar/editar campanha), dashboards/resumos e componentes críticos.
- **Regras de negócio**: validações (Zod e serviços), cálculos (taxas, metas), transições de status (campanha e contribuições).
- **Integrações e API**: contratos REST (status, payloads, erros), limites operacionais e cenários de falha.
- **Interface/UX**: renderização de componentes essenciais, estados de carregamento/erro, acessibilidade básica (foco, teclado) quando aplicável em unit/integration.
- **Segurança essencial**: autenticação, autorização por rota/ação e proteção de operações sensíveis.

Observação: Casos difíceis de ramificação determinística (ex.: SSE, rate limit wrappers, integrações altamente event-driven) têm exclusões alinhadas entre Jest e Sonar (ver `jest.config.js` e `sonar-project.properties`). Esses fluxos são validados por testes de integração onde possível.


### Tipos de teste que mantemos

- **Unitários**
  - Backend: serviços, utils, validações isoladas.
  - Frontend: utils, services (APIs), componentes Vue isolados.
- **Integração**
  - Backend: rotas/controle + serviços + banco (em memória/mockado quando viável).
  - Frontend: composição de componentes e interações com stores/services.
- **End-to-End (E2E)**
  - Não habilitado por padrão neste repo. Roadmap contempla Playwright/Cypress para jornadas críticas (login, criar campanha, contribuir, gerar relatório).
- **Manuais guiados (com roteiro)**
  - Complementam gaps, principalmente UX/acessibilidade e validações visuais.

Pirâmide de testes: priorizamos unitários e integração; E2E cobrirá só os fluxos mais críticos quando adicionado.


### Como medimos a qualidade

- **Cobertura de código**
  - Backend: threshold global 80% em `jest.config.js`.
  - Frontend: cobertura medida; enforcement feito no Sonar e no merge global via script.
  - Merge de cobertura combinado (backend + frontend) com gate ≥ 80% via `scripts/merge-lcov.js`.
- **Quality Gate do Sonar**
  - `sonar.qualitygate.wait=true` aguarda o resultado.
  - Recomenda-se condição “Coverage on New Code ≥ 80%” e regras de bugs/vulnerabilidades.
- **Indicadores da pipeline**
  - Sucesso/falha dos jobs (lint, testes, build, análise).
  - Artefatos publicados: relatórios HTML/LCOV.


### CI/CD no GitHub (push direto)

Integração Contínua (CI) — dispara a cada push:

1) Lint (quando aplicável) e testes (backend + frontend).
2) Geração de relatórios de cobertura (lcov + html).
3) Validação de cobertura combinada ≥ 80% (`node scripts/merge-lcov.js backend/coverage/lcov.info frontend/coverage-unit/lcov.info`).
4) Análise no SonarCloud (respeitando Quality Gate).
5) Publicação de artefatos (coverage HTML backend e frontend).

Entrega/Deploy Contínuo (CD) — apenas se:

- Build verde (lint + testes passando).
- Cobertura combinada ≥ 80%.
- Quality Gate do Sonar aprovado.
- Observação: o deploy do frontend é realizado pela Vercel (arquivos `vercel.json`). Integração de bloqueio via CI pode ser adicionada conforme necessidade.


### Rastreabilidade leve (o que foi testado)

- Casos de teste e arquivos nomeados por módulo/fluxo (ex.: `controllers/projects.controller.spec.ts`, `services/contributions.service.spec.ts`, `src/services/*.test.ts`).
- Commits mencionam o fluxo afetado e, quando útil, o cenário validado.
- Artefatos do pipeline registram a execução (relatórios, prints E2E quando existirem).


### Como contribuir (modo push direto)

- Antes de subir: rode testes localmente e verifique cobertura.
- Durante o desenvolvimento: escreva/ajuste testes junto da implementação.
- Depois do push: confira a pipeline e o Sonar; se algo falhar, corrija e faça novo push.

Comandos úteis:

Backend:

```bash
cd backend
npm ci
npm run test            # Jest
npm run test:coverage   # HTML+LCOV: backend/coverage/
```

Frontend:

```bash
cd frontend
npm ci
npm run test:unit       # Vitest com coverage em frontend/coverage-unit/
```

Cobertura combinada (root):

```bash
node scripts/merge-lcov.js backend/coverage/lcov.info frontend/coverage-unit/lcov.info
```


### Política de bugs e regressões

- Registrar passos para reproduzir e impacto.
- Criar/ajustar um teste que falhe reproduzindo o problema, aplicar a correção e garantir build verde.
- Monitorar reincidências para priorizar melhorias estruturais.


### Roadmap de melhoria contínua

- Elevar cobertura acima de 80% nos módulos críticos (backend: serviços de contribuição/stripe; frontend: componentes e stores centrais).
- Ampliar E2E para jornadas completas de maior risco.
- Incluir checagens simples de performance em endpoints mais acessados.
- Evoluir critérios de acessibilidade (teclado, contraste, leitor de tela).


### Glossário rápido

- **Cobertura**: % do código executado pelos testes.
- **Quality Gate (Sonar)**: regras mínimas para considerar a mudança “saudável”.
- **CI/CD**: automação de testes/análises (CI) e de entrega/deploy (CD).
- **E2E**: teste de ponta a ponta simulando uso real.


### Referências de configuração no repositório

- Backend (Jest): `backend/jest.config.js`, `backend/tsconfig.test.json`
- Frontend (Vitest): `frontend/vitest.config.ts`
- Sonar: `sonar-project.properties`
- Merge de cobertura: `scripts/merge-lcov.js`



