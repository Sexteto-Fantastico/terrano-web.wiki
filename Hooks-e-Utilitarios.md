# Hooks e utilitários

> **Objetivo:** catalogar os hooks customizados e as funções auxiliares de `src/hooks`, `src/lib` e `src/utils`.

## Hooks (`src/hooks/`)

| Hook | Assinatura | Finalidade |
| --- | --- | --- |
| `useAuth` | `() => AuthContextValue` | Acesso ao `AuthContext` (token, user, `can`, `logout`...) |
| `useFilters` | `(routeId) => { filters, setFilters, resetFilters }` | Filtros de listagem nos search params da rota |
| `useDataTable` | `({ data, columns, filters, setFilters, tableOptions }) => { table, ... }` | Tabela TanStack com paginação/ordenação/filtro no servidor |
| `useFeedbackDialog` | `() => { success, error, props }` | Estado do `FeedbackDialog` |
| `useIsMobile` | `() => boolean` | `true` abaixo de 768px (usado pelo sidebar) |

```tsx
// uso (src/pages/_app/category/index.tsx)
const { filters, setFilters, resetFilters } = useFilters(Route.id);
```

Veja [DataTable](Componentes-DataTable) e [Botões e diálogos](Componentes-Botoes-e-Dialogos).

## Lib (`src/lib/`)

| Arquivo | Exporta | Finalidade |
| --- | --- | --- |
| `axios.ts` | `api` (default), `setAuthDependencies` | Cliente HTTP com interceptors |
| `react-query.ts` | `queryClient` | `QueryClient` com retry e toast de erro |
| `errors.ts` | `getApiErrorMessage(error, fallback?)` | Extrai `response.data.message` do axios |
| `permissions.ts` | `can`, `flattenPermissions`, `PermissionsMap` | Mapa e checagem de permissões |
| `route-guard.ts` | `requirePermission(resource, action)` | `beforeLoad` que redireciona para `/` |
| `filters.ts` | `cleanEmptyParams`, `stateToSortBy`, `sortByToState` | Conversão de filtros/ordenação para a URL |
| `pagination.ts` | `fetchPaginated<T>(url, params?)` | GET paginado (lê `x-total-count`) |
| `export.ts` | `exportTableToCSV(table, opts)` | Exporta a tabela para CSV |
| `utils.ts` | `cn` | Combina classes (`clsx` + `tailwind-merge`) |

```ts
// src/lib/filters.ts
export const stateToSortBy = (sorting: SortingState | undefined) => {
  if (!sorting || sorting.length == 0) return undefined;
  const sort = sorting[0];
  return `${sort.id}.${sort.desc ? "desc" : "asc"}` as const;
};
```

`exportTableToCSV` aceita `{ filename?, excludeColumns?, onlySelected? }`.

## Utilitários de formatação (`src/utils/`)

| Função | Arquivo | Observação |
| --- | --- | --- |
| `formatCnpj(value: string)` | `format-cnpj.ts` | |
| `formatCurrency(value: number)` | `format-currency.ts` | BRL, sem casas decimais |
| `formatDate(date: Date)` | `format-date.ts` | `Intl` `pt-BR` |
| `formatNumber(value: number)` | `format-number.ts` | |
| `formatPercentage(value: number)` | `format-percentage.ts` | |
| `formatPhone(value: string)` | `format-phone.ts` | |

```ts
// src/utils/format-currency.ts
export function formatCurrency(value: number): string {
  return new Intl.NumberFormat("pt-BR", {
    style: "currency",
    currency: "BRL",
    maximumFractionDigits: 0,
  }).format(value);
}
```

> **Atenção:** `src/utils/mock-factory.ts` não é referenciado em lugar nenhum do código. Veja [Problemas conhecidos](PROBLEMAS).

## Veja também

- [Gerenciamento de estado](Arquitetura-Gerenciamento-de-Estado)
- [Camada de dados](Arquitetura-Camada-de-Dados)
