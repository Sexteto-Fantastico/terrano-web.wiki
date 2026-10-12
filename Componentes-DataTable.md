# Componentes: DataTable

> **Objetivo:** documentar o conjunto de tabela de dados com paginação, ordenação e filtros no servidor, usado em todas as listagens.

Arquivos em `src/components/ui/data-table/`, mais os hooks `useDataTable` e `useFilters`. Construído sobre o TanStack Table, com `manualPagination`, `manualSorting` e `manualFiltering` (tudo é resolvido pelo back-end).

```mermaid
flowchart LR
    URL["Search params"] --> UF["useFilters"]
    UF --> Q["useQuery(queryKey com filters)"]
    Q --> UD["useDataTable"]
    UD --> T["table"]
    T --> DT["DataTable"]
    T --> PG["DataTablePagination"]
    FM["DataTableFilterMenu"] -->|"onFilter"| UD
    UD -->|"setFilters"| UF
```

## Componentes

| Componente | Arquivo | Função |
| --- | --- | --- |
| `DataTable` | `data-table.tsx` | Renderiza a tabela |
| `DataTableToolbar` | `data-table-toolbar.tsx` | Contador de registros e área de ações (`children`) |
| `DataTablePagination` | `data-table-pagination.tsx` | Paginação e tamanho de página |
| `DataTableFilterMenu` | `data-table-filter-menu.tsx` | Formulário de filtros gerado de uma configuração |
| `DataTableColumnHeader` | `data-table-column-header.tsx` | Cabeçalho ordenável |
| `data-table-helpers` | `data-table-helpers.tsx` | `createHeaderColumn`, `createActionColumn`, `createBooleanColumn` |

### Props

**`DataTable<TData>`** (estende `div`):

| Prop | Tipo | Descrição |
| --- | --- | --- |
| `table` | `Table<TData>` | Instância do TanStack Table (vem de `useDataTable`) |
| `isLoading` | `boolean` | Estado de carregamento |
| `actionBar` | `ReactNode` | Renderizado acima da tabela (normalmente `DataTableToolbar`) |
| `getRowClassName` | `(row) => string` | Classe condicional por linha |
| `emptyState` | `ReactNode` | Conteúdo para tabela vazia |

**`DataTableFilterMenu`:**

| Prop | Tipo |
| --- | --- |
| `filterConfig` | `DataTableFilterConfigItem[]` |
| `filters` | `TFilters` |
| `onFilter` | `(partialFilters) => void` |
| `onClearFilters` | `() => void` |
| `isLoading`, `className` | opcionais |

**`DataTablePagination`:** `table`, `isLoading?`, `className?`, `pageSizeOptions?` (padrão `[10, 20, 30, 40, 50]`). Constantes: `DEFAULT_PAGE_INDEX = 0`, `DEFAULT_PAGE_SIZE = 10`.

### Tipos (`@types.ts`)

```ts
// src/components/ui/data-table/@types.ts
export type PaginatedData<T> = { result: T[]; rowCount: number };
export type SortParams = { sortBy: `${string}.${"asc" | "desc"}` };
export type Filters<T> = Partial<T & PaginationParams & SortParams>;
```

Variantes de filtro (`DataTableFilter.variants`): `text`, `number`, `range`, `date`, `dateRange`, `boolean`, `select`, `multiSelect`, `checkbox`.

## Hooks

- **`useFilters(routeId)`** devolve `{ filters, setFilters, resetFilters }`; os filtros vivem na URL.
- **`useDataTable({ data, columns, filters, setFilters, tableOptions })`** devolve `{ table, filters, pagination, sorting, setTableFilters, setPaginationState, setSortingState }`. Mudar a ordenação volta para a página 0; `setTableFilters` também.

Detalhes em [Hooks e utilitários](Hooks-e-Utilitarios).

## Helpers de coluna

```tsx
// src/pages/_app/category/-components/category-table-columns.tsx (reduzido)
export function getCategoryTableColumns({ onEdit, onToggleActive }: CategoryTableActionHandlers) {
  return [
    { accessorKey: "name", header: createHeaderColumn("Nome") },
    createBooleanColumn<ProductCategory>({
      accessorKey: "isActive",
      title: "ativo",
      onToggle: (category, value) => onToggleActive(category.id, value),
    }),
    createActionColumn(({ row }) => (
      <DropdownMenuItem onSelect={() => onEdit(row.original.id)}>Editar</DropdownMenuItem>
    )),
  ] as ColumnDef<ProductCategory>[];
}
```

## Configuração de filtros

```ts
// src/pages/_app/category/-components/category-filter-config.ts
export function getCategoryFilterConfig(): DataTableFilterConfigItem[] {
  return [
    { id: "name", label: "Categoria", variant: "text", placeholder: "Filtrar por nome" },
    { id: "activeOnly", label: "Ativo", variant: "checkbox", defaultValue: "true" },
  ];
}
```

## Exemplo completo de uma listagem

```tsx
// src/pages/_app/category/index.tsx (reduzido; mutations omitidas)
const { filters, setFilters, resetFilters } = useFilters(Route.id);

const { data, isLoading } = useQuery<PaginatedData<ProductCategory>>({
  queryKey: ["categories", filters],
  queryFn: () => fetchProductCategories(filters),
});

const { table, setTableFilters } = useDataTable({
  data, columns, filters: filters as any, setFilters: setFilters as any,
});

return (
  <DataView>
    <DataTableFilterMenu
      filters={filters as any}
      onFilter={setTableFilters}
      onClearFilters={resetFilters}
      filterConfig={filterConfig}
    />
    <Separator className="my-4" />
    <DataTable
      table={table}
      isLoading={isLoading}
      actionBar={<DataTableToolbar table={table}><AddButton to="/category/new" /></DataTableToolbar>}
    />
    <DataTablePagination table={table} />
  </DataView>
);
```

> **Atenção:** o código real usa `as any` em `filters` e `setFilters` (padrão repetido nas listagens). Veja [Problemas conhecidos](PROBLEMAS).

## Veja também

- [Gerenciamento de estado](Arquitetura-Gerenciamento-de-Estado)
- [Guia: como criar uma nova tela](Guia-Como-Criar-Nova-Tela)
- [Componentes: layout e views](Componentes-Layout-e-Views)
