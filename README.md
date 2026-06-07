# Estudos de Front-End — Davi Ferrari

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/status-em%20progresso-brightgreen)

Repositório com todos os exercícios e projetos do curso de HTML5 e CSS3 — 5 módulos concluídos, mais de 50 arquivos práticos. Do zero ao CSS avançado: flexbox, grid, animações 3D, componentes reutilizáveis e projetos reais.

---

## Projetos em destaque

### [MYCOMPONENTS](./MYCOMPONENTS/) — Biblioteca de Componentes UI
> Biblioteca de componentes reutilizáveis construída do zero.

Botões com variações de estado, cards com hover, formulários estilizados, tabelas responsivas, tipografia sistematizada e listas. Estrutura que funciona como base para qualquer projeto futuro.

**Arquivos:** `botoes.html` · `cards.html` · `formulario.html` · `tabelas.html` · `tipografia.html` · `listas.html` · `mycomponets.html`

---

### [TRANSFORM](./TRANSFORM/) — Cubo 3D + Jogo da Memória CSS
> CSS puro: nenhuma linha de JavaScript.

Cubo rotativo em 3D com seis faces, perspectiva e `transform-style: preserve-3d`. Jogo da memória com flipcard usando `:checked` + `~` selector. Exploração completa de `perspective`, `rotateX/Y/Z` e `backface-visibility`.

**Arquivos:** `cubo/cubo.html` · `cubo/cubo_movel.html` · `memoria/` · `perspective.html` · `transform_style.html`

---

### [GRID](./GRID/) — Dashboard CSS Grid
> Layout de dashboard completo com CSS Grid puro.

`gridDash.html` implementa um dashboard com sidebar, header, área de conteúdo e cards — tudo via `grid-template-areas`. Inclui o Projeto Ser Digital com grid responsivo de seções e cards de conteúdo.

**Arquivos:** `gridDash.html` · `grid.html` · `grid_calc.html` · `ProjetoSerDigital-inicio/`

---

### [3º/MODA_ORA](./3º/MODA_ORA/) — Projeto Site de Moda
> Primeiro projeto real do curso — layout completo de site.

Site de moda com header, seções de coleção, galeria de modelos e footer. Trabalha posicionamento, flexbox, imagens de fundo e hierarquia visual com tipografia real.

**Arquivos:** `PROJETO-FINALEU.html` · `PROJETO-FINALEU.css`

---

### [ANIMACAO_2](./ANIMACAO_2/) — Kenoji: Kit de Emojis Animados
> Sprite animation em CSS — emojis que ganham vida sem JavaScript.

Usa `background-position` em `@keyframes` para animar um sprite sheet SVG/PNG. Cada emoji tem sua própria animação cíclica. Técnica de sprite clássica aplicada a assets modernos.

**Arquivos:** `kenoji.html` · `style.css` · `images/EMOJIS.png`

---

### [MENU - HAMBURGUER](./MENU%20-%20HAMBURGUER/) — Menu Responsivo com JavaScript
> Toggle de menu com animação CSS e controle via JS.

Botão hamburguer que transforma três linhas em X ao clicar. Menu desliza com `transition` e `transform`. Primeiro contato prático com manipulação do DOM para UI interativa.

**Arquivos:** `menu_hb.html` · `menu_hb.css` · `menu_hb.js`

---

### [RESPONSIVIDADE/project_hostels](./RESPONSIVIDADE/project_hostels/) — Site de Pousada Responsivo
> Layout real adaptável a qualquer tela.

Site completo de pousada com header, seção de quartos, galeria e rodapé. Responsividade feita com media queries e unidades relativas. Imagens com `srcset` e `picture` para carregamento otimizado.

**Arquivos:** `indexcurso.html` · `indexcurso.css`

---

## Estrutura completa

```
html-css/
├── 1º/                          # Tags HTML essenciais
│   ├── Principais Tags.html
│   └── PRIMEIROS PASSOS E EXERCÍCIOS/
│
├── 2º/                          # CSS fundamentos
│   ├── EXERCÍCIOS GERAIS/       # Flexbox, position, overflow, z-index
│   └── ...
│
├── 3º/                          # Componentes e projetos reais
│   ├── FORMULÁRIOS E LOGIN/     # Login azul, cadastro
│   ├── FORMULÁRIOS E LOGIN 2/   # Formulários avançados, meter/progress
│   ├── GALERIAS/                # Galeria com CSS puro
│   ├── MODA_ORA/                # Projeto site de moda ⭐
│   ├── PRICE-CARDS - SEU PLANO/ # Cards de preço/planos
│   └── LISTA E TABELAS/
│
├── 4º/                          # CSS avançado
│   ├── CORES_GRAD_EFEITOS/      # Gradientes, clip-path, efeitos
│   ├── DOM & SELECT/            # Seletores, pseudo-classes, pseudo-elementos
│   ├── MYCOMPONENTS/            # Biblioteca de componentes ⭐
│   └── RESPONSIVIDADE/          # Media queries, breakpoints
│
├── 5°/                          # Multimídia
│   ├── audio_video.html         # Tags audio e video HTML5
│   ├── S.18 - incorporation/    # Imagens responsivas (picture/srcset)
│   └── S.19 - Incorporation/
│
├── ANIMACAO/                    # Sprite animation com gato
├── ANIMACAO_2/                  # Kenoji — emojis animados ⭐
├── ANIMACAO_3/                  # Scroll behavior, property
├── CORES_GRAD_EFEITOS/          # Cards com gradientes e clip-path
├── ESTRUTURA/                   # Estrutura semântica HTML
├── GRID/                        # CSS Grid + Dashboard ⭐
├── IMAGENS/                     # Exercícios de imagem
├── MENU - HAMBURGUER/           # Menu responsivo JS ⭐
├── MYCOMPONENTS/                # Biblioteca de componentes ⭐
├── RESPONSIVIDADE/              # project_hostels ⭐
└── TRANSFORM/                   # Cubo 3D + Jogo da Memória ⭐
```

---

## Conteúdo por módulo

| Módulo | Tema | Conceitos |
|--------|------|-----------|
| **1º** | HTML Estrutural | Tags semânticas, listas, tabelas, links, formulários básicos |
| **2º** | CSS Fundamentos | Box model, classes, flexbox, position, overflow, z-index |
| **3º** | Componentes | Formulários, login, galerias, price cards, projetos reais |
| **4º** | CSS Avançado | Responsividade, media queries, pseudo-classes, pseudo-elementos, seletores de atributo |
| **5º** | Multimídia | `<audio>`, `<video>`, `<picture>`, `srcset`, imagens responsivas |
| **Extra** | Animações e 3D | `@keyframes`, `transform`, `perspective`, sprite, `scroll-behavior` |

---

## Tecnologias

- **HTML5** — Semântica, formulários, multimídia, acessibilidade
- **CSS3** — Variáveis custom, flexbox, grid, animações, transforms 3D, clip-path, gradientes
- **JavaScript** — Manipulação do DOM, toggle de classes, eventos de clique

---

## Como visualizar

Qualquer arquivo `.html` pode ser aberto diretamente no navegador ou com a extensão **Live Server** no VS Code. Não há dependências de build ou npm.

---

> Davi Ferrari · [dev7davi](https://github.com/dev7davi) · Curso HTML5 e CSS3
