# Arquitetura: estrutura de pastas

> **Objetivo:** explicar a organização do código e as convenções de nomenclatura.

## Árvore comentada

```text
src/
├── main.tsx               # entrada: createRoot + StrictMode
├── app.tsx                # providers e router
├── routeTree.gen.ts       # GERADO pelo plugin do TanStack Router (não editar)
├── env.ts / env.d.ts      # validação (zod) e tipagem das variáveis de ambiente
├── index.css              # Tailwind v4, tokens de tema
├── api/                   # um arquivo por recurso (funções + DTOs)
├── components/
│   ├── app-sidebar.tsx, header.tsx, not-found.tsx, unauthorized.tsx
│   ├── button/            # AddButton, SaveButton, CancelButton, ExportButton...
│   ├── ui/                # shadcn/ui + confirm-dialog, feedback-dialog
│   │   └── data-table/    # DataTable, toolbar, filtros, paginação
│   └── views/             # CreateView, DataView, RecordLogDialog
├── context/               # auth-context.tsx
├── hooks/                 # use-auth, use-data-table, use-filters, use-feedback-dialog, use-mobile
├── lib/                   # axios, react-query, errors, permissions, route-guard, filters, pagination, export, utils
├── pages/                 # rotas por arquivo
│   ├── __root.tsx
│   ├── _auth/             # telas públicas (sign-in, forgot-password...)
│   └── _app/              # telas autenticadas, uma pasta por recurso
└── utils/                 # format-cnpj, format-currency, format-date, format-number, format-percentage, format-phone
```

Alias: `@/*` aponta para `src/*` (`vite.config.ts` e `tsconfig.app.json`).

## Organização

A estrutura é **híbrida**: por tipo na camada compartilhada (`components`, `hooks`, `lib`, `api`) e por recurso em `pages/_app/<recurso>/`.

## Módulo CRUD padrão

```mermaid
flowchart TD
    R["pages/_app/recurso/"] --> I["index.tsx (listagem)"]
    R --> N["new.tsx (criação)"]
    R --> E["edit.tsx (edição)"]
    R --> C["-components/"]
    C --> F["recurso-form.tsx"]
    C --> T["recurso-table-columns.tsx"]
    C --> FC["recurso-filter-config.ts"]
    I --> API["api/recurso.ts"]
```

Exemplo real: `src/pages/_app/category/` contém `index.tsx`, `new.tsx`, `edit.tsx` e `-components/{category-form.tsx, category-table-columns.tsx, category-filter-config.ts}`.

## Convenções observadas

- Nomes de arquivos e pastas em **kebab-case**.
- Pastas com prefixo `-` (como `-components/`) são ignoradas pelo router, então podem guardar código de apoio dentro de `pages/`.
- Layouts usam o token `layout` (`routeToken: "layout"` em `vite.config.ts`): `pages/_app/layout.tsx` e `pages/_auth/layout.tsx`.
- Rotas `edit` recebem o id por **search param** (`?id=...`).
- Títulos de página vêm de `head: () => ({ meta: [{ title: "..." }] })` na rota.

> **Atenção:** `src/components/providers.tsx` existe, mas está vazio e não é importado (veja [Problemas conhecidos](PROBLEMAS)).

## Veja também

- [Roteamento](Arquitetura-Roteamento)
- [Guia: como criar uma nova tela](Guia-Como-Criar-Nova-Tela)
