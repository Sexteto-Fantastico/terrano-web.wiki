# Glossário

> **Objetivo:** termos do domínio (estoque e almoxarifado) e do projeto, como aparecem na interface e no código.

## Domínio

| Termo (UI) | Nome no código | Descrição |
| --- | --- | --- |
| Produto | `product`, recurso `PRODUCT` | Item controlado em estoque |
| Marca | `product-brand`, `PRODUCT_BRAND` | Marca do produto |
| Categoria | `product-category`, `PRODUCT_CATEGORY` | Classificação do produto; pode ter categoria pai (`parent`) |
| Unidade de Medida | `measurement-unit`, `MEASUREMENT_UNIT` | Unidade em que o produto é medido |
| Estoque (local) | `stock-location`, `STOCK_LOCATION` | Local físico/lógico onde os produtos ficam |
| Fornecedor | `supplier`, `SUPPLIER` | Origem das compras |
| Departamento | `department`, `DEPARTMENT` | Setor da organização (usuários podem gerir departamentos) |
| Compra | `purchase`, `PURCHASE` | Registro de aquisição |
| Entrada de Estoque | `movement-entry`, `MOVEMENT_ENTRY` | Movimentação que aumenta o estoque |
| Saída de Estoque | `movement-exit`, `MOVEMENT_EXIT` | Movimentação que reduz o estoque; também usada para devolução |
| Solicitação de Material / Requisição | `stock-requisition`, `MATERIAL_REQUESTER` | Pedido de material, com status e justificativas |
| Posicionamento de estoque | `stock-positioning`, `STOCK_POSITION` | Relatório da posição atual do estoque |
| Rastreamento de Produto | `product-tracking`, `PRODUCT_TRACE` | Histórico de movimentações e custo médio de um produto |
| Usuário | `user`, `USER` | Pessoa com acesso ao sistema |
| Perfil de Acesso | `access-profile` / `roles` | Conjunto de políticas de permissão |
| Dashboard | `DASHBOARD` | Indicadores gerais |

## Projeto

| Termo | Descrição |
| --- | --- |
| Soft delete | Exclusão lógica: o registro ganha `deletedAt`; o cliente expõe `isActive` e permite `restore` |
| `activeOnly` | Filtro que restringe a listagem a registros ativos |
| `mustResetPassword` | Indica que o usuário precisa definir uma nova senha (leva a `/define-password`) |
| `_app` / `_auth` | Grupos de rotas autenticadas e públicas |
| `-components/` | Pasta ignorada pelo router, usada para código local de uma rota |
| `CreateView` / `DataView` | Cascas de tela de formulário e de listagem |

## Veja também

- [Estrutura de pastas](Arquitetura-Estrutura-de-Pastas)
- [Referência: endpoints da API](Referencia-Endpoints-da-API)
