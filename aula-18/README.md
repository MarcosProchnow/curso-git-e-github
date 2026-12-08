# Aula 18: Matrix, cache e artifacts

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Testar em várias versões, reaproveitar dependências e guardar arquivos gerados.

## Quando usar
Quando o projeto precisa funcionar em mais de uma versão ou gera relatórios.

## Passo a passo
Em um repositório seu já clonado.

### 1. Criar `requirements.txt` e `.github/workflows/matriz.yml`
```
echo "cowsay==6.1" > requirements.txt
```
```yaml
name: Matriz
on: workflow_dispatch
jobs:
  testes:
    strategy:
      matrix:
        python: ['3.12', '3.13']
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: ${{ matrix.python }}
          cache: pip
      - run: pip install -r requirements.txt
      - run: python -V | tee relatorio.txt
      - uses: actions/upload-artifact@v7
        with:
          name: relatorio-${{ matrix.python }}
          path: relatorio.txt
```

### 2. Enviar e disparar
```
git add .
git commit -qm "Matriz com cache"
git push -q
gh workflow run matriz.yml
ID=$(gh run list --workflow matriz.yml -L 1 --json databaseId -q '.[0].databaseId')
gh run watch $ID --exit-status
```
![matriz](img/01-matriz.png)

### 3. Rodar de novo e conferir o cache
```
gh workflow run matriz.yml
ID=$(gh run list --workflow matriz.yml -L 1 --json databaseId -q '.[0].databaseId')
gh run watch $ID --exit-status
gh run view $ID --log | grep -i 'cache restored from' | cut -f1 | sort -u
```
Se o `ID` vier da execução anterior, espere alguns segundos e repita o comando.

![cache](img/02-cache.png)

### 4. Baixar os artifacts
```
gh run download $ID -D saida
cat saida/*/relatorio.txt
```
![artifacts](img/03-artifacts.png)

## Resultado esperado
Dois jobs, cache restaurado na segunda execução e um relatório para cada versão.

## Cuidados
- Artifacts expiram depois de um prazo.
- Não coloque senhas dentro de um artifact.

## O que não foi testado
- Não foi medido quanto tempo o cache economiza.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 18](https://youtu.be/q935q-6ivJk) (disponível a partir de 05/02/2027, 9h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
