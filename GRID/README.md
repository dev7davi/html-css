# GRID — CSS Grid e Dashboard Layout

![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)

Estudo completo de CSS Grid — do básico ao dashboard funcional. Inclui exercícios de `grid-template-areas`, `grid-column/row`, funções `repeat()` e `minmax()`, e dois projetos com layout real.

---

## Arquivos

### `grid.html` — Fundamentos do Grid
Exercícios progressivos com:
- `display: grid` e `grid-template-columns/rows`
- `gap`, `column-gap`, `row-gap`
- Posicionamento com `grid-column: span N`
- Alinhamento com `justify-items`, `align-items`, `place-items`
- `auto-fill` e `auto-fit` com `minmax()`

### `gridDash.html` — Dashboard com Grid Areas
Layout completo de dashboard usando `grid-template-areas`:

```css
.container {
  display: grid;
  grid-template-areas:
    "sidebar header header"
    "sidebar main   main"
    "sidebar footer footer";
  grid-template-columns: 220px 1fr 1fr;
}
```

Componentes do dashboard:
- **Sidebar** com navegação lateral fixa
- **Header** com barra de título e ações
- **Main** com grid interno de cards de métricas
- **Footer** com informações de rodapé

### `grid_calc.html` — Calculadora de Grid
Prática com `calc()` combinado ao grid para colunas e espaçamentos dinâmicos.

### `grid_revision.html` — Revisão Geral
Arquivo de revisão com todos os conceitos consolidados.

---

## Projeto Ser Digital — `ProjetoSerDigital-inicio/`

Site completo com layout via Grid. Seções com grid responsivo de cards de conteúdo, hero section e rodapé. Demonstra grid em contexto real de produto.

**Arquivos:** `index_curso.html` · `estilo_curso.css`

---

## Conceitos cobertos

| Conceito | Onde ver |
|----------|----------|
| `grid-template-areas` | `gridDash.html` |
| `auto-fill` / `auto-fit` | `grid.html` |
| `minmax()` | `grid.html` |
| `grid-column: span` | `grid.html` |
| Grid dentro de Grid | `gridDash.html` |
| Grid responsivo sem media query | `grid.html` com `auto-fit` |

---

## Estrutura

```
GRID/
├── grid.html               ← exercícios de fundamentos
├── gridDash.html           ← dashboard com grid-template-areas ⭐
├── grid_calc.html
├── grid_revision.html
├── estilo.css
└── ProjetoSerDigital-inicio/
    ├── index_curso.html
    ├── estilo_curso.css
    └── assets/
```

---

> Parte do repositório [html-css](../) — Estudos de Front-End · Davi Ferrari
