# Guia: como criar uma nova tela

> **Objetivo:** passo a passo para criar um CRUD seguindo os padrões do projeto, usando **category** como referência (`src/pages/_app/category/`).

## Pré-requisitos

- Ambiente rodando ([Instalação e execução](Comecando-Instalacao-e-Execucao)).
- Endpoints do recurso disponíveis no [terrano-backend](https://github.com/Sexteto-Fantastico/terrano-backend).

## Passos

```mermaid
flowchart LR
    A["1. api/recurso.ts"] --> B["2. -components/ (form, columns, filter-config)"]
    B --> C["3. index.tsx"]
    C --> D["4. new.tsx"]
    D --> E["5. edit.tsx"]
    E --> F["6. item no AppSidebar"]
```

### 1. Serviço em `src/api/`

Crie `src/api/<recurso>.ts` com tipos, `fetch*` paginado, `create*`, `update*`, `delete*` e `restore*`. Modelo: `src/api/product-categories.ts`.

```ts
export type ProductCategoryFilters = Filters<ProductCategoryQuery>;

export async function fetchProductCategories(filters: ProductCategoryFilters) {
  const response = await fetchPaginated<ProductCategory>("/product-categories", filters);
  return {
    ...response,
    result: response.result.map((c) => ({ ...c, isActive: !c.deletedAt })),
  };
}
```

### 2. Componentes locais em `-components/`

Em `src/pages/_app/<recurso>/-components/`:

- `<recurso>-form.tsx`: formulário com `<form id="...">` e `useCreateView().setIsSaving`.
- `<recurso>-table-columns.tsx`: fábrica `get<Recurso>TableColumns({ onEdit, onToggleActive })`.
- `<recurso>-filter-config.ts`: `DataTableFilterConfigItem[]`.

### 3. Listagem (`index.tsx`)

Declare a rota com permissão, filtros e título, e monte `DataView` + `DataTableFilterMenu` + `DataTable` + `DataTablePagination` (exemplo completo em [DataTable](Componentes-DataTable)):

```tsx
export const Route = createFileRoute("/_app/category/")({
  component: CategoryPage,
  beforeLoad: requirePermission("PRODUCT_CATEGORY", "read"),
  validateSearch: (): ProductCategoryFilters => ({}),
  head: () => ({ meta: [{ title: "Categorias" }] }),
});
```

### 4. Criação (`new.tsx`)

```tsx
export const Route = createFileRoute("/_app/category/new")({
  component: CategoryNewPage,
  head: () => ({ meta: [{ title: "Nova categoria" }] }),
});

// dentro do componente
<CreateView formId="category-form">
  <CategoryForm onSubmit={handleSubmit} />
  <FeedbackDialog {...feedback.props} />
</CreateView>
```

### 5. Edição (`edit.tsx`)

O id vem por search param validado com zod; o `CreateView` recebe `recordId`, `logEntity`, `active` e `onActiveChange`:

```tsx
export const Route = createFileRoute("/_app/category/edit")({
  component: CategoryEditComponent,
  validateSearch: z.object({ id: z.string().min(1) }),
  head: () => ({ meta: [{ title: "Editar categoria" }] }),
});
```

### 6. Menu lateral

Adicione o item em `MENU_DATA` (`src/components/app-sidebar.tsx`):

```tsx
{
  title: "Categoria",
  href: "/category",
  permission: { resource: "PRODUCT_CATEGORY", action: "read" },
},
```

> **Dica:** o arquivo `src/routeTree.gen.ts` é regenerado automaticamente ao rodar `npm run dev` ou `npm run build`; não o edite.

## Problemas comuns

- **Rota não aparece:** confira o caminho do arquivo e o string de `createFileRoute`; rode o `dev` para regenerar a árvore.
- **Título/breadcrumb errado:** falta o `head` na rota ([Layout e views](Componentes-Layout-e-Views)).
- **Botão Salvar não envia:** o `formId` do `CreateView` precisa ser igual ao `id` do `<form>`.

> **Atenção:** os padrões atuais têm dívidas (permissão ausente em `new`/`edit`, `as any` nos filtros, mutations duplicadas em cada `index.tsx`). Veja [Problemas conhecidos](PROBLEMAS) antes de copiar um trecho.

## Veja também

- [Estrutura de pastas](Arquitetura-Estrutura-de-Pastas)
- [Formulários e validação](Guia-Formularios-e-Validacao)
- [Roteamento](Arquitetura-Roteamento)
