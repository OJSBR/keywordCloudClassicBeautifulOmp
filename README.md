> ## ⚠️ This repository is archived
>
> Since **1.0.3.0** the OJS and the OMP editions of this plugin are the same code, in
> **[OJSBR/keywordCloudClassicBeautiful](https://github.com/OJSBR/keywordCloudClassicBeautiful)**.
> One package installs on OJS 3.5 and on OMP 3.5. Get new versions there; the releases below stay
> available for older installations.
>
> ## ⚠️ Este repositório está arquivado
>
> A partir da **1.0.3.0**, as edições OJS e OMP deste plugin são o mesmo código, em
> **[OJSBR/keywordCloudClassicBeautiful](https://github.com/OJSBR/keywordCloudClassicBeautiful)**.
> Um pacote só instala no OJS 3.5 e no OMP 3.5. Baixe as versões novas lá; as releases abaixo
> continuam disponíveis para instalações antigas.

# Keyword Cloud (Classic · Beautiful) — OMP plugin

[![OMP](https://img.shields.io/badge/OMP-3.5-brightgreen)](https://pkp.sfu.ca/omp/)
[![Version](https://img.shields.io/badge/version-1.0.2.1-blue)](version.xml)
[![License](https://img.shields.io/badge/license-GPL--3.0-lightgrey)](LICENSE)

**⬇️ Install package:** [OMP 3.5](https://github.com/OJSBR/keywordCloudClassicBeautifulOmp/releases/download/1.0.2.1/keywordCloudClassicBeautiful-1.0.2.1.tar.gz) — or browse all [Releases](../../releases).

A **block plugin** for **Open Monograph Press (OMP)** that renders a **real, packed keyword
cloud** in the sidebar — where each keyword is **sized and coloured by how often it is used**
across the press's published books. It restores the **classic behaviour** (the most-used
keywords stand out), which was lost in later versions, and renders it **entirely from a
bundled library — no external CDN**, so it can never break from a remote library change.

> **Based on the original `keywordCloud` block plugin** — part of the **Public Knowledge
> Project (PKP)**, © **Simon Fraser University** and © **John Willinsky**, and maintained in
> recent years by **[Lepidus Tecnologia](https://lepidus.com.br)** — and on the
> **[wordcloud2.js](https://github.com/timdream/wordcloud2.js)** layout engine by **Tim
> Guan-tin Chien and contributors** (MIT). Reimplemented for PKP 3.4/3.5 and maintained by
> **[OJSBR](https://ojsbr.com)** — full details in the
> [Credits & acknowledgements](#credits--acknowledgements) section.

![Keyword cloud: keywords sized, coloured and packed by how often they are used, each one lifting off the canvas as the pointer reaches it](snapshot.gif)

<sub>Recorded on an OJS journal ([Revista Interface Tecnológica](https://revista.fatectq.edu.br/interfacetecnologica), FATEC Taquaritinga) with its real keywords; the OMP edition renders identically from the press's book keywords.</sub>

## Compatibility & branches

| OMP version | Branch | Plugin release |
|-------------|--------|----------------|
| OMP 3.5.x   | [`stable-3_5_0`](../../tree/stable-3_5_0) *(default)* | 1.0.2.1 |

**Looking for the OJS edition?** It lives in its own repository,
[OJSBR/keywordCloudClassicBeautiful](https://github.com/OJSBR/keywordCloudClassicBeautiful)
(OJS 3.4 and 3.5). This repository is the same plugin with the terminology of a book publisher.
The keyword data model (`controlledVocab` of type `submissionKeyword` on publications) is
identical in both applications, so no query had to change.

## What it does

- **Frequency sizing (the classic behaviour)** — the more books use a keyword, the larger
  it appears. Sizes are mapped with a square-root scale so the mid-range stays readable
  instead of a couple of giants drowning everything else.
- **A real packed cloud** — words are laid out packed together at **varied positions and
  rotations** (horizontal, vertical and **diagonal**), not a flat list.
- **Colourful** — a tasteful multi-colour palette (size carries the frequency, colour adds
  variety). Three palettes to choose from.
- **Hover emphasis** — hovering a keyword gently highlights it **in place, at its own angle**,
  and it is **clickable** — each keyword links to the catalogue search for that term.
- **Configurable** — block size, an explicit **vertical height**, rotation mode, colour
  palette, font family, number of keywords, smallest/largest font size, and a sample-when-empty
  toggle. All from the plugin settings modal.
- **Sample when empty** — on a press with no published keywords yet, it shows a representative
  sample cloud (clearly labelled) so the sidebar still looks right.
- **Self-contained & robust** — the layout library is **vendored inside the plugin**; nothing is
  fetched from a CDN at run time. No core patching.
- **Accessible & SEO-friendly** — degrades to a real `<ul>` of keyword links when JavaScript is
  off (that same list is the data source for the canvas).
- **Multilingual** — ships in **7 languages**: English, Portuguese (Brazil), **Portuguese
  (Portugal)**, Spanish, French, Italian and German.

## Requirements

- The theme in use must render a sidebar — that is, it must call the
  `Templates::Common::Sidebar` hook (the stock OMP `default` theme does). A custom theme that
  drops the sidebar will not display any block plugin, this one included.
- Keyword links point at OMP's search. For results to come back, the monograph search index
  must be populated (`php tools/rebuildSearchIndex.php` if in doubt).

## Installation

1. Download the release above (or clone the branch).
2. Install via **Settings → Website → Plugins → Upload A New Plugin**, or extract the folder
   into `plugins/blocks/` so you get `plugins/blocks/keywordCloudClassicBeautiful/`.
3. Enable **Keyword Cloud (Classic) — OJSBR** under the *Blocks* plugins list, then place it in
   **Settings → Website → Appearance → Sidebar**.

> **Keep the folder name.** PKP 3.5 derives the plugin's class namespace from its installation
> directory, so the folder must be `keywordCloudClassicBeautiful` — the `Omp` suffix belongs to
> the repository name only. The release tarball already unpacks with the right name.

## Configuration

The plugin's options (gear icon on the Plugins list) are:

| Setting | What it controls |
|---------|------------------|
| **Block size** | Overall size (small / medium / large), as a proportion of the sidebar width. |
| **Block height (px)** | Explicit vertical height; `0` = automatic (from block size). |
| **Rotation** | Horizontal only · horizontal + vertical · **varied (with diagonals)**. |
| **Colour palette** | Soft · vibrant · monochrome (blue). |
| **Font** | Serif · sans-serif · rounded. |
| **Number of keywords** | How many of the most-used keywords to show. |
| **Smallest / largest font size** | The px range mapped from least- to most-frequent. |
| **Sample when empty** | Show a sample cloud when the press has no keywords yet. |

## How it works (technical)

- It reads the **submission keywords** (`controlledVocab` of type `submissionKeyword`) of every
  **published** publication in the press, per locale, and counts how many publications use
  each keyword.
- Font size, weight, colour and opacity are computed **server-side** in PHP; the cloud is packed
  **client-side** on a `<canvas>` using a bundled copy of **wordcloud2.js**.
- To let the hover highlight sit **at each word's real angle**, the bundled library carries a
  tiny, documented patch that exposes the per-word rotation to the `hover()` callback
  (marked `/* OJSBR patch */`).
- Results are cached for two days (`Cache::remember`).

## Languages

Ships in **7 languages**: English, Portuguese (Brazil), Portuguese (Portugal), Spanish, French,
Italian and German. Note the French folder is `locale/fr` — PKP 3.5 has no `fr_FR` locale, so a
`fr_FR` folder would never be loaded.

## Tests

Verified on **OMP 3.5.0.4** against a live press with **406 published monographs** and **1,185
distinct keywords** in `pt_BR`: the cloud renders 40 links at both sidebar and full width, loads
no external resource, and each keyword reaches the catalogue search with real results.

## Credits & acknowledgements

This plugin stands on the shoulders of earlier work, and we thank the developers who came before:

- **The original `keywordCloud` block plugin** — part of the **Public Knowledge Project
  (PKP)** ecosystem, © **Simon Fraser University** and © **John Willinsky**, and maintained in
  recent years by **[Lepidus Tecnologia](https://lepidus.com.br)**. Their plugin established the
  idea, the keyword-aggregation approach and the PKP integration. This edition reimplements it
  for 3.5 and **restores the classic frequency-based sizing**.
- **[wordcloud2.js](https://github.com/timdream/wordcloud2.js)** — the word-cloud layout engine,
  © **Tim Guan-tin Chien and contributors**, released under the **MIT license**. It is bundled in
  `js/wordcloud2.js` (with a small documented patch) and is **not** fetched from any CDN.
- **The Public Knowledge Project (PKP)** — for OMP, its controlled-vocabulary/keyword data model
  and the plugin framework this builds on.
- **This OJSBR edition** — the 3.5 reimplementation, the restored frequency sizing, the
  self-contained rendering, the in-place hover highlight, the settings panel, the multilingual
  packaging and the OMP port — developed and maintained by **[OJSBR](https://ojsbr.com)**.

**Third-party licenses:** `js/wordcloud2.js` is distributed under the MIT license (see the header
of that file). All other files in this repository are distributed under the **GNU GPL v3**.

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and our
[Code of Conduct](CODE_OF_CONDUCT.md).

## License

Distributed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) and
[docs/COPYING](docs/COPYING). Bundled third-party code keeps its own license (see above).

---

## 🇧🇷 Português

Um **plugin de bloco** para o **Open Monograph Press (OMP)** que desenha uma **nuvem de
palavras-chave de verdade** na barra lateral — cada palavra com **tamanho e cor conforme a
frequência de uso** nos livros publicados da editora. Ele **restaura o comportamento clássico**
(as palavras mais usadas se destacam), perdido em versões posteriores, e renderiza tudo a partir
de uma **biblioteca embarcada — sem CDN externo**, então nunca quebra por causa de uma biblioteca
remota.

> **Baseado no plugin de bloco `keywordCloud` original** — parte do **Public Knowledge
> Project (PKP)**, © **Simon Fraser University** e © **John Willinsky**, mantido nos últimos
> anos pela **[Lepidus Tecnologia](https://lepidus.com.br)** — e no motor de layout
> **[wordcloud2.js](https://github.com/timdream/wordcloud2.js)** de **Tim Guan-tin Chien e
> colaboradores** (MIT). Reimplementado para o PKP 3.4/3.5 e mantido pela
> **[OJSBR](https://ojsbr.com)** — detalhes completos na seção
> [Créditos e agradecimentos](#créditos-e-agradecimentos).

### Compatibilidade e branches

| Versão do OMP | Branch | Release do plugin |
|---------------|--------|-------------------|
| OMP 3.5.x     | [`stable-3_5_0`](../../tree/stable-3_5_0) *(padrão)* | 1.0.2.1 |

**Procurando a versão de OJS?** Ela tem repositório próprio,
[OJSBR/keywordCloudClassicBeautiful](https://github.com/OJSBR/keywordCloudClassicBeautiful)
(OJS 3.4 e 3.5). Este repositório é o mesmo plugin com a terminologia de editora de livros. O
modelo de dados das palavras-chave (`controlledVocab` do tipo `submissionKeyword` nas
publicações) é idêntico nas duas aplicações, então nenhuma consulta precisou mudar.

### O que faz

- **Tamanho por frequência (o comportamento clássico)** — quanto mais livros usam uma
  palavra-chave, maior ela aparece. Escala de raiz quadrada para o meio-termo ficar legível.
- **Nuvem empacotada de verdade** — palavras encaixadas em **posições e rotações variadas**
  (horizontal, vertical e **diagonal**), não uma lista.
- **Colorida** — paleta multicor (o tamanho carrega a frequência, a cor dá variedade); três
  paletas à escolha.
- **Destaque no hover** — ao passar o mouse, a palavra ganha um leve realce **no lugar e no seu
  próprio ângulo**, e é **clicável** — leva à busca do catálogo por aquele termo.
- **Configurável** — tamanho do bloco, **altura vertical** explícita, modo de rotação, paleta,
  fonte, número de palavras, tamanhos mínimo/máximo de fonte e o modo de amostra.
- **Amostra quando vazio** — numa editora ainda sem palavras-chave, mostra uma nuvem de exemplo
  (identificada) para a barra lateral não ficar vazia.
- **Autocontido e robusto** — a biblioteca de layout fica **embarcada no plugin**; nada é buscado
  de CDN em tempo de execução. Sem alterar o núcleo do OMP.
- **Acessível e amigável a SEO** — degrada para uma `<ul>` real de links quando o JavaScript está
  desligado (essa mesma lista é a fonte de dados do canvas).
- **Multilíngue** — em **7 idiomas**: inglês, português (Brasil), **português (Portugal)**,
  espanhol, francês, italiano e alemão.

### Requisitos

- O tema em uso precisa desenhar barra lateral, ou seja, chamar o hook
  `Templates::Common::Sidebar` (o tema `default` do OMP chama). Um tema próprio que tenha
  removido a barra lateral não exibe **nenhum** plugin de bloco, este inclusive.
- Os links das palavras levam à busca do OMP. Para virem resultados, o índice de busca de
  monografias precisa estar populado (`php tools/rebuildSearchIndex.php` na dúvida).

### Instalação

Envie o pacote em **Configurações → Site → Plugins → Enviar novo plugin**, ou extraia a pasta em
`plugins/blocks/` (ficando `plugins/blocks/keywordCloudClassicBeautiful/`). Depois ative a
**Nuvem de Palavras-chave (Clássica) — OJSBR** na lista de plugins de *Bloco* e posicione o bloco
em **Configurações → Site → Aparência → Barra lateral**.

> **Não renomeie a pasta.** O PKP 3.5 deriva o namespace da classe do diretório de instalação,
> então a pasta precisa se chamar `keywordCloudClassicBeautiful` — o sufixo `Omp` é só do
> repositório. O pacote de release já descompacta com o nome certo.

### Idiomas

Em **7 idiomas**: inglês, português (Brasil), português (Portugal), espanhol, francês, italiano e
alemão. A pasta do francês é `locale/fr` — o PKP 3.5 não tem o locale `fr_FR`, então uma pasta
`fr_FR` nunca seria carregada.

### Testes

Verificado no **OMP 3.5.0.4** em uma editora real com **406 livros publicados** e **1.185
palavras-chave distintas** em `pt_BR`: a nuvem desenha 40 links tanto em largura de barra lateral
quanto em largura cheia, não carrega nada externo, e cada palavra chega à busca do catálogo com
resultados reais.

### Créditos e agradecimentos

Este plugin se apoia em trabalho anterior, e agradecemos a quem veio antes:

- **O plugin de bloco `keywordCloud` original** — parte do ecossistema do **Public
  Knowledge Project (PKP)**, © **Simon Fraser University** e © **John Willinsky**, mantido nos
  últimos anos pela **[Lepidus Tecnologia](https://lepidus.com.br)**. O plugin deles estabeleceu a
  ideia, a agregação de palavras-chave e a integração com o PKP. Esta edição o reimplementa para a
  3.5 e **restaura o dimensionamento clássico por frequência**.
- **[wordcloud2.js](https://github.com/timdream/wordcloud2.js)** — o motor de layout da nuvem, ©
  **Tim Guan-tin Chien e colaboradores**, sob licença **MIT**. Vem embarcado em `js/wordcloud2.js`
  (com um pequeno patch documentado) e **não** é buscado de nenhum CDN.
- **O Public Knowledge Project (PKP)** — pelo OMP, seu modelo de vocabulário controlado /
  palavras-chave e o framework de plugins.
- **Esta edição OJSBR** — a reimplementação para 3.5, o dimensionamento restaurado, a renderização
  autocontida, o destaque no hover, o painel de configurações, o empacotamento multilíngue e o
  porte para OMP — desenvolvida e mantida pela **[OJSBR](https://ojsbr.com)**.

**Licenças de terceiros:** `js/wordcloud2.js` é distribuído sob a licença MIT (veja o cabeçalho do
arquivo). Todos os demais arquivos deste repositório são distribuídos sob a **GNU GPL v3**.

### Licença

Distribuído sob a **GNU General Public License v3.0**. Veja [LICENSE](LICENSE) e
[docs/COPYING](docs/COPYING). Código de terceiros embarcado mantém sua própria licença (acima).
