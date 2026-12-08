# Aula 15: GitHub Actions: workflow, eventos, jobs e runners

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Entender as quatro peças do GitHub Actions e rodar o primeiro workflow.

## Quando usar
Quando uma tarefa precisa rodar sozinha a cada envio ou por um disparo manual.

## Passo a passo
Em um repositório seu já clonado.

### 1. Criar `.github/workflows/ola.yml`
```yaml
name: Olá
on:
  push:
    branches: [main]
  workflow_dispatch:
jobs:
  ola:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Olá, Actions"
  depois:
    needs: ola
    runs-on: ubuntu-latest
    steps:
      - run: uname -a
```
![workflow](img/01-workflow.png)

### 2. Enviar
```
git add .github
git commit -qm "Primeiro workflow"
git push -q
```

### 3. Acompanhar e ler os logs
```
ID=$(gh run list --workflow ola.yml -L 1 --json databaseId -q '.[0].databaseId')
gh run watch $ID --exit-status
gh run view $ID --log
```
![logs](img/02-logs.png)

Na aba **Actions** aparecem a lista de execuções e os dois jobs em ordem.

![jobs](img/03-jobs.png)

### 4. Disparar à mão
```
gh workflow run ola.yml
gh run list --workflow ola.yml --json event,status,displayTitle
```

## Resultado esperado
Duas execuções com sucesso: uma do evento `push` e outra do `workflow_dispatch`.

## Cuidados
- Em repositório privado, as execuções consomem uma cota mensal.

## O que não foi testado
- Runners de Windows, de macOS e runner próprio foram só citados.
- Na gravação, `gh run watch` encontrou a execução já terminada.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 15](https://youtu.be/QM6kO9kE99A) (disponível a partir de 27/01/2027, 9h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
