# Build e deploy

> **Objetivo:** documentar como gerar o build e a imagem Docker, e o que não está definido no repositório.

## Build

```bash
npm run build   # tsc -b && vite build, saída em dist/
npm run preview # serve dist/ localmente
```

O build falha se houver erro de tipos (`tsc -b`) ou se `VITE_API_BASE_URL` for inválida/ausente (veja [Variáveis de ambiente](Referencia-Variaveis-de-Ambiente)). O `vite.config.ts` não tem `base`, `server` nem `build` customizados.

## Docker

```mermaid
flowchart LR
    S1["Estágio build: node:24.13.1-alpine3.22"] -->|"npm install, COPY ., npm run build"| D["/app/dist"]
    D -->|"COPY --from=build"| S2["Estágio production: nginx:stable-alpine"]
    S2 --> P["porta 80"]
```

```dockerfile
# Dockerfile
FROM node:24.13.1-alpine3.22 AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:stable-alpine AS production
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

## Pontos de atenção do Dockerfile

| Ponto | Detalhe |
| --- | --- |
| `VITE_API_BASE_URL` | Não é passada por `ARG`/`ENV`; o build depende de um `.env` presente no contexto (o `.dockerignore` não exclui `.env`) |
| nginx | Sem configuração própria: sem fallback de SPA (`try_files ... /index.html`), então atualizar uma rota profunda pode retornar 404 |
| Instalação | `npm install` em vez de `npm ci` |

Veja também [Problemas conhecidos](PROBLEMAS) e [Solução de problemas](Solucao-de-Problemas).

## Ambientes, CI/CD e hospedagem

Não há pipeline de CI/CD (`.github/`), arquivos `.env.*` por ambiente nem proxy no repositório. **A confirmar:** ambientes existentes (dev/homologação/produção), onde a imagem é publicada, como `VITE_API_BASE_URL` chega ao build em produção.

## Veja também

- [Instalação e execução](Comecando-Instalacao-e-Execucao)
- [Contribuindo](Contribuindo)
