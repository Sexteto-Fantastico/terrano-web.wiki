# Dívida técnica e melhorias

> **Objetivo:** reunir as melhorias sugeridas a partir dos [Problemas conhecidos](PROBLEMAS), agrupadas por tema. São sugestões, não compromissos do time; prioridade e prazo: **a confirmar**.

| Tema | Melhoria | Problemas relacionados |
| --- | --- | --- |
| Fundamentos | Declarar `zod` em `dependencies`; remover `nuqs`/`jwt-decode` não usados | D1, D2, D3 |
| Segurança de acesso | Aplicar `requirePermission` em `stock-in`, `stock-out` e rotas `new`/`edit`; condicionar ações de escrita com `can` | A5, A6 |
| Sessão | Tratar falha de permissões; mover `setAuthDependencies` para efeito; avaliar refresh token e armazenamento | A1–A4 |
| Reuso | Extrair hook genérico para delete/restore otimista; tipar `useFilters`/`useDataTable` e eliminar `as any` | C1, C2, C3 |
| Consistência | Unificar `stock-requisition(s).ts`; padronizar formulários; escolher um canal de erro (toast ou diálogo) | C4, E2, E4 |
| Robustez | Adicionar `errorComponent` na raiz | E1 |
| Limpeza | Remover código sem uso (`providers.tsx`, `mock-factory.ts`, `api/mocks`, botões e funções não usadas) | C7, C8, D4 |
| Qualidade | Introduzir testes, CI (lint + build em PR) e hooks de git | Q1–Q3 |
| Deploy | `nginx.conf` com fallback de SPA; `ARG` para `VITE_API_BASE_URL`; `npm ci` | B1–B4 |
| Documentação | `README` na raiz apontando para esta wiki | Q5 |

## Veja também

- [Problemas conhecidos](PROBLEMAS)
- [Decisões de arquitetura](Decisoes-de-Arquitetura)
- [Contribuindo](Contribuindo)
