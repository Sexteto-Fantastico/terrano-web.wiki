# Decisões de arquitetura

> **Objetivo:** registrar as decisões **observáveis no código**. A motivação ainda não foi confirmada pelo time e está marcada como **"a confirmar"**; nenhuma justificativa foi inventada.

| # | Decisão (observada) | Evidência | Motivação |
| --- | --- | --- | --- |
| 1 | Vite + React + TypeScript `strict` | `vite.config.ts`, `tsconfig.app.json` | A confirmar |
| 2 | Ecossistema **TanStack** (Router, Query, Table, Form) | `package.json` | A confirmar |
| 3 | Rotas por arquivo com code splitting automático | `vite.config.ts` | A confirmar |
| 4 | Dados do servidor no React Query; sessão em Context; filtros na URL | [Gerenciamento de estado](Arquitetura-Gerenciamento-de-Estado) | A confirmar |
| 5 | Rotas `edit` com id em search param (`?id=`), exceto `stock-in/$id` | `pages/_app/*/edit.tsx` | A confirmar |
| 6 | Sem refresh token; token em `localStorage`; 401 faz logout | `auth-context.tsx`, `axios.ts` | A confirmar |
| 7 | Permissões por recurso/ação vindas da API; guard por rota e filtro no menu | `lib/permissions.ts`, `route-guard.ts`, `app-sidebar.tsx` | A confirmar |
| 8 | Soft delete refletido em `isActive` no cliente | `src/api/*` | A confirmar |
| 9 | UI com shadcn/ui + Tailwind v4 | `components.json`, `index.css` | A confirmar |
| 10 | Deploy via Docker multi-stage (Node → nginx) | `Dockerfile` | A confirmar |
| 11 | Formulários de CRUD com `useState` e de auth com TanStack Form | [Formulários](Guia-Formularios-e-Validacao) | A confirmar |

## Veja também

- [Visão geral da arquitetura](Arquitetura-Visao-Geral)
- [PENDENCIAS](PENDENCIAS)
