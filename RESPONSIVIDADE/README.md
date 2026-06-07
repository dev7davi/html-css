# RESPONSIVIDADE — Media Queries e Project Hostels

![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Responsivo](https://img.shields.io/badge/mobile--first-responsivo-blue)

Estudo de responsividade e projeto real de site de pousada adaptável a qualquer tamanho de tela. Cobre media queries, breakpoints, unidades relativas e imagens responsivas.

---

## Projeto Principal: Project Hostels — `project_hostels/`

Site completo de pousada (hostel) com layout responsivo:

### Seções do site
- **Header/Nav** — logo e navegação que colapsa em mobile
- **Hero** — banner principal com imagem de fundo e chamada para ação
- **Quartos/Aposentos** — grid de opções de acomodação com imagens
- **Sobre** — seção informativa com texto e imagem lado a lado
- **Footer** — rodapé com links e informações de contato

### Técnicas de responsividade aplicadas

```css
/* Mobile-first: estilos base para mobile, media queries adicionam complexidade */
.quartos { display: flex; flex-direction: column; }

@media (min-width: 768px) {
  .quartos { flex-direction: row; flex-wrap: wrap; }
}

@media (min-width: 1200px) {
  .quartos { display: grid; grid-template-columns: repeat(3, 1fr); }
}
```

### Imagens responsivas
Uso de `<picture>` e `srcset` para servir imagens otimizadas por tamanho de tela:

```html
<picture>
  <source media="(min-width: 1200px)" srcset="imagem_fundo_folder/hero-large.jpg">
  <source media="(min-width: 768px)"  srcset="imagem_fundo_folder/hero-medium.jpg">
  <img src="imagem_fundo_folder/hero-small.jpg" alt="Vista da pousada">
</picture>
```

---

## Exercícios adicionais — `EXERCÍCIOS/`

Exercícios isolados de responsividade:
- Flexbox responsivo com `flex-wrap`
- Grid com `auto-fit` e `minmax()` (sem media query)
- Tipografia fluida com `clamp()`
- Unidades responsivas: `vw`, `vh`, `%`, `em`, `rem`

---

## Conceitos cobertos

| Conceito | Arquivo |
|----------|---------|
| `@media` queries | `project_hostels/indexcurso.css` |
| Mobile-first approach | `project_hostels/indexcurso.html` |
| `<picture>` e `srcset` | `project_hostels/indexcurso.html` |
| `flex-wrap` responsivo | `EXERCÍCIOS/` |
| `clamp()` para tipografia | `EXERCÍCIOS/` |

---

## Breakpoints usados

| Breakpoint | Dispositivo |
|------------|-------------|
| < 768px | Mobile |
| 768px – 1199px | Tablet |
| ≥ 1200px | Desktop |

---

## Estrutura

```
RESPONSIVIDADE/
├── project_hostels/          ← projeto principal ⭐
│   ├── indexcurso.html
│   ├── indexcurso.css
│   ├── normalize.css
│   ├── imagem_aposentos/
│   ├── imagem_fundo_folder/
│   ├── imagem_logo/
│   └── imagens_icons/
└── EXERCÍCIOS/
```

---

> Parte do repositório [html-css](../) — Estudos de Front-End · Davi Ferrari
