# Aula 16: Primeiro CI: testes em push e pull request

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Rodar os testes automaticamente a cada envio e antes de juntar um pull request.

## Quando usar
Sempre que o projeto tiver testes.

## Passo a passo
Em um repositório seu já clonado, com a pasta `.github/workflows`.

### 1. Código e teste
```
printf 'def soma(a, b):\n    return a + b\n' > calc.py
printf 'import unittest\nfrom calc import soma\n\nclass Teste(unittest.TestCase):\n    def test_soma(self):\n        self.assertEqual(soma(2, 3), 5)\n' > test_calc.py
python3 -m unittest
```

### 2. Criar `.github/workflows/ci.yml` e enviar
```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
jobs:
  testes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: python3 -m unittest -v
```
```
git add .
git commit -qm "Testes e CI"
git push -q
```
![ci](img/01-ci.png)

### 3. Errar de propósito em um ramo
```
git switch -qc ajuste-soma
sed -i '' 's/a + b/a - b/' calc.py
git commit -qam "Muda a soma"
git push -qu origin ajuste-soma
gh pr create --title "Muda a soma" --body "Teste do CI"
gh pr checks --watch
```
No Linux, use `sed -i` sem as aspas vazias.

![falhou](img/02-falhou.png)

### 4. Corrigir e juntar
```
sed -i '' 's/a - b/a + b/' calc.py
git commit -qam "Corrige a soma"
git push -q
gh pr checks --watch
gh pr merge --squash --delete-branch
```
![passou](img/03-passou.png)

## Resultado esperado
A verificação falha com o erro, passa com a correção e o pull request é juntado.

## Cuidados
- O CI avisa, mas não impede o merge. Para obrigar, é preciso proteger o ramo.

## O que não foi testado
- Proteção de branch não foi configurada nesta aula.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 16](https://youtu.be/MydL0CJiqf4) (disponível a partir de 29/01/2027, 9h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
