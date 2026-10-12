# Contribuindo

> **Objetivo:** orientar quem vai contribuir com o projeto (open source). Está baseado no que o repositório mostra; o que não está formalizado aparece como **a confirmar**.

## Antes de começar

1. Siga [Instalação e execução](Comecando-Instalacao-e-Execucao).
2. Leia [Estrutura de pastas](Arquitetura-Estrutura-de-Pastas) e [Como criar uma nova tela](Guia-Como-Criar-Nova-Tela).
3. Consulte [Problemas conhecidos](PROBLEMAS) para não replicar padrões problemáticos.

## Fluxo de branches e PR

Observado no histórico (`git log`):

- Branch principal de integração: **`dev`**.
- Trabalho em branches `feature/*`, `feat/*` e `fix/*`, integrado por **pull request** (ex.: "Merge pull request #54 from Sexteto-Fantastico/feature/product-tracking-equalization").

```bash
git checkout dev
git pull
git checkout -b feature/minha-mudanca
# ... alterações ...
git push -u origin feature/minha-mudanca   # e abra o PR contra dev
```

## Commits

O histórico usa mensagens curtas, muitas com prefixo estilo Conventional Commits (`feat:`, `fix:`, `feature:`), mas **não é uniforme** (há mensagens como "naming pages"). Padrão oficial: **a confirmar**.

## Verificações locais

```bash
npm run lint     # ESLint
npm run format   # Prettier
npm run build    # tsc -b + vite build
```

Não há CI nem hooks de git: rode os comandos acima antes do PR ([Testes](Guia-Testes)).

## Convenções de código

- Arquivos e pastas em kebab-case; módulos CRUD seguem `index/new/edit` + `-components/`.
- Use o alias `@/` para imports de `src/`.
- Defina `head().meta[0].title` em toda rota (o `Header` depende disso).
- Não edite `src/routeTree.gen.ts` (gerado).
- Siga o Prettier (aspas duplas) e evite `any`.

## Checklist sugerido para PR

- [ ] `npm run lint` e `npm run build` passam
- [ ] Rota nova com `requirePermission` quando aplicável e item no `AppSidebar`
- [ ] Sem `console.*`, `any` novo ou código morto
- [ ] Documentação da wiki atualizada se a mudança afeta arquitetura ou convenções

Definição de pronto, regras de code review e licença do projeto: **a confirmar** (não foi encontrado arquivo `LICENSE` no repositório).

## Veja também

- [Estilização e tema](Guia-Estilizacao-e-Tema)
- [Dívida técnica e melhorias](Divida-Tecnica-e-Melhorias)
