# Estrutura do Código

Página de referência para quem for editar o `index.html`. O arquivo é organizado em blocos numerados dentro do `<script>` final, além do `<style>` no `<head>`.

## Visão geral do arquivo

```
index.html
├── <head>
│   ├── meta tags (SEO, viewport, theme-color)
│   ├── fontes do Google (Archivo, Inter, Cormorant Garamond)
│   ├── <script> three.js, html2canvas, jsPDF (via CDN)
│   └── <style> — variáveis de cor, layout, componentes
├── <body>
│   ├── #welcome — tela de boas-vindas
│   └── #app — aplicação principal
│       ├── <header class="top"> — logo + botões de exportar
│       ├── <nav class="tabs"> — as 10 abas
│       ├── <section id="p-aluno"> — formulário do aluno
│       ├── <section id="p-av1"> — formulário 1ª avaliação
│       ├── <section id="p-av2"> — formulário 2ª avaliação
│       ├── <section id="p-av3"> — formulário 3ª avaliação
│       ├── <section id="p-av4"> — formulário 4ª avaliação
│       ├── <section id="p-rep"> — onde o relatório é injetado
│       ├── <section id="p-3d"> — canvas do modelo 3D
│       └── <section id="p-dados"> — JSON editável
└── <script> — toda a lógica (ver seções abaixo)
```

Cada uma das 4 abas de avaliação tem um botão "Puxar dados da [X]ª avaliação" (`btnPullAv1`..`btnPullAv4`), que copia as medidas de uma aba vizinha através da função `pullFromNext()`, em ciclo: 1ª ← 2ª ← 3ª ← 4ª ← 1ª.

## Seções do `<script>`

| Nº | Seção | O que faz |
|---|---|---|
| 1 | Modelo de dados | Define `MEASURES` (lista de medidas), `OBJETIVOS`, `AVAL_KEYS`/`AVAL_LABELS`/`AVAL_COLORS` (as 6 avaliações) e o objeto global `data` |
| 2 | Utilitários | Funções de formatação de número, data, período, etc. |
| 3 | Cálculos | `imc()`, `rcq()`, `navyBf()` (% de gordura), `classImc()`, `classRcq()`, `classBf()`, `riskWaist()`, `derive()` |
| 4 | Análise comparativa | `analyze()` — compara a primeira e a última avaliação preenchida (`filledAvalKeys()`) e gera todo o texto do relatório (interpretação, pontos positivos/atenção, estimativas, recomendações, observações, nota geral) |
| 5 | Renderização do relatório | `renderReport()` — monta o HTML do relatório, incluindo a tabela comparativa multi-coluna e os gráficos de histórico (`svgTrendChart()`) |
| 6 | Formulário | `buildAvalForm()`, `buildObjetivosBox()`, `formToData()`, `dataToForm()`, `mergeData()` |
| 7 | Abas | `selectTab()` — controla qual aba está visível |
| 8 | Arquivos (TXT, PDF, JPG) | `offerFile()`, `txtPayload()`, `parseTxt()`, geração de PDF/JPG via `html2canvas` + `jsPDF` |
| 9 | Modelo 3D | Objeto `three` — inicialização da cena, `profile()` (converte medidas em proporções), `figure()` (monta o boneco 3D, com cabelo se sexo=F), `update()` (desenha 1 a 6 figuras no modo Comparar) |
| 10 | Ações auxiliares | `pullFromNext()` (puxar dados entre avaliações), limpar tudo, preencher exemplo |
| 11 | Inicialização | Bootstraps: constrói os 4 formulários de avaliação, carrega dados salvos, liga os listeners de eventos |

## Fluxo de dados

```
usuário digita em um campo (data-path="av1.peso")
        ↓
listener de "input"/"change" atualiza o objeto `data`
        ↓
refresh() é chamado
        ↓
renderReport() → chama analyze() → gera o HTML do relatório
   + salva no localStorage
   + atualiza o textarea de JSON
   + atualiza o modelo 3D (se estiver na aba)
```

Não existe um "botão salvar relatório" separado — tudo é reativo: qualquer alteração em qualquer campo recalcula e re-renderiza o relatório imediatamente.

## Por que um arquivo único?

A escolha por manter HTML, CSS e JavaScript em um único arquivo (em vez de separar em `style.css` e `script.js`) foi deliberada: facilita a hospedagem (basta um arquivo), a distribuição (pode ser enviado por e-mail ou WhatsApp) e a edição manual sem precisar de ferramentas de build.

## Convenções de nomenclatura

- Funções e variáveis internas: em inglês (`renderReport`, `analyze`, `data`);
- Texto voltado ao usuário (labels, mensagens, relatório): em português.
