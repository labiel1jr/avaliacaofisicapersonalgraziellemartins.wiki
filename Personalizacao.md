# Personalização

Todo o site está em um único arquivo `index.html`. Esta página indica onde encontrar cada elemento personalizável, para quem for editar diretamente o código.

## Cores da marca

No início do arquivo, dentro da tag `<style>`, existe um bloco `:root { ... }` com variáveis como:

```css
--ink: #EDEAEA;      /* cor principal do texto */
--paper: #0A090D;    /* cor de fundo da página */
--card: #141019;     /* cor de fundo dos cartões */
--accent: #9A55CC;   /* roxo da marca — botões, destaques, abas ativas */
--silver: #C9C4C8;   /* prata da marca */
```

Alterar esses valores muda a cor em todo o site automaticamente (botões, tabelas, bordas, gráficos).

## Logo

A logo aparece em dois lugares: na tela de boas-vindas (`<img class="welcome-logo">`) e no cabeçalho (`<img class="mark">`). Em ambos, a imagem está embutida diretamente no HTML como uma longa sequência de texto (`data:image/webp;base64,...`), para que o site continue funcionando como um arquivo único, sem depender de outro arquivo de imagem.

Para trocar a logo:
1. Gere uma nova imagem em base64 (existem conversores online gratuitos — basta buscar "imagem para base64").
2. Substitua o texto entre `base64,` e a aspas final em cada uma das duas tags `<img>`.

## Lista de objetivos (checkboxes)

A lista de opções da aba "Aluno" está na constante `OBJETIVOS`, dentro do `<script>`:

```js
const OBJETIVOS = [
  'Emagrecer','Perder gordura abdominal', ...
];
```

Basta adicionar, remover ou reordenar os itens dessa lista.

## Textos da tela de boas-vindas

No início do `<body>`, dentro de `<div class="welcome" id="welcome">`, estão o texto de boas-vindas (`<h1>`), a frase de apoio (`<p class="lede">`) e o texto do botão (`<button class="cta">`).

## Tipografia

O site usa três fontes do Google Fonts, carregadas no `<head>`:
- **Archivo** — títulos gerais;
- **Inter** — textos e formulários;
- **Cormorant Garamond** — nome do studio e nome da aluna no relatório (fonte elegante, ecoando o estilo da logo).

## Cores do relatório exportado (PDF/JPG)

O relatório exportado usa uma paleta separada, com fundo branco (melhor para impressão). Essas cores ficam no bloco `.pdfstage { ... }`, logo abaixo do `:root` principal.

## Cuidado ao editar

Como é um arquivo único e sem processo de build, qualquer edição já é o resultado final — não há passo de "compilar". Recomenda-se sempre testar o arquivo localmente (abrindo no navegador) antes de subir uma alteração para o GitHub Pages.
