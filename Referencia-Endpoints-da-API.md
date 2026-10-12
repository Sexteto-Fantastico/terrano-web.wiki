# Referência: endpoints da API

> **Objetivo:** indicar onde o front-end consome a API. Métodos, rotas e contratos são mantidos no back-end.

A documentação e o código da API estão em **[terrano-backend](https://github.com/Sexteto-Fantastico/terrano-backend)**. Esta página não replica os contratos para evitar divergência.

## Onde ficam as chamadas

Todas as chamadas passam pela instância `api` de `src/lib/axios.ts` e ficam em `src/api/`, um arquivo por domínio:

| Domínio | Arquivo |
| --- | --- |
| Autenticação | `src/api/auth.ts` |
| Usuários | `src/api/users.ts` |
| Perfis de acesso e políticas | `src/api/roles.ts` |
| Departamentos | `src/api/departments.ts` |
| Marcas de produto | `src/api/product-brands.ts` |
| Categorias de produto | `src/api/product-categories.ts` |
| Produtos | `src/api/products.ts` |
| Unidades de medida | `src/api/measurement-units.ts` |
| Locais de estoque | `src/api/stock-locations.ts` |
| Fornecedores | `src/api/suppliers.ts` |
| Compras | `src/api/purchases.ts` |
| Entradas de estoque | `src/api/movement-entry.ts` |
| Saídas de estoque | `src/api/movement-exit.ts` |
| Requisições de material | `src/api/stock-requisition.ts` e `src/api/stock-requisitions.ts` |
| Posicionamento de estoque | `src/api/stock-positioning.ts` |
| Rastreamento de produto | `src/api/product-tracking.ts` |
| Resumo (home/dashboard) | `src/api/home.ts` |
| Logs de auditoria | `src/api/system-logs.ts` |

## Convenções observadas no consumo

- **Autenticação:** header `Authorization: Bearer <token>` (interceptor).
- **Listagens paginadas:** query `pageIndex` (1-based), `pageSize` e `sortBy` (`campo.asc|desc`) mais filtros; o total vem no header `x-total-count` (`src/lib/pagination.ts`).
- **Soft delete:** `deletedAt` é convertido em `isActive` no cliente; há operações de `restore`.

> **Atenção:** o domínio de requisições está dividido em dois arquivos (`stock-requisition.ts` e `stock-requisitions.ts`); qual é o canônico: **a confirmar**.

## Veja também

- [Camada de dados](Arquitetura-Camada-de-Dados)
- [Variáveis de ambiente](Referencia-Variaveis-de-Ambiente)
