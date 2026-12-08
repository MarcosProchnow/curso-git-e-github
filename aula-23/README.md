# Aula 23: Segurança: secret scanning, Dependabot, 2FA e permissões

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Conferir as proteções do repositório e limitar o que a automação pode fazer.

## Quando usar
Em todo repositório.

## Passo a passo
Troque o usuário e o repositório pelos seus.

### 1. Conferir secret scanning e proteção de push
```
gh api repos/MarcosProchnow/curso-git-pratica -q '.security_and_analysis | .secret_scanning.status, .secret_scanning_push_protection.status'
```
![protecoes](img/01-protecoes.png)

### 2. Ligar os alertas e criar um exemplo vulnerável
```
gh api -X PUT repos/MarcosProchnow/curso-git-pratica/vulnerability-alerts
mkdir exemplo
echo "requests==2.19.0" > exemplo/requirements.txt
git add exemplo
git commit -qm "Pacote antigo de exemplo"
git push -q
```
Espere um ou dois minutos.
```
gh api "repos/MarcosProchnow/curso-git-pratica/dependabot/alerts?state=open" -q '.[:5][] | .security_advisory.severity + "  " + .dependency.package.name + "  " + .security_advisory.ghsa_id'
```
![alertas](img/02-alertas.png)

### 3. Remover o exemplo
```
git rm -rq exemplo
git commit -qm "Remove o pacote vulnerável"
git push -q
```

### 4. Permissões mínimas no workflow
```
cat > .github/workflows/ci.yml <<'FIM'
name: CI
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  testes:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: python3 -m unittest -v
FIM
git commit -qam "CI só com leitura"
git push -q
ID=$(gh run list --workflow ci.yml -L 1 --json databaseId -q '.[0].databaseId')
gh run watch $ID --exit-status
```
![permissoes](img/03-permissoes.png)

### 5. Conta
Ative o 2FA em **Settings > Password and authentication** e guarde os códigos de recuperação.

## Resultado esperado
Os alertas aparecem para o pacote antigo e o teste passa com permissão só de leitura.

## Cuidados
- Se uma senha vazar, troque-a: apagar o commit não basta.
- A proteção de push reconhece chaves de serviços conhecidos, não qualquer senha.

## O que não foi testado
- O bloqueio de um push com segredo não foi demonstrado.
- A ativação do 2FA não foi gravada.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 23](https://youtu.be/87mW2dxPyf0) (disponível a partir de 24/02/2027, 9h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
