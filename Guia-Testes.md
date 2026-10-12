# Guia: testes e verificações de qualidade

> **Objetivo:** registrar o estado atual de testes e das verificações automáticas.

## Estado atual

**O projeto não possui testes automatizados.** Não há Vitest, Jest, Testing Library nem arquivos `*.test.*`, e `package.json` não tem script de teste.

## Verificações existentes

| Verificação | Comando | Configuração |
| --- | --- | --- |
| Tipos | `tsc -b` (executado dentro de `npm run build`) | `tsconfig.app.json` (`strict`, `noUnusedLocals`, `noUnusedParameters`) |
| Lint | `npm run lint` | `eslint.config.js` (ESLint 9, `@eslint/js`, `typescript-eslint`, `react-hooks`, `react-refresh`; só `**/*.{ts,tsx}`, ignora `dist`) |
| Formatação | `npm run format` | `.prettierrc` (aspas duplas, `;`, 2 espaços, `printWidth: 80`, `trailingComma: es5`) |

Não há hooks de git (husky/lint-staged) nem CI configurado, então essas verificações dependem de quem contribui executá-las. Veja [Contribuindo](Contribuindo).

> **Dica:** antes de abrir um PR, rode `npm run lint` e `npm run build`.

## Sugestão de caminho (não implementado)

Se o time decidir adotar testes: **a confirmar** a ferramenta. Ponto de partida natural, dado o Vite, seria o Vitest; isso é apenas uma sugestão, não uma decisão do projeto.

## Veja também

- [Problemas conhecidos](PROBLEMAS)
- [Contribuindo](Contribuindo)
