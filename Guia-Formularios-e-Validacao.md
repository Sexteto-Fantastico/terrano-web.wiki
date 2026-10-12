# Guia: formulários e validação

> **Objetivo:** explicar as duas abordagens de formulário presentes no código e quando cada uma aparece.

> **Atenção:** o projeto tem **dois padrões coexistindo**. Motivo e plano de padronização: **a confirmar** ([Decisões de arquitetura](Decisoes-de-Arquitetura)).

| Padrão | Onde | Validação |
| --- | --- | --- |
| TanStack Form + zod | Telas de autenticação (`src/pages/_auth/*`) | Schema zod em `validators.onSubmit` |
| `useState` por campo | Formulários de CRUD (`pages/_app/*/-components/*-form.tsx`) | Sem schema; `trim()` e conversões manuais |

## TanStack Form + zod (telas de auth)

```tsx
// src/pages/_auth/sign-in.tsx
const signInSchema = z.object({
  email: z.email("Email inválido"),
  password: z.string().min(8, "A senha deve ter pelo menos 8 caracteres"),
});

const signInForm = useForm({
  defaultValues: { email: "", password: "" },
  validators: { onSubmit: signInSchema },
  onSubmit: async ({ value }) => { /* login */ },
});
```

Cada campo usa `<signInForm.Field name="...">`, `aria-invalid` e `<FieldError errors={field.state.meta.errors} />`:

```tsx
<Input
  id={field.name}
  value={field.state.value}
  onBlur={field.handleBlur}
  onChange={(e) => field.handleChange(e.target.value)}
  aria-invalid={field.state.meta.errors.length > 0}
/>
<FieldError errors={field.state.meta.errors} />
```

## useState (CRUDs)

O formulário recebe valores iniciais e `onSubmit`, e usa `useCreateView().setIsSaving` ([Layout e views](Componentes-Layout-e-Views)):

```tsx
// src/pages/_app/category/-components/category-form.tsx (reduzido)
export type CategoryFormValues = {
  name: string;
  description?: string;
  parentId?: number | null;
};

async function handleSubmit(event: FormEvent<HTMLFormElement>) {
  event.preventDefault();
  event.stopPropagation();
  const parsedParentId = parentId.trim() === "" ? null : Number(parentId);
  if (parsedParentId !== null && isNaN(parsedParentId)) return;
  try {
    setIsSaving(true);
    await onSubmit({ name: name.trim(), description: description.trim() || undefined, parentId: parsedParentId });
  } finally {
    setIsSaving(false);
  }
}
```

O `<form id="category-form">` precisa ter o mesmo `id` passado como `formId` ao `CreateView`.

> **Atenção:** nesse padrão não há mensagens de erro por campo; a validação real vem do back-end e é exibida pelo `FeedbackDialog`.

## Erros de submit

Nas telas `new`/`edit`: `onError: (error) => feedback.error(getApiErrorMessage(error))`. Em `sign-in.tsx` o `catch` usa `error.message` do axios em vez de `getApiErrorMessage` (veja [Problemas conhecidos](PROBLEMAS)).

## Zod no projeto

Além de formulários, o zod valida `env.ts` e os search params das rotas `edit` (`z.object({ id: z.string().min(1) })`).

## Veja também

- [Guia: como criar uma nova tela](Guia-Como-Criar-Nova-Tela)
- [Camada de dados](Arquitetura-Camada-de-Dados)
