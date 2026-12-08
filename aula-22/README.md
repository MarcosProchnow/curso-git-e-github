# Aula 22: Releases, tags e versionamento semântico

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Marcar versões e publicar o que mudou.

## Quando usar
Sempre que outras pessoas usam o seu projeto.

## Passo a passo
No formato MAIOR.MENOR.CORREÇÃO: quebra de uso, novidade compatível e conserto.

### 1. Criar e enviar uma tag
```
git tag -a v1.0.0 -m "Primeira versão"
git push -q origin v1.0.0
git tag -n
```
![tag](img/01-tag.png)

### 2. Publicar a release
```
gh release create v1.0.0 --title "Versão 1.0.0" --notes "Primeira versão publicada."
```

### 3. Adicionar uma novidade por pull request
```
git switch -qc funcao-dobro
printf '\ndef dobro(a):\n    return a * 2\n' >> calc.py
git commit -qam "Adiciona a função dobro"
git push -qu origin funcao-dobro
gh pr create --title "Adiciona a função dobro" --body "Novidade"
gh pr merge --squash --delete-branch
```

### 4. Nova versão com notas automáticas
```
git tag -a v1.1.0 -m "Função dobro"
git push -q origin v1.1.0
gh release create v1.1.0 --title "Versão 1.1.0" --generate-notes
```
![release](img/02-release.png)

![notas](img/03-notas.png)

## Resultado esperado
Duas releases, e a segunda lista o pull request nas notas.

## Cuidados
- Não mude uma tag que já foi publicada.

## O que não foi testado
- Anexar arquivos à release não foi testado.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 22](https://youtu.be/vjjSn6Oy_CI) (disponível a partir de 19/02/2027, 9h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
