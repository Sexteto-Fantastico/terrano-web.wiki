# Arquitetura: camada de dados

> **Objetivo:** documentar o cliente HTTP, os serviços em `src/api/`, os interceptors e o tratamento de erros.

## Cliente HTTP

`src/lib/axios.ts` cria uma instância única com `baseURL` vinda de `env.VITE_API_BASE_URL`. O token e o callback de 401 são injetados pelo `AuthProvider`, para o módulo não depender do React:

```ts
// src/lib/axios.ts
api.interceptors.request.use((config) => {
  const token = getAuthToken?.();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      onUnauthorized?.();
    }
    throw error;
  }
);
```

```mermaid
sequenceDiagram
    participant UI as Página
    participant S as src/api/*
    participant Ax as axios (interceptors)
    participant B as Back-end
    UI->>S: useQuery / useMutation
    S->>Ax: api.get / post / put / patch / delete
    Ax->>B: Authorization: Bearer token
    alt 401
        B-->>Ax: 401
        Ax->>Ax: onUnauthorized (logout)
    else sucesso
        B-->>S: dados
        S-->>UI: dados tipados
    end
```

## Serviços (`src/api/`)

Um arquivo por recurso, exportando funções e tipos de DTO. Exemplo do padrão (reduzido) de `src/api/product-categories.ts`:

```ts
export type ProductCategoryFilters = Filters<ProductCategoryQuery>;

export async function fetchProductCategories(
  filters: ProductCategoryFilters
): Promise<PaginatedData<ProductCategory>> {
  const response = await fetchPaginated<ProductCategory>("/product-categories", filters);
  return {
    ...response,
    result: response.result.map((category) => ({
      ...category,
      isActive: !category.deletedAt,
    })),
  };
}

export async function restoreProductCategory(id: number): Promise<ProductCategory> {
  const { data } = await api.patch<ProductCategory>(`/product-categories/${id}/restore`);
  return data;
}
```

> **Observação:** os serviços convertem `deletedAt` em `isActive` no cliente (soft delete). A lista de recursos está em [Endpoints da API](Referencia-Endpoints-da-API).

### Paginação

`fetchPaginated` (`src/lib/pagination.ts`) converte `pageIndex` (0-based na UI) para 1-based na API e lê o total no header `x-total-count`; sem o header, usa `data.length`:

```ts
// src/lib/pagination.ts
const totalCount = response.headers["x-total-count"];
return {
  result: response.data,
  rowCount: totalCount ? Number(totalCount) : response.data.length,
};
```

## Tratamento de erros

| Situação | Tratamento | Onde |
| --- | --- | --- |
| 401 | `logout()` (recarrega em `/sign-in`) | interceptor de resposta |
| Mutation com erro do axios | `toast.error(getApiErrorMessage(error))` | `mutations.onError` em `src/lib/react-query.ts` |
| Query falhando | até 3 retries; depois um toast único de lentidão | `queries.retry` |
| Erro em `new`/`edit` | `feedback.error(...)` abre o `FeedbackDialog` | páginas `new.tsx`/`edit.tsx` |

`getApiErrorMessage` (`src/lib/errors.ts`) lê `response.data.message` e usa o fallback `"Erro ao processar operação!"`.

> **Atenção:** nas telas `new`/`edit`, o erro de mutation aparece tanto no toast global quanto no `FeedbackDialog`. Veja [Problemas conhecidos](PROBLEMAS).

## Renovação de token

**Não há refresh token.** O token expirado é descartado na inicialização do `AuthProvider` e um 401 faz logout. Motivação: **a confirmar** ([Decisões de arquitetura](Decisoes-de-Arquitetura)).

## Veja também

- [Autenticação e permissões](Arquitetura-Autenticacao-e-Permissoes)
- [Gerenciamento de estado](Arquitetura-Gerenciamento-de-Estado)
- [Referência: endpoints da API](Referencia-Endpoints-da-API)
