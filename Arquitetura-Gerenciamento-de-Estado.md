# Arquitetura: gerenciamento de estado

> **Objetivo:** explicar onde cada tipo de estado vive e quando usar cada mecanismo.

Não há Redux nem Zustand. O projeto combina quatro mecanismos:

```mermaid
flowchart TD
    Q{"Que tipo de dado?"} -->|"dado do servidor"| RQ["TanStack Query (useQuery / useMutation)"]
    Q -->|"sessão do usuário"| CTX["AuthContext"]
    Q -->|"filtros, paginação, ordenação"| URL["Search params (useFilters)"]
    Q -->|"UI efêmera, campos de form"| LOC["useState / TanStack Form"]
```

| Tipo | Mecanismo | Onde |
| --- | --- | --- |
| Servidor | TanStack Query | `src/lib/react-query.ts`, `pages/**` |
| Sessão | `AuthContext` | `src/context/auth-context.tsx` |
| Filtros de listagem | URL | `src/hooks/use-filters.ts` |
| Local | `useState`, TanStack Form | formulários e dialogs |

## Servidor (TanStack Query)

As `queryKey`s são arrays simples, com os filtros incluídos:

```tsx
// src/pages/_app/category/index.tsx
const { data, isLoading } = useQuery<PaginatedData<ProductCategory>>({
  queryKey: ["categories", filters],
  queryFn: () => fetchProductCategories(filters),
});
```

As listagens fazem **atualização otimista** de delete/restore (`onMutate` → `setQueryData`, `onError` → rollback, `onSettled` → `invalidateQueries`). Após criar ou editar, as páginas `new`/`edit` invalidam a chave da lista.

Configuração global do `QueryClient` (retry e toasts): veja [Camada de dados](Arquitetura-Camada-de-Dados).

## Sessão (AuthContext)

Guarda `token`, `user`, `permissions`, `mustResetPassword` e expõe `can`, `setToken`, `logout`. Acesso via `useAuth()`. Detalhes em [Autenticação e permissões](Arquitetura-Autenticacao-e-Permissoes).

## Filtros na URL

`useFilters(routeId)` lê os search params da rota e devolve `{ filters, setFilters, resetFilters }`:

```ts
// src/hooks/use-filters.ts
const setFilters = (partialFilters: Partial<typeof filters>) =>
  navigate({
    to: ".",
    search: (prev) => cleanEmptyParams({ ...prev, ...partialFilters }),
  });
```

Vantagem observável: filtros, página e ordenação ficam compartilháveis por link. `cleanEmptyParams` remove valores vazios e os padrões de paginação (`pageIndex = 0`, `pageSize = 10`).

## Local

Campos de formulário e UI efêmera (dialogs abertos, switches) usam `useState`. Telas de autenticação usam TanStack Form (veja [Formulários e validação](Guia-Formularios-e-Validacao)).

## Veja também

- [Componentes: DataTable](Componentes-DataTable)
- [Hooks e utilitários](Hooks-e-Utilitarios)
