# Arquitetura: roteamento

> **Objetivo:** documentar o mapa de rotas, os layouts, a proteção de rotas e o code splitting.

## Biblioteca e configuração

O projeto usa o **TanStack Router** com rotas baseadas em arquivos. A configuração está no plugin do Vite:

```ts
// vite.config.ts
tanstackRouter({
  target: "react",
  autoCodeSplitting: true,
  routesDirectory: "src/pages",
  generatedRouteTree: "./src/routeTree.gen.ts",
  routeToken: "layout",
}),
```

- **Lazy loading:** vem do `autoCodeSplitting: true` (não há `React.lazy` manual).
- **Preload:** `defaultPreload: "intent"` em `src/app.tsx`.
- **404:** `notFoundComponent: NotFound` em `src/pages/__root.tsx`.

## Mapa de rotas

| Grupo | Rotas |
| --- | --- |
| `_auth` (públicas) | `/sign-in`, `/forgot-password`, `/reset-password`, `/check-email`, `/define-password`, `/unauthorized` |
| `_app` (autenticadas) | `/`, `/dashboard` |
| Cadastros (index/new/edit) | `/product`, `/product-brand`, `/category`, `/unit`, `/stock-location`, `/supplier`, `/department` |
| Transações | `/purchase` (index/new/edit), `/stock-in` (index, new, `$id`), `/stock-out` (index, new), `/stock-requisition` (index/new/edit) |
| Relatórios | `/stock-positioning`, `/product-tracking` |
| Controle de acesso | `/user`, `/access-profile` (index/new/edit) |

## Layouts e guards de sessão

```mermaid
flowchart TD
    Root["__root.tsx (notFoundComponent)"] --> Auth["_auth/layout.tsx"]
    Root --> App["_app/layout.tsx"]
    Auth -->|"token e sem mustResetPassword"| Home["redirect para /"]
    App -->|"sem token"| SI["redirect para /sign-in"]
    App -->|"mustResetPassword"| DP["redirect para /define-password"]
    App -->|"ok"| Out["SidebarProvider + AppSidebar + Outlet"]
```

```tsx
// src/pages/_app/layout.tsx
export const Route = createFileRoute("/_app")({
  beforeLoad: ({ context }) => {
    if (!context.auth.token) {
      throw redirect({ to: "/sign-in" });
    }
    if (context.auth.mustResetPassword) {
      throw redirect({ to: "/define-password" });
    }
  },
  component: RouteComponent,
});
```

## Proteção por permissão

`requirePermission(resource, action)` (`src/lib/route-guard.ts`) é usado no `beforeLoad` da listagem:

```tsx
// src/pages/_app/category/index.tsx
export const Route = createFileRoute("/_app/category/")({
  component: CategoryPage,
  beforeLoad: requirePermission("PRODUCT_CATEGORY", "read"),
  validateSearch: (): ProductCategoryFilters => ({}),
  head: () => ({ meta: [{ title: "Categorias" }] }),
});
```

Se `context.auth.can(...)` for falso, redireciona para `/`.

> **Atenção:** o guard está aplicado nos `index.tsx` de `access-profile`, `category`, `department`, `product`, `product-brand`, `product-tracking`, `purchase`, `stock-location`, `stock-positioning`, `stock-requisition`, `supplier`, `unit` e `user`, e em `dashboard.tsx`. **Não** está em `stock-in`, `stock-out` nem nas rotas `new`/`edit`. Veja [Problemas conhecidos](PROBLEMAS).

## Search params

- Filtros de listagem vivem na URL (veja [Gerenciamento de estado](Arquitetura-Gerenciamento-de-Estado)).
- Rotas `edit` validam o id com zod:

```tsx
// src/pages/_app/category/edit.tsx
validateSearch: z.object({ id: z.string().min(1) }),
```

## Veja também

- [Autenticação e permissões](Arquitetura-Autenticacao-e-Permissoes)
- [Guia: como criar uma nova tela](Guia-Como-Criar-Nova-Tela)
- [Componentes: layout e views](Componentes-Layout-e-Views)
