# Publicar no GitHub Pages

O site é um único arquivo `index.html`, então o GitHub Pages é a forma mais simples de publicá-lo: gratuito, com HTTPS automático, sem precisar de servidor.

## Publicação inicial

1. No repositório `avaliacaofisicapersonalgraziellemartins`, clique em **Add file → Upload files**.
2. Envie o arquivo, garantindo que o nome seja exatamente `index.html` (minúsculo) — é ele que o GitHub Pages procura na raiz do repositório.
3. Role até o final, escreva uma mensagem de commit (ex.: "primeira versão do site") e clique em **Commit changes**.
4. Vá em **Settings → Pages** (menu lateral esquerdo do repositório).
5. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
6. Em **Branch**, selecione **main** e a pasta **/ (root)**. Clique em **Save**.
7. Aguarde de 1 a 3 minutos. O link final aparece na mesma página, no formato:
   ```
   https://labiel1jr.github.io/avaliacaofisicapersonalgraziellemartins/
   ```

## Atualizações futuras

Sempre que houver uma nova versão do `index.html`:
- **Pelo site:** repita o passo 1 (Add file → Upload files), escolha o novo arquivo e confirme a sobrescrita do antigo no commit.
- **Pelo terminal (Git):**
  ```bash
  git clone https://github.com/labiel1jr/avaliacaofisicapersonalgraziellemartins.git
  cd avaliacaofisicapersonalgraziellemartins
  # substitua o index.html pela nova versão
  git add index.html
  git commit -m "atualiza site"
  git push origin main
  ```

Em ambos os casos, o GitHub Pages atualiza o site automaticamente em 1 a 2 minutos após o commit — não é preciso repetir a configuração de Settings → Pages.

## Publicando a Wiki também

Se você quiser subir as páginas desta wiki para o GitHub:
1. No repositório, clique na aba **Wiki** (no menu superior, ao lado de Code, Issues, Pull requests).
2. Clique em **Create the first page** (ou **New Page**, se já existir alguma).
3. Para cada página, dê o título exatamente como o nome do arquivo sem a extensão `.md` (ex.: título "Guia Rapido" para o arquivo `Guia-Rapido.md`) e cole o conteúdo correspondente.
4. Alternativamente, clone o repositório da wiki (ele é separado do repositório principal) e suba os arquivos `.md` de uma vez:
   ```bash
   git clone https://github.com/labiel1jr/avaliacaofisicapersonalgraziellemartins.wiki.git
   cd avaliacaofisicapersonalgraziellemartins.wiki
   # copie todos os arquivos .md desta wiki para dentro desta pasta
   git add .
   git commit -m "adiciona páginas da wiki"
   git push origin master
   ```
   > O repositório da wiki só existe depois que pelo menos uma página é criada pela interface do GitHub — crie a "Home" pelo site primeiro, depois use o clone para adicionar o restante.

## Domínio próprio (opcional)

Caso a Grazielle já tenha um domínio (ex.: `avaliacao.gmpersonal.com.br`), é possível apontá-lo para o GitHub Pages:
1. No provedor onde o domínio foi registrado, crie um registro CNAME apontando para `labiel1jr.github.io`.
2. No repositório, em **Settings → Pages → Custom domain**, digite o domínio e salve.
3. Esse passo é opcional e pode ser feito a qualquer momento — o link padrão do GitHub Pages continua funcionando de qualquer forma.
