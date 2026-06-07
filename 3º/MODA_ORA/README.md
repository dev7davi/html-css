# Moda Ora — Projeto Site de Moda

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

Primeiro projeto real do curso — site de moda com layout completo, múltiplas seções, galeria de modelos e identidade visual própria. Demonstra aplicação conjunta de posicionamento, flexbox e hierarquia tipográfica em um contexto de produto real.

---

## O projeto

Site para uma marca de moda chamada **Moda Ora** / **Aprenser** com:

- **Header** com logo, navegação e chamada principal
- **Seção hero** com imagem de destaque e slogan
- **Galeria de coleção** com fotos dos modelos
- **Seção de destaque** com produtos em foco
- **Identidade visual** consistente: paleta de cores amarela e preta

---

## Versões do projeto

### `PROJETO-FINALEU.html` + `PROJETO-FINALEU.css`
Versão pessoal com personalizações de layout, ajuste de espaçamentos e escolha de fotos. Esta é a versão principal.

### `PROJETO-93.html` + `PROJETO-93.css`
Versão intermediária do desenvolvimento.

### `PROJETO93EU.html` + `PROJETO93EU.css`
Variação com ajustes próprios antes da versão final.

---

## Técnicas aplicadas

```css
/* Posicionamento de elementos sobrepostos */
.hero-text {
  position: absolute;
  bottom: 40px;
  left: 60px;
}

/* Galeria com flexbox */
.galeria {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.galeria img {
  flex: 1 1 calc(33% - 16px);
  object-fit: cover;
}
```

- `position: absolute/relative` para overlays de texto sobre imagens
- Flexbox para galeria de modelos adaptável
- `object-fit: cover` para imagens sem distorção
- Variáveis CSS para consistência da paleta de cores
- Hierarquia tipográfica com contraste de peso e tamanho

---

## Assets visuais

Fotos reais de modelos e imagens de moda usadas para criar layout autêntico:

```
MODA_ORA/
├── MODELO1.jpeg / MODELO2.jpeg / ...   ← fotos dos modelos
├── MODELO_CAPA.jpeg                    ← imagem principal hero
├── LOGO YELLOW.png                     ← logo da marca
├── LOGOAPRENSER.png
├── FUNDO_ESCOLA.jpeg
├── PROJETO-FINALEU.html                ← versão final ⭐
├── PROJETO-FINALEU.css
└── ...
```

---

## O que este projeto demonstra

Diferente dos exercícios isolados, o Moda Ora é um **produto visual coeso**: layout pensado para uma marca real, com assets reais, hierarquia visual e experiência de usuário considerada. Primeira prova de que os conceitos do curso funcionam juntos em um contexto real.

---

> Parte do repositório [html-css](../) — Estudos de Front-End · Davi Ferrari
