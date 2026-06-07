# ANIMACAO — Sprite Animation com Gato

![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Sem JavaScript](https://img.shields.io/badge/JavaScript-zero-lightgrey?style=flat)

Primeiro estudo de animação CSS usando sprite sheet. Um gato animado frame a frame usando `@keyframes` e `background-position` — a base técnica que depois foi aplicada no projeto Kenoji.

---

## Como funciona

O sprite sheet em `img_cat/` contém o gato em várias poses sequenciais. A animação consiste em "deslizar" o fundo para revelar cada frame:

```css
.gato {
  width: 120px;
  height: 120px;
  background-image: url('img_cat/sprite.png');
  animation: correr 0.8s steps(8) infinite;
}

@keyframes correr {
  from { background-position: 0 0; }
  to   { background-position: -960px 0; } /* 8 frames × 120px */
}
```

### Por que `steps()` e não `ease` ou `linear`?

`steps(N)` faz a animação pular discretamente entre N posições — como um flipbook. Sem `steps()`, o CSS interpolaria suavemente entre o início e o fim do sprite, borrando a imagem. Com `steps(8)`, cada "frame" aparece limpo por 1/8 da duração.

---

## Arquivos

```
ANIMACAO/
└── img_cat/           ← sprite sheet do gato e frames individuais
```

---

## Progressão do aprendizado

| Projeto | Técnica |
|---------|---------|
| ANIMACAO | Sprite básico com gato — conceito introdutório |
| ANIMACAO_2 (Kenoji) | Sprite complexo com múltiplos emojis e SVG |
| ANIMACAO_3 | Scroll behavior e CSS transitions |
| TRANSFORM | Animações 3D com `rotateX/Y/Z` |

---

> Parte do repositório [html-css](../) — Estudos de Front-End · Davi Ferrari
