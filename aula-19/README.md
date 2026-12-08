# Aula 19: CD: deploy no GitHub Pages

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Publicar um site automaticamente a cada push.

## Quando usar
Em sites estáticos, como portfólio e documentação.

## Passo a passo
Troque `MarcosProchnow/curso-git-pratica` pelo seu repositório.

### 1. Criar a página e ligar o Pages
```
mkdir site
echo '<meta charset=utf-8><h1>Minha primeira publicação</h1>' > site/index.html
gh api -X POST repos/MarcosProchnow/curso-git-pratica/pages -f build_type=workflow -q .html_url
```
No site: **Settings > Pages**, origem **GitHub Actions**.

![pages](img/01-pages.png)

### 2. Criar o workflow
```
cat > .github/workflows/site.yml <<'FIM'
name: Site
on:
  push:
    branches: [main]
    paths: [site/**]
  workflow_dispatch:
permissions:
  pages: write
  id-token: write
  contents: read
jobs:
  publicar:
    runs-on: ubuntu-latest
    environment: github-pages
    steps:
      - uses: actions/checkout@v7
      - uses: actions/upload-pages-artifact@v5
        with:
          path: site
      - uses: actions/deploy-pages@v5
FIM
```

### 3. Enviar e acompanhar
```
git add .
git commit -qm "Publica o site"
git push -q
ID=$(gh run list --workflow site.yml -L 1 --json databaseId -q '.[0].databaseId')
gh run watch $ID --exit-status
```

### 4. Atualizar o texto
No Linux, use `sed -i` sem as aspas vazias.
```
sed -i '' 's/primeira/segunda/' site/index.html
git commit -qam "Atualiza o site"
git push -q
ID=$(gh run list --workflow site.yml -L 1 --json databaseId -q '.[0].databaseId')
gh run watch $ID --exit-status
curl -s "https://marcosprochnow.github.io/curso-git-pratica/?v=2"
```
![publicado](img/02-publicado.png)

![actions](img/03-actions.png)

## Resultado esperado
O endereço do Pages responde com o texto novo.

## Cuidados
- Tudo que for publicado no Pages é público.

## O que não foi testado
- Domínio próprio não foi testado.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 19](https://youtu.be/XRo9ZZp0YbE) (disponível a partir de 10/02/2027, 9h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
