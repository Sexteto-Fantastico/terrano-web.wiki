# Componentes: layout e views

> **Objetivo:** documentar os componentes que estruturam as telas: layouts de rota, sidebar, header e as views de listagem e formulário.

## Layouts de rota

| Arquivo | Função |
| --- | --- |
| `src/pages/_app/layout.tsx` | Guard de sessão; renderiza `SidebarProvider` + `AppSidebar` + `SidebarInset` com `<Outlet />` |
| `src/pages/_auth/layout.tsx` | Grid de duas colunas: aside com a marca "Terrano" (visível a partir de `md`) e o formulário à direita |

Veja o guard em [Roteamento](Arquitetura-Roteamento).

## DataView

`src/components/views/data-view.tsx`: casca das listagens (cabeçalho + área rolável).

| Prop | Tipo | Descrição |
| --- | --- | --- |
| `children` | `ReactNode` | Conteúdo (filtros, tabela, paginação) |
| `headerActions` | `ReactNode` | Ações exibidas ao lado do título |

```tsx
// src/components/views/data-view.tsx
<div className="flex h-screen flex-col">
  <div className="px-4 pt-4">
    <Header children={headerActions} />
    <Separator className="mt-4" />
  </div>
  <div className="flex-1 overflow-auto p-4 sm:p-6 lg:p-8">{children}</div>
</div>
```

## CreateView

`src/components/views/create-view.tsx`: casca das telas de criação e edição, com cabeçalho, rodapé (Cancelar/Salvar), switch "Ativo" opcional e log de auditoria opcional.

| Prop | Tipo | Descrição |
| --- | --- | --- |
| `formId` | `string` | `id` do `<form>`; o botão Salvar usa `type="submit" form={formId}` |
| `children` | `ReactNode` | O formulário |
| `recordId` | `number` | Id do registro (habilita o log junto com `logEntity`) |
| `logEntity` | `LogEntity` | Entidade para `RecordLogDialog` |
| `active` | `boolean` | Valor do switch "Ativo" |
| `onActiveChange` | `(value: boolean) => void` | Se informado, exibe o switch |

O hook `useCreateView()` (só válido dentro de `CreateView`) expõe `{ goBack, isSaving, setIsSaving }`. Os formulários usam `setIsSaving` para desabilitar o botão Salvar:

```tsx
// src/pages/_app/category/-components/category-form.tsx (reduzido)
const { setIsSaving } = useCreateView();
// ...
try {
  setIsSaving(true);
  await onSubmit({ name: name.trim(), /* ... */ });
} finally {
  setIsSaving(false);
}
```

Cancelar abre um `ConfirmDialog` ("Descartar alterações?") e, ao confirmar, volta no histórico (`router.history.back()`).

## RecordLogDialog

`src/components/views/record-log-dialog.tsx`: diálogo com o histórico de auditoria de um registro. Props: `entity: LogEntity`, `recordId: number`. Os dados vêm de `fetchRecordLogs` (`src/api/system-logs.ts`).

## Header

`src/components/header.tsx`: mostra o título da página e o breadcrumb, **lidos do `head().meta[0].title`** das rotas correspondentes; se não houver título, usa o último segmento do caminho. Por isso toda rota deve declarar o `head`:

```tsx
head: () => ({ meta: [{ title: "Categorias" }] }),
```

## AppSidebar

`src/components/app-sidebar.tsx`: menu lateral declarado em `MENU_DATA` (grupos Cadastros, Transações, Requisições, Relatórios, Controle de Acesso e Notificações). Cada item tem `title`, `href` e `permission?: { resource, action }`; itens sem permissão do usuário são ocultados. Inclui filtro de busca, grupos colapsáveis, upload de avatar e logout.

> **Dica:** para incluir uma tela no menu, adicione um item em `MENU_DATA` com a permissão correspondente.

## NotFound e Unauthorized

- `NotFound` (`src/components/not-found.tsx`): usado como `notFoundComponent` da raiz.
- `Unauthorized` (`src/components/unauthorized.tsx`): props `title`, `message`, `showLoginButton`.

> **Atenção:** `Unauthorized` linka para `/auth/sign-in`, mas a rota existente é `/sign-in`. Veja [Problemas conhecidos](PROBLEMAS).

## Veja também

- [Componentes: DataTable](Componentes-DataTable)
- [Componentes: botões e diálogos](Componentes-Botoes-e-Dialogos)
- [Guia: como criar uma nova tela](Guia-Como-Criar-Nova-Tela)
