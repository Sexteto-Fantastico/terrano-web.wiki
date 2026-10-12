# Solução de problemas

> **Objetivo:** erros comuns de setup e execução, com causa e solução.

| Sintoma | Causa provável | Solução |
| --- | --- | --- |
| Tela branca / erro "URL da API inválida" ao iniciar | `VITE_API_BASE_URL` ausente ou inválida (validação zod em `src/env.ts`) | Crie `.env` a partir de `.env.example` e reinicie o `npm run dev` ([Variáveis de ambiente](Referencia-Variaveis-de-Ambiente)) |
| Mudei o `.env` e nada mudou | O Vite lê as variáveis ao iniciar/buildar | Reinicie o servidor ou refaça o build |
| Requests falham / CORS | Back-end fora do ar ou URL errada | Confirme o [terrano-backend](https://github.com/Sexteto-Fantastico/terrano-backend) e o valor de `VITE_API_BASE_URL`; CORS é configurado no back-end (não há proxy no Vite) |
| Volto para `/sign-in` sozinho | Token expirado ou resposta 401 (o interceptor chama `logout`) | Faça login novamente ([Autenticação](Arquitetura-Autenticacao-e-Permissoes)) |
| Menu lateral vazio ou sem itens | Falha ao carregar as permissões (erro é silenciado) ou usuário sem permissão `read` | Verifique a chamada de permissões no Network e o perfil do usuário |
| Rota nova não existe / tipos do router desatualizados | `src/routeTree.gen.ts` não regenerado | Rode `npm run dev` ou `npm run build` |
| Título ou breadcrumb exibem o caminho da URL | Rota sem `head().meta[0].title` | Defina o `head` na rota ([Layout e views](Componentes-Layout-e-Views)) |
| Botão "Salvar" não envia o formulário | `formId` do `CreateView` diferente do `id` do `<form>` | Use o mesmo id |
| 404 ao atualizar uma rota em produção (Docker) | nginx sem fallback de SPA | Veja [Build e deploy](Build-e-Deploy) e [PROBLEMAS](PROBLEMAS) B1 |
| `npm run build` falha em `tsc -b` | Erro de tipos (`noUnusedLocals` etc.) | Corrija os erros apontados |
| Versão do Node incompatível | Projeto fixa Node 24.13.1 | `nvm use` (lê `.nvmrc`) |

## Veja também

- [Instalação e execução](Comecando-Instalacao-e-Execucao)
- [Problemas conhecidos](PROBLEMAS)
