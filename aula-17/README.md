# Aula 17: Secrets, variables e environments

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Guardar configuração fora do código e pedir aprovação antes de um job de publicação.

## Quando usar
Quando o workflow usa um valor que muda, uma senha ou publica em produção.

## Passo a passo
Troque `SEU_USUARIO/SEU_REPOSITORIO` pelo seu. Use só valores falsos no teste.

### 1. Criar a variable e o secret
```
gh variable set SAUDACAO --body "Olá, turma"
gh secret set TOKEN_EXEMPLO --body "senha-falsa-123"
gh variable list
gh secret list
```
![listas](img/01-listas.png)

### 2. Criar o environment com revisor
```
gh api -X PUT repos/SEU_USUARIO/SEU_REPOSITORIO/environments/producao -F "reviewers[][type]=User" -F "reviewers[][id]=$(gh api user -q .id)" --silent
```
No site: **Settings > Environments**.

### 3. Criar `.github/workflows/ambiente.yml`, enviar e disparar
```yaml
name: Ambiente
on: workflow_dispatch
jobs:
  mostrar:
    runs-on: ubuntu-latest
    steps:
      - run: echo "${{ vars.SAUDACAO }}"
      - run: echo "Token ${{ secrets.TOKEN_EXEMPLO }}"
  publicar:
    needs: mostrar
    environment: producao
    runs-on: ubuntu-latest
    steps:
      - run: echo "Publicando"
```
```
git add .
git commit -qm "Workflow com ambiente"
git push -q
gh workflow run ambiente.yml
```
O job `publicar` fica esperando.

![espera](img/02-espera.png)

### 4. Aprovar
```
ID=$(gh run list --workflow ambiente.yml -L 1 --json databaseId -q '.[0].databaseId')
ENVID=$(gh api repos/SEU_USUARIO/SEU_REPOSITORIO/environments/producao -q .id)
gh api -X POST repos/SEU_USUARIO/SEU_REPOSITORIO/actions/runs/$ID/pending_deployments -F "environment_ids[]=$ENVID" -f state=approved -f comment="Pode publicar" --silent
gh run watch $ID --exit-status
gh run view $ID --log
```
![log](img/03-log.png)

### 5. Limpar
```
gh secret delete TOKEN_EXEMPLO
gh variable delete SAUDACAO
gh api -X DELETE repos/SEU_USUARIO/SEU_REPOSITORIO/environments/producao
```

## Resultado esperado
A variable aparece no log, o secret vira `***` e o job de produção só roda depois da aprovação.

## Cuidados
- Não escreva um secret no log de propósito: o mascaramento tem limites.

## O que não foi testado
- O botão **Review deployments** do site foi só citado; a aprovação foi pelo terminal.
- Revisor obrigatório foi testado só em repositório público.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 17](https://youtu.be/a5QcwGSYlF4) (disponível a partir de 03/02/2027, 9h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
