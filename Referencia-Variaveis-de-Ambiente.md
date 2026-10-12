# Referência: variáveis de ambiente

> **Objetivo:** listar as variáveis de ambiente consumidas pelo front-end.

| Nome | Finalidade | Obrigatória | Exemplo (fictício) |
| --- | --- | --- | --- |
| `VITE_API_BASE_URL` | URL base da API do back-end, usada como `baseURL` do axios | Sim | `http://localhost:3000/api` |

## Validação

A variável é validada com zod na importação de `src/env.ts`:

```ts
// src/env.ts
import { z } from "zod";

export const envSchema = z.object({
  VITE_API_BASE_URL: z.url("URL da API inválida"),
});

export const env = envSchema.parse(import.meta.env);
```

Uso em `src/lib/axios.ts`:

```ts
const api = axios.create({
  baseURL: env.VITE_API_BASE_URL,
});
```

## Observações

- Como o Vite embute as variáveis `VITE_*` **no build**, o valor é definido em tempo de build, não de execução.
- `src/components/app-sidebar.tsx` também lê `import.meta.env` diretamente, sem passar por `env.ts` (veja [Problemas conhecidos](PROBLEMAS)).
- Não existem arquivos `.env.*` por ambiente nem configuração de proxy no repositório.

## Veja também

- [Começando: instalação e execução](Comecando-Instalacao-e-Execucao)
- [Build e deploy](Build-e-Deploy)
