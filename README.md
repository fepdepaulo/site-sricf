# SRICF · Colégios Alexandria, Dei Glori e Valhalla

Plataforma de gestão e biblioteca dos Colégios Alexandria, Dei Glori e Valhalla da Societas Rosicruciana in Civitatibus Foederatis. Não é o site oficial da SRICF.

## Estrutura

- `index.html`: página única, com HTML, CSS e JavaScript embutidos (com as imagens em `img/`).
- `.github/workflows/pages.yml`: publica o site automaticamente no GitHub Pages a cada push na `main`.
- `.nojekyll`: faz o GitHub Pages servir os arquivos como estão.

## Ver localmente

Abra `index.html` no navegador, ou rode `python3 -m http.server` na pasta e acesse http://localhost:8000.

## Publicar

No GitHub: Settings → Pages → Source: **GitHub Actions**. Depois do primeiro push, o endereço aparece nessa mesma tela.
