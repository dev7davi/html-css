# ANIMACAO_2 — Kenoji: Kit de Emojis Animados

![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Sem JavaScript](https://img.shields.io/badge/JavaScript-zero-lightgrey?style=flat)

Emojis que ganham vida usando a técnica clássica de **sprite animation** em CSS puro. Cada emoji é um frame de um sprite sheet — `@keyframes` move o `background-position` para criar a ilusão de movimento.

---

## Como funciona

O arquivo `images/EMOJIS.png` é um sprite sheet: uma imagem única com todos os frames de todos os emojis dispostos em grade.

```css
.emoji {
  width: 64px;
  height: 64px;
  background-image: url('images/EMOJIS.png');
  background-position: 0 0;
  animation: animar 1s steps(6) infinite;
}

@keyframes animar {
  from { background-position: 0 0; }
  to   { background-position: -384px 0; } /* 6 frames × 64px */
}
```

- `steps(N)` — pula entre frames sem interpolação suave, como flip-book
- `background-position` desloca a janela de visão sobre o sprite
- Cada emoji tem uma linha diferente no sprite → `background-position-y` diferente

---

## Arquivos

### `kenoji.html` + `style.css`
Versão própria com personalizações: layout, espaçamento, seleção de emojis exibidos e ajuste de timing das animações.

### `kenoji_curso.html` + `style_curso.css`
Versão original do curso para comparação lado a lado.

---

## Emojis disponíveis

O sprite inclui versões SVG individuais (`emoji-1.svg` até `emoji-6.svg`) além do sheet compilado em PNG e SVG. Os emojis cobrem expressões faciais comuns com animações de piscar, sorrir e reagir.

```
images/
├── EMOJIS.png       ← sprite sheet principal (PNG)
├── EMOJIS.svg       ← versão vetorial
├── EMOJIS_2x.png    ← versão retina
├── emoji-1.svg
├── emoji-2.svg
├── ...
└── logo.svg
```

---

## Conceitos cobertos

| Técnica | Aplicação |
|---------|-----------|
| Sprite sheet | Uma imagem, múltiplos emojis |
| `background-position` dinâmico | Seleciona o frame ativo |
| `steps()` em `@keyframes` | Animação discreta sem suavização |
| `animation-delay` | Dessincroniza os emojis para parecer natural |
| SVG como asset | Ícones vetoriais escaláveis |

---

> Parte do repositório [html-css](../) — Estudos de Front-End · Davi Ferrari
