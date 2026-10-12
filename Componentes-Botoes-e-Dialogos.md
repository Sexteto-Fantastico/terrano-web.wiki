# Componentes: botões e diálogos

> **Objetivo:** documentar os botões de ação e os diálogos reutilizáveis próprios do projeto. Primitivos do shadcn/ui (`src/components/ui/*`) não são documentados aqui.

## Botões (`src/components/button/`)

Todos estendem `ButtonProps` do primitivo `ui/button` e repassam o restante das props.

| Componente | Props específicas | Padrões | Observações |
| --- | --- | --- | --- |
| `AddButton` | `to?: string`, `onClick` | `variant="default"` | Se `to` for informado, navega com `useNavigate`; senão chama `onClick`. Texto "Adicionar" |
| `SaveButton` | (só `ButtonProps`) | `variant="outline"`, `size="lg"` | Texto "Salvar", borda em `primary` |
| `CancelButton` | (só `ButtonProps`) | `variant="outline"`, `size="lg"` | Texto de cancelar |
| `ExportButton` | (só `ButtonProps`) | `variant="outline"` | Texto "Exportar" |
| `ImportButton` | (só `ButtonProps`) | `variant="outline"` | Texto "Importar" |
| `FilterButton` | `filters?: string[]` | `variant="outline"` | Destaca a borda quando há filtros aplicados |

```tsx
// src/pages/_app/category/index.tsx
<DataTableToolbar table={table}>
  <AddButton to="/category/new" />
</DataTableToolbar>
```

> **Atenção:** `ImportButton` e `FilterButton` não são usados em nenhuma tela; `ExportButton` só é usado em `src/pages/_app/user/index.tsx`. Veja [Problemas conhecidos](PROBLEMAS).

## ConfirmDialog

Arquivo: `src/components/ui/confirm-dialog.tsx`. Diálogo de confirmação (baseado em `AlertDialog`) com botão destrutivo.

| Prop | Tipo | Padrão |
| --- | --- | --- |
| `open` | `boolean` | (obrigatória) |
| `onOpenChange` | `(open: boolean) => void` | (obrigatória) |
| `title` | `string` | `"Você tem certeza?"` |
| `description` | `string` | `"Essa ação não pode ser desfeita."` |
| `confirmText` | `string` | `"Confirmar"` |
| `cancelText` | `string` | `"Cancelar"` |
| `onConfirm` | `() => void` | (obrigatória) |
| `isConfirming` | `boolean` | `false` (desabilita os botões e mostra "Confirmando...") |

```tsx
// src/components/views/create-view.tsx
<ConfirmDialog
  open={confirmCancelOpen}
  onOpenChange={setConfirmCancelOpen}
  title="Descartar alterações?"
  description="As informações preenchidas ainda não foram salvas e serão perdidas."
  confirmText="Sim, cancelar"
  cancelText="Continuar editando"
  onConfirm={() => {
    setConfirmCancelOpen(false);
    goBack();
  }}
/>
```

## FeedbackDialog e useFeedbackDialog

Arquivos: `src/components/ui/feedback-dialog.tsx` e `src/hooks/use-feedback-dialog.ts`. Diálogo de resultado (sucesso ou erro) com ícone.

| Prop | Tipo | Padrão |
| --- | --- | --- |
| `open` | `boolean` | (obrigatória) |
| `onOpenChange` | `(open: boolean) => void` | (obrigatória) |
| `variant` | `"success" \| "error"` | `"success"` |
| `title` | `string` | (obrigatória) |
| `description` | `string` | n/d |
| `actionText` | `string` | `"OK"` |
| `onAction` | `() => void` | n/d |

O hook devolve `success(title, onAction?, description?)`, `error(title, description?)` e `props` (para espalhar no componente). Padrão de uso nas telas `new`/`edit`:

```tsx
// src/pages/_app/category/new.tsx
const feedback = useFeedbackDialog();

const createMutation = useMutation({
  mutationFn: createProductCategory,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ["categories"] });
    feedback.success("Categoria criada com sucesso!", () =>
      navigate({ to: "/category" })
    );
  },
  onError: (error) => {
    feedback.error(getApiErrorMessage(error));
  },
});

// ...
<FeedbackDialog {...feedback.props} />
```

> **Dica:** passe a navegação como `onAction` de `success`, para o usuário voltar à listagem só depois de fechar o diálogo.

## Veja também

- [Componentes: layout e views](Componentes-Layout-e-Views)
- [Componentes: DataTable](Componentes-DataTable)
- [Camada de dados](Arquitetura-Camada-de-Dados)
