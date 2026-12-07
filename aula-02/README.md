# Aula 02: Primeiro repositório: init, status, add, commit e log

macOS com `git version 2.54.0 (Apple Git-157)`.

## Objetivo
Criar um repositório do zero e terminar com um histórico de três commits.

## Quando usar
É o ciclo de todo dia: editar, conferir, preparar, gravar e consultar.

O Git trabalha com três áreas:

| Área | O que fica nela | Como se avança |
|---|---|---|
| Pasta de trabalho | Arquivos que você cria e edita | `git add` leva para o stage |
| Stage | O que vai entrar no próximo commit | `git commit` grava no repositório |
| Repositório | Commits gravados | `git log` consulta |

## Passo a passo

### 1. Criar o repositório
```
mkdir receitas
cd receitas
git init
ls -a
```
Aparece a pasta escondida `.git`, onde fica o histórico.

![git init](img/01-init.png)

### 2. Primeiro commit
```
echo "# Receitas" > README.md
git status
git add README.md
git status
git commit -m "Cria o README"
```
Antes do `git add`, o arquivo aparece em vermelho como não rastreado (untracked). Depois, em verde, na lista do que será gravado.

![status, add e commit](img/02-status-add-commit.png)

### 3. Dois arquivos de uma vez
```
echo "Bolo de cenoura" > bolo.txt
echo "Pao de queijo" > pao.txt
git add .
git status -s
git commit -m "Adiciona duas receitas"
```
Na versão curta do status, a letra A marca arquivo adicionado ao stage.

![dois arquivos](img/03-dois-arquivos.png)

### 4. Ver a mudança antes de gravar
```
echo "3 cenouras" >> bolo.txt
git status
git diff
git add bolo.txt
git commit -m "Adiciona ingredientes do bolo"
```
No `git diff`, linhas com `+` foram adicionadas e linhas com `-` foram removidas.

![git diff](img/04-diff.png)

### 5. Consultar o histórico
```
git log
git log --oneline
git log --oneline -n 2
```
![git log](img/05-log.png)

## Resultado esperado
Três commits na lista, do mais novo para o mais antigo.

## Cuidados
- `git add .` prepara tudo o que mudou na pasta. Confira com `git status` antes do commit.
- Apagar a pasta `.git` apaga o histórico, mas não os arquivos do projeto.
- Escreva mensagens que digam o que a mudança faz.
- Quando a lista do `git log` é grande, o Git abre um leitor de páginas. Use as setas e aperte q para sair.

## O que não foi testado
- O leitor de páginas do `git log` não foi mostrado: a gravação usou `GIT_PAGER=cat`.
- Windows e Linux: não testados.

## Vídeo
- [Assistir à aula 02](https://youtu.be/uuDqOFsOLfQ) (disponível a partir de 11/12/2026)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)

[Voltar ao índice](../README.md)
