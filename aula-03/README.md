# Aula 03: Branches e merge

macOS com `git version 2.54.0 (Apple Git-157)`.

## Objetivo
Trabalhar em linhas separadas, juntar o resultado e resolver um conflito.

## Quando usar
Quando você quer testar uma ideia sem estragar o que já funciona. A `main` é a receita que deu certo. A branch é o experimento. O merge junta os dois.

## Passo a passo
O ponto de partida é um repositório `receitas` com um commit do arquivo `bolo.txt`.

### 1. Criar uma branch
```
git branch
git switch -c cobertura
git branch
```
O asterisco mostra em qual branch você está.

![criar branch](img/01-criar-branch.png)

### 2. Commit na branch e merge simples
```
echo "Cobertura de chocolate" >> bolo.txt
git commit -am "Adiciona cobertura"
git switch main
cat bolo.txt
git merge cobertura
cat bolo.txt
```
Ao voltar para a `main`, a cobertura não aparece: ela está guardada na outra branch. Como a `main` não mudou nesse meio tempo, o merge é um avanço rápido (Fast-forward).

![fast-forward](img/02-fast-forward.png)

### 3. Quando as duas branches mudam
```
git switch -c suco
echo "Suco de laranja" > suco.txt
git add suco.txt
git commit -m "Adiciona o suco"
git switch main
echo "Pao de queijo" > pao.txt
git add pao.txt
git commit -m "Adiciona o pao de queijo"
git merge suco --no-edit
git log --oneline --graph
```
O Git cria um commit de merge, e o gráfico mostra a separação e o encontro.

![merge com gráfico](img/03-merge-graph.png)

### 4. Provocar um conflito
```
git switch -c acucar
echo "2 xicaras de acucar" >> bolo.txt
git commit -am "Usa duas xicaras de acucar"
git switch main
echo "1 xicara de acucar" >> bolo.txt
git commit -am "Usa uma xicara de acucar"
git merge acucar
git status
```
As duas branches mudaram o mesmo lugar do mesmo arquivo.

![conflito](img/04-conflito-status.png)

### 5. Ler as marcas
```
cat bolo.txt
```
Entre `<<<<<<< HEAD` e `=======` está o conteúdo da branch atual. Entre `=======` e `>>>>>>> acucar` está o que veio da outra.

![marcas do conflito](img/05-marcas.png)

### 6. Resolver
Em qualquer editor, deixe só o conteúdo certo e apague as três marcas. Depois:
```
git add bolo.txt
git commit --no-edit
```
Na gravação, o arquivo foi regravado com `printf` para ser rápido.

![resolvido](img/06-resolvido.png)

### 7. Apagar as branches já juntadas
```
git branch -d cobertura suco acucar
git branch
```
![apagar branches](img/07-apagar.png)

## Resultado esperado
Fica só a `main`, com todo o trabalho dentro.

## Cuidados
- `git commit -am` só prepara arquivos que o Git já acompanha. Arquivo novo precisa de `git add`.
- Faça o merge estando na branch que vai receber o trabalho.
- O `-d` minúsculo só apaga branch já incorporada.

## O que não foi testado
- `git merge --abort`, para desistir de um merge com conflito, só foi citado, não foi executado.
- Windows e Linux: não testados.

## Vídeo
- [Assistir à aula 03](https://youtu.be/imAv1KabLEo) (disponível a partir de 16/12/2026)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)

[Voltar ao índice](../README.md)
