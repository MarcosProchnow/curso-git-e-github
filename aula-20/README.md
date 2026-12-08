# Aula 20: Workflows reutilizáveis, cron e Dependabot

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Escrever um workflow uma vez, agendar execuções e receber propostas de atualização.

## Quando usar
Quando o mesmo passo se repete ou precisa rodar em horário marcado.

## Passo a passo
Em um repositório seu já clonado.

### 1. Workflow que pode ser chamado
```
cat > .github/workflows/saudacao.yml <<'FIM'
name: Saudacao
on:
  workflow_call:
    inputs:
      nome:
        type: string
        required: true
jobs:
  ola:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Olá, ${{ inputs.nome }}"
FIM
```

### 2. Workflow que chama, com cron
```
cat > .github/workflows/rotina.yml <<'FIM'
name: Rotina
on:
  schedule:
    - cron: '0 12 * * 1-5'
  workflow_dispatch:
jobs:
  turma-a:
    uses: ./.github/workflows/saudacao.yml
    with:
      nome: turma A
  turma-b:
    uses: ./.github/workflows/saudacao.yml
    with:
      nome: turma B
FIM
```
![rotina](img/01-rotina.png)

### 3. Enviar e disparar à mão
```
git add .github
git commit -qm "Rotina reutilizando workflow"
git push -q
gh workflow run rotina.yml
ID=$(gh run list --workflow rotina.yml -L 1 --json databaseId -q '.[0].databaseId')
gh run watch $ID --exit-status
```
![jobs](img/02-jobs.png)

### 4. Ligar o Dependabot
```
cat > .github/dependabot.yml <<'FIM'
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
  - package-ecosystem: pip
    directory: /
    schedule:
      interval: weekly
FIM
git add .github
git commit -qm "Liga o Dependabot"
git push -q
```
![dependabot](img/03-dependabot.png)

### 5. Remover o agendamento do teste
```
git rm -q .github/workflows/rotina.yml
git commit -qm "Remove o agendamento"
git push -q
```

## Resultado esperado
Uma execução com dois jobs, vindos do mesmo workflow.

## Cuidados
- O cron usa UTC e pode atrasar.

## O que não foi testado
- A execução no horário agendado não foi observada.
- Nenhum pull request do Dependabot foi mostrado.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 20](https://youtu.be/BsurM0A5tw0) (disponível a partir de 12/02/2027, 9h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
