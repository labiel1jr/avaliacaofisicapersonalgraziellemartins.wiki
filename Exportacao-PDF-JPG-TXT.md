# Exportação (PDF, JPG, TXT)

## Gerar PDF

O botão **"Gerar PDF"**:
1. Renderiza o relatório completo em um layout de impressão (fundo branco, formatado para A4);
2. Usa a biblioteca [html2canvas](https://html2canvas.hertzen.com/) para transformar esse layout em uma imagem;
3. Usa a biblioteca [jsPDF](https://github.com/parallax/jsPDF) para montar o PDF, fatiando a imagem automaticamente em quantas páginas A4 forem necessárias — não há limite de tamanho do relatório.
4. O arquivo é nomeado como `avaliacao-nome-da-aluna-data.pdf`.

## Ficha em JPG

O botão **"Ficha em JPG"** faz o mesmo processo de renderização, mas entrega uma única imagem JPG de alta resolução (escala 2x), ideal para enviar por WhatsApp.

## Salvar dados (.txt)

O botão **"Salvar dados (.txt)"** gera um arquivo de texto contendo:
- Um cabeçalho comentado (nome da aluna, data de geração);
- Todos os dados preenchidos, em formato JSON.

O arquivo é nomeado apenas com o nome da aluna (ex.: `joao-silva.txt` ou `aluno-sem-nome.txt` se o nome não tiver sido preenchido).

**Por que .txt e não um banco de dados?** Porque o site não tem servidor — ele roda inteiramente no navegador. O `.txt` funciona como um "arquivo de save" que você guarda no seu computador (ou no Google Drive, e-mail, etc.) e reabre quando quiser continuar de onde parou.

## Carregar .txt

O botão **"Carregar .txt"** lê um arquivo salvo anteriormente e preenche todo o formulário automaticamente. Linhas que começam com `#` (o cabeçalho comentado) são ignoradas — o site procura o bloco JSON dentro do arquivo.

Isso também funciona com arquivos salvos por versões um pouco mais antigas do site (compatibilidade retroativa é mantida quando possível).

## Aba "Dados (JSON)"

Além dos botões do topo, a aba "Dados (JSON)" tem os mesmos botões de salvar/carregar, e ainda permite:
- Ver o JSON completo na tela;
- Editar diretamente e clicar em "Aplicar no formulário";
- Copiar o JSON para a área de transferência.

## Como funciona o download, tecnicamente

Dependendo de onde o site está rodando, o download usa um destes dois caminhos (o site escolhe automaticamente o que estiver disponível):
1. Uma API de download nativa do ambiente (quando disponível), que pode pedir uma confirmação antes de salvar;
2. O método padrão do navegador (criação de um link de download), que é o que acontece quando o site está publicado no GitHub Pages ou em qualquer outro host — nesse caso o download acontece direto, sem tela de confirmação extra.
