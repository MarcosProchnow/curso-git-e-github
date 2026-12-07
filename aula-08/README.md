# Aula 08: fetch, rebase e conflitos

macOS com `git version 2.54.0 (Apple Git-157)`.

## Objetivo
Olhar as novidades antes de juntar, organizar o histórico com rebase e resolver um conflito.

## Quando usar
Quando você e outra pessoa mudam o mesmo projeto.

## Passo a passo
O ponto de partida é um repositório `receitas` ligado a um servidor de treino (uma pasta local), onde um colega fictício também envia commits.

### 1. Olhar sem mexer
```
git fetch
git status -sb
git log --oneline main..origin/main
```
Os arquivos não mudam.

![fetch](img/01-fetch.png)

### 2. Juntar
```
git merge origin/main
ls
```
`git pull` faz o fetch e a junção de uma vez.

### 3. Quando os dois avançam
```
echo "Servir frio" > servir.txt
git add servir.txt
git commit -m "Adiciona como servir"
git fetch
git log --oneline --graph --all
```

![caminhos](img/02-caminhos.png)

### 4. Rebase
```
git rebase origin/main
git log --oneline --graph --all
```
O seu commit passa para cima do trabalho do colega.

![rebase](img/03-rebase.png)

### 5. Conflito
```
git commit -am "Usa meia xicara"
git fetch
git rebase origin/main
```
Antes do commit, a linha do açúcar foi alterada. O colega mudou a mesma linha.

![conflito](img/04-conflito.png)

### 6. Ler as marcas
```
cat bolo.txt
```
No rebase, a parte `HEAD` (de cima) é a versão que já estava no servidor. A de baixo é o seu commit.

![marcas](img/05-marcas.png)

### 7. Resolver e continuar
```
git add bolo.txt
git rebase --continue
git log --oneline --graph
git push
```
Antes do `add`, edite o arquivo em qualquer editor e apague as marcas. Para desistir: `git rebase --abort`.

![push](img/06-push.png)

## Resultado esperado
O histórico fica em uma linha só e o `push` é aceito.

## Cuidados
- O rebase recria os commits. Não use em commits que outras pessoas já receberam.

## O que não foi testado
- O servidor é uma pasta local, não o GitHub.
- `git rebase --abort` foi citado, não executado.
- Windows e Linux: não testados.

## Vídeo
- [Assistir à aula 08](https://youtu.be/7kJIYFrbliA) (disponível a partir de 01/01/2027)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)

[Voltar ao índice](../README.md)
