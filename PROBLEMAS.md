# Problemas conhecidos

> **Objetivo:** listar os problemas e riscos encontrados na análise do código, com local, impacto e sugestão. É um levantamento técnico e factual; não define prioridade nem prazo. Cada item foi verificado no código na data da análise (branch `dev`).

**Severidade:** 🔴 alta · 🟠 média · 🟡 baixa

## Dependências

| # | Sev. | Problema | Local | Impacto / sugestão |
| --- | --- | --- | --- | --- |
| D1 | 🟠 | `zod` é importado, mas **não está declarado** em `package.json`. Está instalado só como dependência transitiva (4.4.3, via `@tanstack/router-plugin`, que é `devDependency`) | `src/env.ts`, `pages/**/edit.tsx`, `pages/_auth/*` | Pode quebrar com `npm install --omit=dev`, `npm ci` após mudança de versões transitivas ou atualização do router-plugin. Declarar `zod` em `dependencies` |
| D2 | 🟡 | `nuqs` e `jwt-decode` estão declarados, mas **não são usados** em `src/` | `package.json` | Peso e superfície de manutenção desnecessários. Remover ou usar |
| D3 | 🟡 | `shadcn` (CLI) está em `dependencies` | `package.json` | Normalmente seria `devDependency` (a confirmar o motivo) |
| D4 | 🟡 | A maioria dos primitivos shadcn instalados não é usada | `src/components/ui/` | Código morto (baixo impacto) |

## Autenticação e autorização

| # | Sev. | Problema | Local | Impacto / sugestão |
| --- | --- | --- | --- | --- |
| A1 | 🟠 | Token guardado em `localStorage` | `src/context/auth-context.tsx` | Exposto a XSS. Avaliar alternativas junto ao back-end (a confirmar) |
| A2 | 🟠 | Sem refresh token; expiração só é checada na inicialização | `auth-context.tsx` | Sessão expirada só é percebida pelo 401 seguinte |
| A3 | 🟠 | `setAuthDependencies(...)` é chamado **durante o render** do `AuthProvider` | `auth-context.tsx` | Efeito colateral no render; mover para `useEffect`/ref |
| A4 | 🟠 | Se `getMyPermissions()` falha, o erro é engolido (`.catch(() => null)`) e o usuário fica sem nenhuma permissão, sem aviso | `auth-context.tsx` | Menu vazio sem explicação. Exibir erro/retry |
| A5 | 🔴 | `requirePermission` **não é aplicado** em `stock-in`, `stock-out` nem nas rotas `new`/`edit` | `src/pages/_app/**` | Qualquer usuário autenticado acessa essas telas pela URL; a proteção depende do back-end |
| A6 | 🟡 | Ações de escrita não são condicionadas por `can(...)` na UI | `pages/**` | Botões de criar/editar/excluir aparecem sem checar permissão |
| A7 | 🟡 | "Perfil de Acesso" exige a permissão `USER` (não uma de role), no menu e na rota | `app-sidebar.tsx`, `access-profile/index.tsx` | A confirmar se é intencional |
| A8 | 🟡 | Item "Alertas" aponta para `/alert`, rota que **não existe** | `app-sidebar.tsx:183` | Leva à página 404. Criar a rota ou remover o item |
| A9 | 🟡 | `Unauthorized` linka para `/auth/sign-in`, mas a rota é `/sign-in` | `src/components/unauthorized.tsx` | Link quebrado |
| A10 | 🟡 | Logout usa `window.location.href` (recarga completa) | `auth-context.tsx` | A confirmar se é intencional |

## Código

| # | Sev. | Problema | Local | Impacto / sugestão |
| --- | --- | --- | --- | --- |
| C1 | 🟠 | `any` / `as any` em vários pontos (filtros e `setFilters` em ~10 `index.tsx`, `err: any` em `stock-in`, `header.tsx`, `add-button.tsx`) | `pages/_app/*/index.tsx`, `stock-in/$id.tsx`, `movement-entry-return-dialog.tsx` | Perde segurança de tipos; tipar o `useFilters`/`useDataTable` |
| C2 | 🟠 | Lógica de mutations otimistas (delete/restore) **duplicada** em cada `index.tsx` | `pages/_app/*/index.tsx` | Extrair um hook genérico |
| C3 | 🟠 | Dependências de `useMemo` incorretas (`[deleteMutation, restoreMutation]` usando `handleEdit`/`handleToggleActive`) | `category/index.tsx` e equivalentes | Risco de closures obsoletas; também reportado pelo lint de hooks |
| C4 | 🟡 | `api/stock-requisition.ts` e `api/stock-requisitions.ts` coexistem e se sobrepõem | `src/api/` | Unificar |
| C5 | 🟡 | `catch {}` vazio | `src/api/movement-exit.ts:66`, `stock-out/index.tsx:77`, `stock-positioning/index.tsx:118`, entre outros | Falhas silenciosas |
| C6 | 🟡 | `console.error`/`console.warn` no código | `app-sidebar.tsx:216`, `auth-context.tsx:107`, `multi-select.tsx` | Ruído em produção |
| C7 | 🟡 | Código sem uso: `components/providers.tsx` (vazio), `utils/mock-factory.ts`, `api/mocks/user.ts`, `ImportButton`, `FilterButton`, `fetchAllMovementExits`, `fetchAllStockRequisitions` | vários | Remover |
| C8 | 🟡 | `ExportButton` é renderizado sem handler em `user/index.tsx`; `exportTableToCSV` (`lib/export.ts`) não é chamado em lugar nenhum | `pages/_app/user/index.tsx:171` | Botão sem efeito. Ligar ao `exportTableToCSV` ou remover |
| C9 | 🟡 | `app-sidebar.tsx` lê `import.meta.env` direto, fora de `env.ts` | `app-sidebar.tsx` | Inconsistência de validação |
| C10 | 🟡 | Campo "ID Categoria Pai" é digitado à mão | `category-form.tsx` | UX frágil (seletor seria melhor) |

## UX e tratamento de erros

| # | Sev. | Problema | Local | Impacto / sugestão |
| --- | --- | --- | --- | --- |
| E1 | 🟠 | **Sem error boundary** (`errorComponent` não é definido) | `src/pages/__root.tsx` | Erro de render derruba a tela |
| E2 | 🟡 | Erro de mutation aparece **duas vezes** em `new`/`edit` (toast global + `FeedbackDialog`) | `lib/react-query.ts`, `new.tsx`/`edit.tsx` | Escolher um canal |
| E3 | 🟡 | `sign-in` mostra `error.message` do axios (ex.: "Request failed with status code 401") em vez de `getApiErrorMessage` | `pages/_auth/sign-in.tsx` | Mensagem pouco útil |
| E4 | 🟡 | Dois padrões de formulário coexistem (TanStack Form × `useState`); CRUDs sem validação no cliente | `pages/_auth/*`, `-components/*-form.tsx` | Padronizar |
| E5 | 🟡 | `next-themes` é usado sem `ThemeProvider`; há CSS dark sem alternador | `ui/sonner.tsx`, `index.css` | Dark mode incompleto |
| E6 | 🟡 | Poucos atributos `aria-*`/`sr-only` fora do que o Radix já fornece | componentes próprios | Revisar acessibilidade |

## Qualidade

| # | Sev. | Problema | Impacto / sugestão |
| --- | --- | --- | --- |
| Q1 | 🔴 | Sem testes automatizados | Regressões só detectáveis manualmente |
| Q2 | 🟠 | Sem CI/CD (`.github/` não existe) | Lint/build não são verificados em PR |
| Q3 | 🟡 | Sem hooks de git (husky/lint-staged) | Formatação/lint dependem de disciplina |
| Q4 | 🟡 | Estilo inconsistente (alguns arquivos com aspas simples, ex.: `category/edit.tsx`) | `.prettierrc` define aspas duplas; Prettier não é aplicado automaticamente |
| Q5 | 🟡 | Nenhum `README` na raiz | Falta de ponto de entrada no repositório |
| Q6 | 🟠 | `npm run lint` **já reporta erros** (ex.: `@typescript-eslint/no-explicit-any` em `category/index.tsx`, linhas 60, 86, 130, 131, 141, e aviso `react-hooks/exhaustive-deps` na linha 124) | Lint não serve como gate de PR até o `any` ser removido |

## Build e deploy

| # | Sev. | Problema | Local | Impacto / sugestão |
| --- | --- | --- | --- | --- |
| B1 | 🟠 | nginx sem fallback de SPA | `Dockerfile` | Refresh em rota profunda pode dar 404. Adicionar `nginx.conf` com `try_files $uri /index.html` |
| B2 | 🟠 | `VITE_API_BASE_URL` não é passada por `ARG`/`ENV` no build | `Dockerfile` | O build depende de um `.env` no contexto; imagem não parametrizável |
| B3 | 🟡 | `.dockerignore` não exclui `.env` | `.dockerignore` | Um `.env` local entra no contexto/imagem (a variável não é segredo, mas outras podem ser) |
| B4 | 🟡 | `npm install` em vez de `npm ci` | `Dockerfile` | Build menos reprodutível |
| B5 | 🟡 | `.dockerignore` cita `docker-compose.yml`, que não existe no repositório | `.dockerignore` | Referência órfã (a confirmar) |

## Veja também

- [Dívida técnica e melhorias](Divida-Tecnica-e-Melhorias)
- [Solução de problemas](Solucao-de-Problemas)
- [Contribuindo](Contribuindo)
