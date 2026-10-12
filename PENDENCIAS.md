# Pendências (uso interno)

> Itens que o código não explica e precisam de confirmação do time. Esta página não está na sidebar.

## Decisões de arquitetura (motivação)
- [ ] Por que o ecossistema TanStack (Router, Query, Table, Form)?
- [ ] Por que sem refresh token e com token em `localStorage`? Limitação do back-end?
- [ ] Por que rotas `edit` usam `?id=` e `stock-in` usa `$id`?
- [ ] Por que dois padrões de formulário? Há migração em andamento?

## Convenções do time
- [ ] Padrão oficial de commits e de nomes de branch
- [ ] Regras de code review e definição de pronto
- [ ] Licença do projeto (não há `LICENSE`)

## Infraestrutura
- [ ] Ambientes (dev/homologação/produção), hospedagem e registry da imagem
- [ ] Como `VITE_API_BASE_URL` chega ao build em produção
- [ ] Existe `docker-compose.yml` (citado no `.dockerignore`, ausente no repo)?

## Dúvidas do código
- [ ] `/alert` (item "Alertas" da sidebar) está planejada ou deve ser removida?
- [ ] `/stock-out` sem edição é intencional?
- [ ] "Perfil de Acesso" usar a permissão `USER` é intencional?
- [ ] Dark mode é suportado ou futuro?
- [ ] Qual arquivo é o canônico: `stock-requisition.ts` ou `stock-requisitions.ts`?
- [ ] Logout com recarga completa é intencional?
- [ ] `nuqs`, `jwt-decode` e `shadcn` em `dependencies`: manter?

## Veja também
- [Decisões de arquitetura](Decisoes-de-Arquitetura)
- [Problemas conhecidos](PROBLEMAS)
