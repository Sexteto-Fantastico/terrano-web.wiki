# Arquitetura: visão geral

> **Objetivo:** apresentar as camadas da aplicação, a árvore de providers e o fluxo de inicialização.

## Camadas

```mermaid
flowchart TD
    P["pages/ (rotas por arquivo)"] --> C["components/ (views, tabelas, botões, ui)"]
    P --> H["hooks/"]
    C --> H
    H --> L["lib/ (axios, react-query, permissões, filtros)"]
    P --> A["api/ (um arquivo por recurso)"]
    A --> L
    L --> B[("terrano-backend")]
    X["context/auth-context.tsx"] --> L
    P --> X
```

- **pages:** cada arquivo é uma rota (TanStack Router). Contém a orquestração de queries e mutations.
- **components:** peças reutilizáveis (veja [Componentes](Componentes-DataTable)).
- **api:** funções que chamam o back-end e declaram os tipos (DTOs).
- **lib/hooks:** infraestrutura (cliente HTTP, cache, filtros, permissões).
- **context:** sessão do usuário (`AuthContext`).

## Árvore de providers

```mermaid
flowchart TD
    Q[QueryClientProvider] --> T[TooltipProvider]
    T --> A[AuthProvider]
    A --> I["InnerApp: RouterContextProvider + RouterProvider"]
    A --> S["Toaster (sonner)"]
```

```tsx
// src/app.tsx
export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <TooltipProvider>
        <AuthProvider>
          <InnerApp />
          <Toaster />
        </AuthProvider>
      </TooltipProvider>
    </QueryClientProvider>
  );
}
```

`src/main.tsx` renderiza `<App />` dentro de `StrictMode`. O `InnerApp` injeta o valor de `useAuth()` no contexto do router:

```tsx
// src/app.tsx
const router = createRouter({
  routeTree,
  context: { queryClient, auth: undefined! },
  defaultPreload: "intent",
  defaultPreloadStaleTime: 0,
});
```

## Fluxo de inicialização

```mermaid
sequenceDiagram
    participant M as main.tsx
    participant Au as AuthProvider
    participant R as Router (beforeLoad)
    participant API as Back-end
    M->>Au: monta App
    Au->>Au: lê token e expiração do localStorage
    alt token válido
        Au->>API: GET /auth/me e permissões (em paralelo)
        API-->>Au: usuário + permissões
    else sem token ou expirado
        Au->>Au: limpa storage
    end
    R->>R: _app: sem token vai para /sign-in
    R->>R: mustResetPassword vai para /define-password
```

> **Atenção:** o `beforeLoad` de `_app` consulta apenas o `token`; o carregamento de usuário e permissões acontece em paralelo, em um `useEffect` do `AuthProvider`. Detalhes em [Autenticação e permissões](Arquitetura-Autenticacao-e-Permissoes).

## Decisões observáveis

Veja [Decisões de arquitetura](Decisoes-de-Arquitetura).

## Veja também

- [Estrutura de pastas](Arquitetura-Estrutura-de-Pastas)
- [Roteamento](Arquitetura-Roteamento)
- [Camada de dados](Arquitetura-Camada-de-Dados)
