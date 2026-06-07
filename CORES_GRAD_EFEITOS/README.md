# CORES_GRAD_EFEITOS — Gradientes, Clip-Path e Efeitos Visuais

![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

Estudo de efeitos visuais avançados em CSS: gradientes lineares e radiais, clip-path para formas customizadas, filtros e efeitos de hover. Base para criar interfaces visualmente ricas.

---

## Arquivos

### `cores.html` + `cores.css` — Sistema de Cores e Gradientes

Exploração do modelo de cor CSS:

```css
/* Gradiente linear */
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

/* Gradiente radial */
background: radial-gradient(circle at center, #f093fb, #f5576c);

/* Gradiente cônico */
background: conic-gradient(from 0deg, red, yellow, green, red);
```

Inclui estudos de:
- `hsl()` e `hsla()` — tom, saturação e luminosidade
- Paletas de cores com variáveis CSS
- Modos de mistura com `mix-blend-mode`
- `opacity` vs. canal alpha (`rgba`)

### `cards-cores.html` + `cards-cores.css` — Cards com Efeitos

Cards com gradientes, sombras e transições de hover:

```css
.card {
  background: linear-gradient(135deg, var(--cor-1), var(--cor-2));
  box-shadow: 0 8px 32px rgba(0,0,0,0.15);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 16px 48px rgba(0,0,0,0.25);
}
```

### `clip-path.html` — Formas com Clip-Path

Cria formas geométricas e orgânicas cortando elementos HTML:

```css
/* Triângulo */
clip-path: polygon(50% 0%, 0% 100%, 100% 100%);

/* Hexágono */
clip-path: polygon(25% 0%, 75% 0%, 100% 50%, 75% 100%, 25% 100%, 0% 50%);

/* Círculo */
clip-path: circle(50%);

/* Forma ondulada */
clip-path: ellipse(80% 60% at 50% 40%);
```

### `index.html` — Vitrine de todos os efeitos

Página que reúne gradientes, cards e clip-paths para comparação.

### `whats.html` + `style-whats.css` — Exercício WhatsApp UI

Recriação da interface do WhatsApp Web usando CSS puro — exercício de replicar UI real com gradientes, sombras e posicionamento.

---

## Conceitos cobertos

| Conceito | Descrição |
|----------|-----------|
| `linear-gradient` | Gradientes direcionais com múltiplas paradas de cor |
| `radial-gradient` | Gradientes circulares/elípticos |
| `clip-path: polygon()` | Formas geométricas custom |
| `clip-path: ellipse()` | Formas orgânicas |
| `box-shadow` com blur e spread | Sombras e halos |
| `filter: blur/brightness` | Filtros em elementos e imagens |
| `transition` em hover | Animações de interação |

---

## Estrutura

```
CORES_GRAD_EFEITOS/
├── index.html          ← vitrine de efeitos
├── cores.html / cores.css
├── cards-cores.html / cards-cores.css
├── clip-path.html
├── whats.html / style-whats.css
└── imagens/
```

---

> Parte do repositório [html-css](../) — Estudos de Front-End · Davi Ferrari
