# Arquitetura: autenticação e permissões

> **Objetivo:** descrever o fluxo de sessão, o armazenamento do token e o controle de permissões na interface.

## Fluxo de login e logout

```mermaid
sequenceDiagram
    participant U as Usuário
    participant SI as sign-in.tsx
    participant API as /auth/login
    participant Au as AuthProvider
    U->>SI: email + senha (validados com zod)
    SI->>API: login(values)
    API-->>SI: token, expiresAt, mustResetPassword
    SI->>Au: setToken + setMustResetPassword
    alt mustResetPassword
        SI->>U: navega para /define-password
    else
        SI->>U: navega para /
    end
    Note over Au: token no estado muda, então useEffect busca getMe e permissões
    Note over Au: 401 em qualquer request chama logout, que recarrega em /sign-in
```

Outras telas públicas: `forgot-password`, `reset-password`, `check-email`, `define-password` (em `src/pages/_auth/`). As funções ficam em `src/api/auth.ts`.

## Armazenamento da sessão

O token fica no `localStorage`, com data de expiração:

```tsx
// src/context/auth-context.tsx
const STORAGE_KEY = "terrano_auth_token";
const EXPIRES_AT_KEY = "terrano_auth_expires_at";
```

A expiração é conferida **somente na inicialização** do estado (`Date.now() < expiresAtMs`); caso contrário, as chaves são removidas.

## Carga do usuário e permissões

```tsx
// src/context/auth-context.tsx (reduzido)
const [user, permissionsData] = await Promise.all([
  getMe(),
  getMyPermissions().catch(() => null),
]);
setUserState(user);
setMustResetPassword(user.requiresPasswordReset ?? false);
setPermissionsState(flattenPermissions(permissionsData ?? undefined));
```

- Se `getMe()` falha, executa `logout()`.
- Se só as permissões falham, o mapa fica vazio (o usuário perde acesso a tudo, sem aviso).

## Logout

```tsx
const logout = useCallback(() => {
  setIsLoggingOut(true);
  setToken(null);
  setUserState(null);
  setPermissionsState(null);
  setMustResetPassword(false);
  window.location.href = "/sign-in";
}, [setToken, setUserState, setMustResetPassword]);
```

O redirecionamento usa `window.location.href` (recarga completa). Se é intencional: **a confirmar**.

## Permissões

A API devolve as permissões aninhadas; `flattenPermissions` (`src/lib/permissions.ts`) converte para `Record<RECURSO_EM_MAIUSCULAS, string[]>` com as ações em minúsculas:

```ts
export function can(permissions, resource, action): boolean {
  if (!permissions) return false;
  const actions = permissions[resource];
  if (!actions) return false;
  return actions.includes(action);
}
```

Exemplos de recursos usados no código: `PRODUCT`, `PRODUCT_CATEGORY`, `MOVEMENT_ENTRY`, `MATERIAL_REQUESTER`, `STOCK_POSITION`, `PRODUCT_TRACE`, `DASHBOARD`.

### Onde as permissões são aplicadas

| Ponto | Mecanismo |
| --- | --- |
| Rota (listagens) | `beforeLoad: requirePermission("RECURSO", "read")` ([Roteamento](Arquitetura-Roteamento)) |
| Menu lateral | cada item de `MENU_DATA` em `src/components/app-sidebar.tsx` tem `permission: { resource, action }` e é filtrado por `canAccess` |
| Componentes | `useAuth().can(resource, action)` está disponível; não há uso dele em botões ou ações de página |

```tsx
// src/components/app-sidebar.tsx
{
  title: "Categoria",
  href: "/category",
  permission: { resource: "PRODUCT_CATEGORY", action: "read" },
},
```

> **Atenção:** as ações de escrita (criar, editar, excluir) não são verificadas na UI nem nas rotas `new`/`edit`; a proteção real depende do back-end. Veja [Problemas conhecidos](PROBLEMAS).

## Veja também

- [Camada de dados](Arquitetura-Camada-de-Dados)
- [Roteamento](Arquitetura-Roteamento)
- [Componentes: layout e views](Componentes-Layout-e-Views)
