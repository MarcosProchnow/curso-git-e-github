# Aula 05: reflog, blame, bisect e cherry-pick

macOS com `git version 2.54.0 (Apple Git-157)`.

## Objetivo
Descobrir quem mudou uma linha, achar o commit que trouxe um problema, trazer um único commit de outra branch e recuperar um commit apagado.

## Quando usar
Quando algo quebrou e você não sabe desde quando, ou quando um commit parece perdido.

## Passo a passo
O ponto de partida é um repositório `receitas` com cinco commits no arquivo `bolo.txt`. O quarto commit, de um colega fictício, colocou "10 quilos de sal". Existe também a branch `melhorias`, com a cobertura e um rascunho.

### 1. Ver quem mudou cada linha
```
git blame --date=short bolo.txt
```
Cada linha mostra o commit, o autor e a data. Serve para saber a quem perguntar.

![blame](img/01-blame.png)

### 2. Procurar o commit do problema
```
git bisect start
git bisect bad
git bisect good HEAD~4
```
A versão atual está ruim e a de quatro commits atrás estava boa. O Git pula para o meio.

![bisect-inicio](img/02-bisect-inicio.png)

### 3. Responder até achar
```
cat bolo.txt
git bisect good
cat bolo.txt
git bisect bad
git bisect reset
```
O Git aponta o primeiro commit com problema. O `reset` devolve você à `main`.

![bisect-fim](img/03-bisect-fim.png)

### 4. Trazer um só commit
```
git log --oneline -3 melhorias
git cherry-pick melhorias~1
ls
```
Só a cobertura vem para a `main`. O rascunho fica na branch.

![cherry-pick](img/04-cherry-pick.png)

### 5. Recuperar o que sumiu
```
git reset --hard HEAD~1
git log --oneline -3
ls
git reflog -2
git reset --hard HEAD@{1}
git log --oneline -3
ls
```
O `reflog` lista os movimentos do repositório. `HEAD@{1}` é o estado de antes do reset.

![reflog](img/05-reflog.png)

![recuperado](img/06-recuperado.png)

## Resultado esperado
O commit da cobertura e o arquivo voltam depois do reset.

## Cuidados
- O `reflog` existe só no seu computador e as entradas antigas são apagadas com o tempo.
- Ele não recupera o que nunca entrou em um commit.
- `git reset --hard` apaga mudanças. Pratique em um repositório de teste.

## O que não foi testado
- Cherry-pick com conflito não foi testado.
- O prazo de expiração do reflog vem da documentação, não foi reproduzido.
- Windows e Linux: não testados.

## Vídeo
- [Assistir à aula 05](https://youtu.be/KJLQPRBnQ_I) (disponível a partir de 23/12/2026)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)

[Voltar ao índice](../README.md)
