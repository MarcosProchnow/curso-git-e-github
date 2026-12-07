# Aula 04: gitignore, stash, restore, reset e revert

macOS com `git version 2.54.0 (Apple Git-157)`.

## Objetivo
Ignorar arquivos, guardar um trabalho pela metade e desfazer mudanças e commits.

## Quando usar
Quando algo não saiu como você queria, ou quando um arquivo não deve ir para o repositório.

## Passo a passo
O ponto de partida é um repositório `receitas` com um commit do arquivo `bolo.txt`. A senha usada é de mentira.

### 1. Ignorar arquivos
```
echo "minha-senha-123" > segredo.txt
echo "rascunho" > teste.log
git status -s
echo "segredo.txt" > .gitignore
echo "*.log" >> .gitignore
git status -s
git add .gitignore
git commit -m "Ignora segredos e logs"
```
Depois do `.gitignore`, os dois arquivos somem do status. O próprio `.gitignore` vai para o repositório.

![gitignore](img/aula-04/01-gitignore.png)

### 2. Guardar um trabalho pela metade
```
echo "Cobertura de chocolate" >> bolo.txt
git stash
cat bolo.txt
git stash list
git stash pop
cat bolo.txt
```
O `stash` guarda a mudança e limpa a pasta. O `pop` traz de volta.

![stash](img/aula-04/02-stash.png)

### 3. Descartar uma mudança
Com a cobertura ainda no arquivo, sem commit:
```
git restore bolo.txt
cat bolo.txt
```
O arquivo volta ao último commit. Na gravação, este passo e os seguintes começaram de um repositório limpo.

![restore](img/aula-04/03-restore.png)

### 4. Desfazer o git add
```
echo "10 quilos de sal" >> bolo.txt
git add bolo.txt
git status -s
git restore --staged bolo.txt
git status -s
```
O arquivo sai da área de preparação, e a mudança continua nele.

![restore staged](img/aula-04/04-restore-staged.png)

### 5. Refazer o último commit
```
git restore bolo.txt
echo "Cobertura de chocolate" >> bolo.txt
git commit -am "Adiciona cobertura"
git reset --soft HEAD~1
git status -s
git commit -m "Adiciona a cobertura de chocolate"
git log --oneline
```
O commit sai do histórico e a mudança continua preparada.

![reset soft](img/aula-04/05-reset-soft.png)

### 6. Corrigir sem apagar a história
```
echo "10 quilos de sal" >> bolo.txt
git commit -am "Adiciona sal"
git revert HEAD --no-edit
cat bolo.txt
git log --oneline
```
O `revert` cria um commit que faz o contrário. É o caminho para commits já compartilhados.

![revert](img/aula-04/06-revert.png)

![histórico com revert](img/aula-04/07-revert-log.png)

### 7. Apagar commit e mudanças
```
echo "pimenta" >> bolo.txt
git commit -am "Adiciona pimenta"
git reset --hard HEAD~1
git log --oneline
cat bolo.txt
```
![reset hard](img/aula-04/08-reset-hard.png)

## Resultado esperado
A pimenta some do arquivo e do histórico. O erro do sal e a correção continuam registrados.

## Cuidados
- O `.gitignore` não vale para arquivos que o Git já acompanha. Se uma senha entrou em um commit, troque a senha.
- `git restore` descarta o que não foi salvo em commit.
- `git reset --hard` apaga mudanças. Não use em commits que outras pessoas já receberam.
- Pratique em um repositório de teste.

## O que não foi testado
- O `.gitignore` sobre arquivo já acompanhado não foi reproduzido; vem do comportamento documentado do Git.
- Revert com conflito não foi testado.
- Windows e Linux: não testados.

## Vídeo
- [Assistir à aula 04](https://youtu.be/xnUncLtQn1Q) (disponível a partir de 18/12/2026)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)

[Voltar ao índice](../README.md)
