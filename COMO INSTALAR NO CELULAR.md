# 📱 Livros da Kariny no celular

A pasta **`app-celular/`** é a versão da biblioteca que pode ser instalada no celular.
Ela funciona sem o `server.py`: os livros, as capas e as marcações ficam guardados no próprio aparelho.
Depois de instalado, o app abre mesmo sem internet.

## 1. Publicar o app (uma vez só)

O celular só instala o app se ele estiver num endereço **https://**.
O serviço de hospedagem guarda apenas os arquivos do app. **Os seus livros nunca são enviados para lá.**

### Opção mais fácil: Netlify (grátis)

1. Crie uma conta grátis em <https://app.netlify.com>.
2. Abra <https://app.netlify.com/drop>.
3. Arraste a pasta **`app-celular`** inteira para a página.
4. O Netlify mostra um endereço como `https://nome-aleatorio.netlify.app`. Esse é o endereço do seu app.
   Em *Site configuration → Change site name* você pode trocar por um nome mais fácil.

### Outra opção: GitHub Pages (grátis)

1. Crie um repositório no GitHub e envie o **conteúdo** da pasta `app-celular` (o `index.html` precisa ficar na raiz).
2. Em *Settings → Pages*, escolha a branch `main` e a pasta `/ (root)`.
3. O endereço será `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

## 2. Instalar no celular

**Android (Chrome):** abra o endereço, toque no botão **⤓ Instalar** do app (ou em ⋮ → *Instalar app*).

**iPhone (Safari):** abra o endereço, toque em **Compartilhar** → **Adicionar à Tela de Início**.

## 3. Usar

- **Adicionar livros:** toque em **+ Adicionar**, depois em *Escolher arquivos*, e escolha PDFs/EPUBs da pasta Downloads, do app Arquivos, do Drive etc.
- **Virar a página:** deslize o dedo para os lados ou toque nas setas ‹ ›.
- **Grifar:** segure o dedo sobre o texto, ajuste a seleção e escolha uma cor na barra que aparece embaixo.
- **Livro por link:** funciona com alguns sites. Outros bloqueiam. Nesse caso, baixe pelo navegador e use *Escolher arquivos*.

## Levar os livros do computador para o celular

1. No computador, clique com o botão direito na pasta **`acervo`** → *Compactar para arquivo ZIP*.
2. Mande o `.zip` para o celular (Drive, WhatsApp, cabo USB…).
3. No app do celular, toque em **⚙** → **Importar backup (.zip)**.

Os livros, capas, marcações e a página onde você parou vêm junto.

## Backup do celular

Em **⚙ → Exportar backup (.zip)**. Guarde o arquivo no Drive ou no computador.
**Importante:** se você desinstalar o app ou limpar os dados do navegador, os livros guardados no celular são apagados. Faça backup de vez em quando.

O `.zip` tem o mesmo formato da pasta `acervo`. Para levar os livros do celular de volta ao computador,
descompacte o arquivo e junte o conteúdo à pasta `acervo` (feche o app do computador antes).
Atenção: o `dados/biblioteca.json` do backup substitui o do computador.

## Testar no computador antes de publicar

Dê dois cliques em **`Testar app do celular.bat`**. O app abre em <http://localhost:8766/>.
Os livros desse teste ficam guardados no navegador do computador, separados da biblioteca normal.

## Para desenvolvedores

- `storage.js`: guarda tudo no IndexedDB (substitui as rotas `/api/*` do `server.py`).
- `sw.js`: service worker que guarda os arquivos do app para uso sem internet.
  **Sempre que mudar algum arquivo do app, aumente `VERSAO` em `sw.js`** (ex.: `mb-v2`). Sem isso, os celulares podem continuar com a versão antiga.
- `manifest.webmanifest` e `icones/`: nome, cores e ícones do app instalado.
- Gerar um APK para a Play Store: dá para empacotar esta pasta com o [Capacitor](https://capacitorjs.com) ou o [PWABuilder](https://www.pwabuilder.com).
