# Tailwind Basics

Como estilizar páginas com as classes utilitárias do Tailwind CSS.

## Como rodar

```bash
npm install
npm run dev
```

## Como o projeto foi criado

```bash
npm i -D vite tailwindcss @tailwindcss/vite
```

No `vite.config.js`, adicione o plugin `tailwindcss()`. No CSS, uma linha basta:

```css
@import "tailwindcss";
```

## Classes mais usadas

| Classe | O que faz |
|---|---|
| `p-6`, `px-4`, `mt-2` | espaçamento interno e externo |
| `text-xl`, `font-bold` | tamanho e peso da fonte |
| `bg-indigo-600`, `text-white` | cores |
| `rounded-xl`, `shadow-sm` | bordas e sombra |
| `grid`, `gap-6` | layout |

## Prefixos

- `hover:` — quando o mouse passa por cima
- `sm:`, `md:`, `lg:` — a partir de um tamanho de tela
- `dark:` — quando o sistema está no modo escuro

## Exercício

Adicione um terceiro card e faça o grid ter 3 colunas a partir de `lg:`.
