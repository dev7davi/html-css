# TRANSFORM — Cubo 3D e Jogo da Memória em CSS Puro

![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Sem JavaScript](https://img.shields.io/badge/JavaScript-zero-lightgrey?style=flat)

Exploração avançada de CSS 3D: cubo rotativo com seis faces e jogo da memória com virada de carta — tudo sem uma linha de JavaScript. Pura declaratividade CSS.

---

## Projetos

### Cubo 3D — `cubo/cubo.html` e `cubo/cubo_movel.html`

Cubo com seis faces renderizado em CSS puro usando:

- `transform-style: preserve-3d` — mantém o contexto 3D nos filhos
- `perspective` — define a distância do observador para dar profundidade
- `rotateX` / `rotateY` / `rotateZ` — posicionamento de cada face
- `translateZ` — projeta cada face para fora do centro do cubo

**cubo.html** — cubo estático com animação `@keyframes` girando continuamente.  
**cubo_movel.html** — cubo que responde ao movimento do mouse (hover interativo).

```css
/* Exemplo da lógica central */
.cubo { transform-style: preserve-3d; animation: girar 4s infinite linear; }
.face-frente  { transform: translateZ(100px); }
.face-tras    { transform: rotateY(180deg) translateZ(100px); }
.face-direita { transform: rotateY(90deg) translateZ(100px); }
```

---

### Jogo da Memória CSS — `memoria/`

Flipcard de carta usando o truque do `:checked` + seletor `~`:

- Cada carta é um `<input type="checkbox">` invisível + label estilizada
- Ao clicar, o `:checked` ativa a virada via `rotateY(180deg)`
- `backface-visibility: hidden` esconde o verso quando a frente está visível
- Zero JavaScript — toda a lógica é CSS puro

```css
input:checked ~ .carta { transform: rotateY(180deg); }
.verso { backface-visibility: hidden; transform: rotateY(180deg); }
```

---

### Perspectiva e Estilos — `perspective.html` · `transform_style.html`

Arquivos de estudo comparando:
- `perspective` aplicado no pai vs. `perspective()` na função transform do filho
- `transform-style: flat` vs. `preserve-3d` e seus efeitos na renderização
- `translateX/Y/Z` e `scale` combinados com rotações

---

## Conceitos cobertos

| Propriedade | Uso |
|-------------|-----|
| `transform-style: preserve-3d` | Contexto 3D para elementos filhos |
| `perspective` | Profundidade visual da cena |
| `backface-visibility` | Controla visibilidade do verso |
| `rotateX/Y/Z` | Rotação nos três eixos |
| `translateZ` | Deslocamento no eixo de profundidade |
| `:checked ~` | Lógica de estado sem JavaScript |

---

## Estrutura

```
TRANSFORM/
├── cubo/
│   ├── cubo.html
│   ├── cubo_movel.html
│   └── img/
├── memoria/          ← jogo da memória CSS
├── memory_curso/     ← versão do curso para comparação
├── perspective.html
└── transform_style.html
```

---

> Parte do repositório [html-css](../) — Estudos de Front-End · Davi Ferrari
