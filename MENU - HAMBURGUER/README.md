# MENU - HAMBURGUER — Menu Responsivo com JavaScript

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

Menu de navegação responsivo com botão hamburguer animado. Clicar no botão abre/fecha o menu com transição suave e transforma as três linhas em um X — sem bibliotecas externas.

---

## Como funciona

### HTML — `menu_hb.html`
Estrutura com `<nav>`, botão hamburguer (três `<span>`) e lista de links `<ul>`.

```html
<button class="hamburguer" id="btn-menu">
  <span></span>
  <span></span>
  <span></span>
</button>
<nav class="menu" id="menu">
  <ul>
    <li><a href="#">Home</a></li>
    <li><a href="#">Sobre</a></li>
    <li><a href="#">Contato</a></li>
  </ul>
</nav>
```

### CSS — `menu_hb.css`
O menu começa com `max-height: 0` e `overflow: hidden`. Quando a classe `.ativo` é adicionada:

```css
.menu { max-height: 0; overflow: hidden; transition: max-height 0.4s ease; }
.menu.ativo { max-height: 300px; }

/* Animação das três linhas → X */
.hamburguer.ativo span:nth-child(1) { transform: rotate(45deg) translate(6px, 6px); }
.hamburguer.ativo span:nth-child(2) { opacity: 0; }
.hamburguer.ativo span:nth-child(3) { transform: rotate(-45deg) translate(6px, -6px); }
```

### JavaScript — `menu_hb.js`
Lógica mínima: toggle de classe `.ativo` no botão e no menu.

```js
const btn = document.getElementById('btn-menu');
const menu = document.getElementById('menu');

btn.addEventListener('click', () => {
  btn.classList.toggle('ativo');
  menu.classList.toggle('ativo');
});
```

---

## O que este projeto demonstra

- **Responsividade real:** menu oculto em desktop, hamburguer em mobile
- **Animação CSS com `transform`:** linhas que viram X sem imagem adicional
- **`max-height` trick:** transição suave de altura sem `height: auto` não-animável
- **Manipulação do DOM:** `addEventListener`, `classList.toggle` — DOM essencial
- **Separação de responsabilidades:** HTML estrutura, CSS anima, JS controla estado

---

## Estrutura

```
MENU - HAMBURGUER/
├── menu_hb.html
├── menu_hb.css
└── menu_hb.js
```

---

> Parte do repositório [html-css](../) — Estudos de Front-End · Davi Ferrari
