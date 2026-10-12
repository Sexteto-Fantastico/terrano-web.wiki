# Começando: instalação e execução

> **Objetivo:** colocar o front-end rodando localmente.

## Pré-requisitos

| Item | Versão | Fonte |
| --- | --- | --- |
| Node.js | 24.13.1 | `.nvmrc`, `Dockerfile` |
| npm | o que acompanha o Node | `package-lock.json` |
| Back-end | rodando e acessível | [terrano-backend](https://github.com/Sexteto-Fantastico/terrano-backend) |

> **Dica:** com `nvm`, rode `nvm use` na raiz para adotar a versão do `.nvmrc`.

## Instalação

```bash
git clone https://github.com/Sexteto-Fantastico/terrano-web.git
cd terrano-web
npm install
```

## Variáveis de ambiente

Há uma única variável, `VITE_API_BASE_URL`, validada na inicialização (veja [Variáveis de ambiente](Referencia-Variaveis-de-Ambiente)). Crie um `.env` a partir do exemplo:

```bash
cp .env.example .env
```

```bash
# .env.example
VITE_API_BASE_URL=http://localhost:3000/api
```

> **Atenção:** o `.env` está no `.gitignore`. Sem a variável, a aplicação falha ao iniciar, porque `src/env.ts` valida o valor com zod.

## Scripts

Definidos em `package.json`:

| Script | Comando | Descrição |
| --- | --- | --- |
| `npm run dev` | `vite` | Servidor de desenvolvimento |
| `npm run build` | `tsc -b && vite build` | Checagem de tipos e build de produção (`dist/`) |
| `npm run lint` | `eslint .` | Lint |
| `npm run format` | `prettier --write .` | Formata o projeto |
| `npm run preview` | `vite preview` | Serve o build localmente |

Não há script de teste (veja [Testes](Guia-Testes)).

## Rodando localmente

```bash
npm run dev
```

O Vite exibe a URL no terminal. O arquivo `src/routeTree.gen.ts` é gerado automaticamente pelo plugin do TanStack Router ao subir o servidor ou ao fazer o build.

## Docker

```bash
docker build -t terrano-web .
docker run -p 8080:80 terrano-web
```

Detalhes e ressalvas em [Build e deploy](Build-e-Deploy).

## Veja também

- [Arquitetura: visão geral](Arquitetura-Visao-Geral)
- [Variáveis de ambiente](Referencia-Variaveis-de-Ambiente)
- [Solução de problemas](Solucao-de-Problemas)
