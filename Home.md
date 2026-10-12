# Terrano Web: documentação técnica

> **Objetivo:** reunir a documentação técnica do front-end do Terrano para quem vai manter, contribuir ou revisar o código.

O **terrano-web** é a interface web do sistema Terrano, voltada à gestão de estoque e almoxarifado (cadastros, entradas e saídas, requisições, relatórios e controle de acesso). O back-end fica em outro repositório: [terrano-backend](https://github.com/Sexteto-Fantastico/terrano-backend).

## Stack resumida

| Área | Tecnologia | Fonte |
| --- | --- | --- |
| UI | React 19.2 + TypeScript 5.9 (`strict`) | `package.json`, `tsconfig.app.json` |
| Build | Vite 7 + `@vitejs/plugin-react` | `vite.config.ts` |
| Pacotes | npm (`package-lock.json`), Node 24.13.1 | `.nvmrc`, `Dockerfile` |
| Roteamento | TanStack Router (rotas por arquivo, code splitting automático) | `vite.config.ts` |
| Dados | TanStack Query + axios | `src/lib/react-query.ts`, `src/lib/axios.ts` |
| Tabelas / formulários | TanStack Table / TanStack Form (+ zod) | `src/hooks/use-data-table.ts`, `src/pages/_auth/*` |
| Estilo | Tailwind CSS v4 + shadcn/ui (Radix) | `src/index.css`, `components.json` |
| Toasts | sonner | `src/app.tsx` |

## Como usar esta documentação

- **Primeira vez no projeto?** Comece por [Começando: instalação e execução](Comecando-Instalacao-e-Execucao) e depois [Arquitetura: visão geral](Arquitetura-Visao-Geral).
- **Vai criar uma tela?** Leia [Guia: como criar uma nova tela](Guia-Como-Criar-Nova-Tela).
- **Vai abrir um PR?** Leia [Contribuindo](Contribuindo) e confira [Problemas conhecidos](PROBLEMAS).

## Índice

| Seção | Páginas |
| --- | --- |
| Começando | [Instalação e execução](Comecando-Instalacao-e-Execucao) |
| Arquitetura | [Visão geral](Arquitetura-Visao-Geral), [Estrutura de pastas](Arquitetura-Estrutura-de-Pastas), [Roteamento](Arquitetura-Roteamento), [Gerenciamento de estado](Arquitetura-Gerenciamento-de-Estado), [Camada de dados](Arquitetura-Camada-de-Dados), [Autenticação e permissões](Arquitetura-Autenticacao-e-Permissoes) |
| Componentes | [Botões e diálogos](Componentes-Botoes-e-Dialogos), [DataTable](Componentes-DataTable), [Layout e views](Componentes-Layout-e-Views) |
| Guias | [Hooks e utilitários](Hooks-e-Utilitarios), [Formulários e validação](Guia-Formularios-e-Validacao), [Estilização e tema](Guia-Estilizacao-e-Tema), [Testes](Guia-Testes), [Como criar uma nova tela](Guia-Como-Criar-Nova-Tela) |
| Referência | [Endpoints da API](Referencia-Endpoints-da-API), [Variáveis de ambiente](Referencia-Variaveis-de-Ambiente) |
| Operação | [Build e deploy](Build-e-Deploy), [Solução de problemas](Solucao-de-Problemas) |
| Projeto | [Contribuindo](Contribuindo), [Decisões de arquitetura](Decisoes-de-Arquitetura), [Dívida técnica e melhorias](Divida-Tecnica-e-Melhorias), [Problemas conhecidos](PROBLEMAS), [Glossário](Glossario) |

> **Atenção:** itens marcados como **"a confirmar"** não estão explicados no código ou na configuração e aguardam confirmação do time.
