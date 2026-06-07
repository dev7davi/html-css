# ANIMACAO_3 — Scroll Behavior e CSS Custom Properties

![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

Estudo de comportamento de scroll suave e CSS custom properties (variáveis) dinâmicas. Demonstra como criar páginas com navegação fluida e tematização em tempo real.

---

## Arquivos

### `curso_scroll-behavior.html` + `curso_scroll-behavior-original.html`

Página com âncoras de navegação e scroll suave ativado via CSS:

```css
html {
  scroll-behavior: smooth;
}
```

Clicar em links `<a href="#secao">` desliza suavemente até a seção ao invés de pular instantaneamente. A versão `-original` é do curso; a versão sem sufixo tem ajustes próprios.

### `property.html` — CSS Custom Properties

Exploração de variáveis CSS (`--nome-da-variavel`) e como elas permitem tematização centralizada:

```css
:root {
  --cor-primaria: #3498db;
  --fonte-tamanho-base: 16px;
  --espacamento: 24px;
}

.botao {
  background: var(--cor-primaria);
  font-size: var(--fonte-tamanho-base);
  padding: var(--espacamento);
}
```

Permite mudar o tema inteiro alterando apenas as variáveis no `:root` — base de qualquer sistema de design moderno.

---

## Conceitos cobertos

| Conceito | Arquivo |
|----------|---------|
| `scroll-behavior: smooth` | `curso_scroll-behavior.html` |
| Âncoras de navegação interna | `curso_scroll-behavior.html` |
| CSS Custom Properties (`--var`) | `property.html` |
| `var()` para consumir variáveis | `property.html` |
| `:root` como escopo global | `property.html` |

---

## Por que isso importa

`scroll-behavior` é uma linha de CSS que elimina a necessidade de JavaScript para navegação suave. CSS custom properties são a fundação de qualquer sistema de design — sem elas, mudar uma cor ou espaçamento exige busca e substituição em centenas de linhas.

---

> Parte do repositório [html-css](../) — Estudos de Front-End · Davi Ferrari
