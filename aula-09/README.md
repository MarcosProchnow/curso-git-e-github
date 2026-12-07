# Aula 09: Pull request: criar, revisar e juntar

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Propor uma mudança por pull request, revisar, comentar e fazer o merge.

## Quando usar
Quando a mudança precisa ser vista antes de entrar na branch principal.

## Passo a passo
É preciso ter o `gh` instalado e autenticado (`gh auth login`). Use um repositório seu: nos exemplos aparece o repositório de treino do curso, no qual só o dono consegue enviar.

### 1. Criar a branch
```
git clone https://github.com/MarcosProchnow/curso-git-pratica.git pratica
cd pratica
git switch -c cobertura
```
A `main` fica como está.

![branch](img/01-branch.png)

### 2. Mudar e enviar
```
echo "Cobertura de chocolate" >> bolo.txt
git commit -am "Adiciona a cobertura"
git push -u origin cobertura
```

### 3. Abrir o pull request
```
gh pr create --title "Adiciona a cobertura" --body "Cobertura na receita."
```
No site, o botão **Compare and pull request** faz a mesma coisa.

![pr](img/02-pr.png)

### 4. Revisar
```
gh pr diff 1
gh pr comment 1 --body "Conferi a receita, ficou bom."
```
Troque o `1` pelo número do seu pull request. No site, a revisão fica em **Files changed**.

![diff](img/03-diff.png)

### 5. Juntar
```
gh pr merge 1 --merge --delete-branch
git log --oneline --graph
```

![merge](img/04-merge.png)

## Resultado esperado
O pull request aparece como juntado e a branch é apagada.

## Cuidados
- O autor não consegue aprovar o próprio pull request.
- `--delete-branch` apaga a branch depois do merge.

## O que não foi testado
- Aprovar e pedir mudanças foram só apresentados.
- Windows e Linux: não testados.

## Vídeo
- [Assistir à aula 09](https://youtu.be/Dbl23VY5WnE) (disponível a partir de 06/01/2027)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
