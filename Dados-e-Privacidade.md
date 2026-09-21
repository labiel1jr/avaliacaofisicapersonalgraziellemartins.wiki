# Dados e Privacidade

## Onde os dados ficam guardados

O site **não tem servidor, banco de dados nem backend**. Tudo o que é preenchido fica em dois lugares possíveis, ambos no próprio dispositivo de quem está usando:

1. **localStorage do navegador** — o site salva automaticamente os dados a cada alteração, para que, se a página for fechada e reaberta no mesmo navegador, os dados ainda estejam lá.
2. **Arquivo `.txt`** — quando o botão "Salvar dados" é usado, os dados são baixados como um arquivo, que fica no computador (ou celular) de quem baixou.

Nenhum dado é enviado para a internet, para a Anthropic, para o GitHub ou para qualquer outro serviço — o cálculo e a montagem do relatório acontecem inteiramente no navegador.

## O que isso significa na prática

- **Limpar o cache/dados do navegador apaga o autossalvamento.** Por isso, para guardar o histórico de uma aluna de forma permanente, use sempre o botão "Salvar dados (.txt)" e guarde esse arquivo em um local seguro (pasta no computador, Google Drive, etc.).
- **Cada navegador/dispositivo tem seu próprio autossalvamento.** Se a Grazielle preencher uma avaliação no computador do studio, esses dados não aparecem automaticamente no celular dela — para levar de um dispositivo a outro, é preciso salvar o `.txt` e carregá-lo no outro aparelho.
- **Os arquivos `.txt` contêm dados pessoais e de saúde** (nome, idade, medidas corporais). Trate-os com o mesmo cuidado que uma ficha de avaliação em papel: guarde em local de acesso restrito e evite compartilhar por canais não seguros.

## Bibliotecas externas usadas

O site carrega, via CDN, as seguintes bibliotecas para funcionar (three.js, html2canvas, jsPDF, fontes do Google). Isso significa que, no momento em que a página é aberta, o navegador faz uma requisição a esses serviços para baixar essas bibliotecas — nenhum dado da aluna é enviado nessas requisições, apenas o código das bibliotecas é baixado.

## Responsabilidade sobre os dados

Como não há armazenamento centralizado, a responsabilidade por guardar, proteger e eventualmente apagar os dados das alunas (por exemplo, em caso de solicitação de exclusão, conforme a LGPD) é de quem gerencia os arquivos `.txt` e os PDFs/JPGs gerados — não do site em si, que não retém nada além do que está temporariamente no navegador de quem o está usando.
