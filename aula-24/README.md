# Aula 24: Projeto final: fork, PR, CI e release

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Fazer o ciclo completo em uma cópia de um repositório.

## Quando usar
Para praticar e montar portfólio.

## Passo a passo
Troque `MarcosProchnow` pelo seu usuário.

### 1. Fazer o fork
```
gh repo fork octocat/Spoon-Knife --clone
cd Spoon-Knife
git remote -v
```
![fork](img/01-fork.png)

### 2. Mudança e teste em um ramo
A primeira linha libera o Actions no fork.
```
gh api -X PUT repos/MarcosProchnow/Spoon-Knife/actions/permissions -F enabled=true -f allowed_actions=all
git switch -qc minha-contribuicao
echo '<p>Contribuição do curso</p>' >> index.html
mkdir -p .github/workflows
cat > .github/workflows/verificar.yml <<'FIM'
name: Verificar
on: pull_request
permissions:
  contents: read
jobs:
  verificar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: grep -q "Contribuição" index.html
FIM
```

### 3. Pull request dentro do fork
```
git add .
git commit -qm "Minha contribuição"
git push -qu origin minha-contribuicao
gh pr create -R MarcosProchnow/Spoon-Knife --base main --head minha-contribuicao --title "Minha contribuição" --body "Projeto final"
```

### 4. Conferir e juntar
```
gh pr checks minha-contribuicao -R MarcosProchnow/Spoon-Knife --watch
gh pr merge minha-contribuicao -R MarcosProchnow/Spoon-Knife --squash
```
![merge](img/02-merge.png)

### 5. Release
```
gh release create v1.0.0 -R MarcosProchnow/Spoon-Knife --title "Projeto final" --notes "Fork, PR, CI e release."
```
![release](img/03-release.png)

## Resultado esperado
Pull request juntado e release v1.0.0 no seu fork.

## Cuidados
- Confira o destino do pull request: sem `-R`, o `gh` pode usar o repositório original.

## O que não foi testado
- Nenhum pull request foi enviado ao projeto original.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 24](https://youtu.be/kdmvO9ryjqI) (disponível a partir de 26/02/2027, 9h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
