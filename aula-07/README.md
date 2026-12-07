# Aula 07: Conta, SSH e token, clone, push e pull

macOS com `git version 2.54.0 (Apple Git-157)`.

## Objetivo
Entender como se identificar no GitHub, baixar um repositório e enviar e receber commits.

## Quando usar
Quando o projeto precisa sair do seu computador ou ser dividido com outras pessoas.

## Passo a passo
Crie a conta em github.com, confirme o e-mail e ative a verificação em duas etapas. Pelo terminal, a senha da conta não é aceita: use um token (endereço HTTPS) ou um par de chaves (endereço SSH).

### 1. Criar uma chave SSH
```
ssh-keygen -t ed25519 -C "maria@exemplo.com"
cat ~/.ssh/id_ed25519.pub
```
Aceite o local padrão e defina uma frase secreta. Cadastre apenas a chave **pública** (`.pub`) em Settings, SSH and GPG keys. Na aula foi usada uma chave descartável, que nunca foi cadastrada.

### 2. Ou criar um token
Em Settings, Developer settings. Dê um prazo de validade e só as permissões necessárias. Nunca compartilhe o token nem a chave privada.

### 3. Baixar o repositório do curso
```
git clone https://github.com/MarcosProchnow/curso-git-e-github.git
cd curso-git-e-github
ls
git remote -v
```
Repositório público não pede identificação para o clone. O apelido do endereço é `origin`.

![clone](img/01-clone.png)

### 4. Preparar um destino de treino
```
git init --bare ~/servidor.git
cd ~/receitas
git remote add origin ~/servidor.git
git remote -v
```
Na aula, a pasta `servidor.git` faz o papel do GitHub. No seu caso, use o endereço do seu repositório. `receitas` é um repositório com um commit na `main`.

![remote](img/02-remote.png)

### 5. Enviar
```
git push -u origin main
git status -sb
```
O `-u` liga a sua branch à do servidor. Depois basta `git push`.

![push](img/03-push.png)

### 6. Receber
```
git pull
cat bolo.txt
git log --oneline
```
Antes deste passo, um colega fictício enviou um commit com os ovos.

![pull](img/04-pull.png)

## Resultado esperado
O commit do colega aparece no seu histórico.

## Cuidados
- Nunca mostre a chave privada nem o token.
- Faça `git pull` antes de começar a trabalhar.

## O que não foi testado
- Push e pull foram feitos com uma pasta local no lugar do GitHub.
- Cadastro da conta, da chave e do token não foi gravado nem testado nesta aula.
- Windows e Linux: não testados.

## Vídeo
- [Assistir à aula 07](https://youtu.be/u_XnPtN-HrU) (disponível a partir de 30/12/2026)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)

[Voltar ao índice](../README.md)
