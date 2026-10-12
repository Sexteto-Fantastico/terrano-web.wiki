# Guia: estilização e tema

> **Objetivo:** explicar a abordagem de estilos, os tokens de tema e a responsividade.

## Abordagem

- **Tailwind CSS v4** via `@tailwindcss/vite` (sem arquivo `tailwind.config`).
- **shadcn/ui** (`components.json`: estilo `radix-nova`, base `stone`, ícones `lucide`) sobre Radix. Os primitivos ficam em `src/components/ui/`.
- **`cn()`** (`src/lib/utils.ts`) combina `clsx` e `tailwind-merge`; variantes usam `class-variance-authority`.
- **Prettier** com `prettier-plugin-tailwindcss` ordena classes (funções `cn` e `cva`).
- Fonte: Geist Variable (`@fontsource-variable/geist`).

## Tokens de design

Definidos como variáveis CSS em `oklch` em `src/index.css`, para `:root` e `.dark`, e expostos ao Tailwind por `@theme inline`:

```css
/* src/index.css */
@custom-variant dark (&:is(.dark *));

:root {
  --background: oklch(1 0 0);
  --primary: oklch(0.6 0.13 163);
  --destructive: oklch(0.577 0.245 27.325);
  --radius: 0.45rem;
  /* ... --chart-1..5, --sidebar-* ... */
}
```

A cor primária é um verde (hue ~163). Use classes semânticas (`bg-primary`, `text-muted-foreground`, `border`) em vez de cores fixas.

## Dark mode

Há tokens `.dark` e `@custom-variant dark`, e `src/components/ui/sonner.tsx` usa `useTheme()` do `next-themes`. **Não existe** `ThemeProvider` nem alternador de tema no código. Se o dark mode é suportado: **a confirmar**.

## Responsividade

Uso de prefixos `sm:`, `md:`, `lg:` nas páginas. O sidebar vira off-canvas em telas pequenas via `useIsMobile` (breakpoint 768px). Exemplos:

```tsx
// src/pages/_auth/layout.tsx
<div className="grid h-screen grid-cols-1 md:grid-cols-2">
  <aside className="hidden items-center justify-center bg-primary md:flex">
```

```tsx
// src/components/views/data-view.tsx
<div className="flex-1 overflow-auto p-4 sm:p-6 lg:p-8">{children}</div>
```

## Convenções

- Prefira os componentes de `src/components/ui/` aos elementos HTML cruos.
- Para classes condicionais, use `cn(...)`.
- Rode `npm run format` antes de commitar.

## Veja também

- [Componentes: layout e views](Componentes-Layout-e-Views)
- [Contribuindo](Contribuindo)
