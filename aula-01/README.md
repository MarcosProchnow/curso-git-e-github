# Aula 01: O que são Git e GitHub, instalação e configuração

macOS com `git version 2.54.0 (Apple Git-157)`.

## Objetivo
Entender a diferença entre Git e GitHub, conferir a instalação, configurar o Git e fazer o primeiro commit.

## Quando usar
Quando as cópias de uma pasta começam a se multiplicar ("projeto final", "projeto final 2") e você não sabe mais o que mudou, quando mudou e como voltar. O Git guarda o histórico do projeto como uma série de commits.

| Termo | O que é |
|---|---|
| Git | Programa que roda no seu computador e guarda o histórico. Funciona sem internet |
| GitHub | Serviço na internet que guarda repositórios Git e ajuda a colaborar |
| Repositório | A pasta do projeto com o histórico dentro |
| Commit | Um ponto salvo no histórico |
| Branch | Uma linha paralela de trabalho |
| Remoto | A cópia do repositório que fica na internet |

## Passo a passo

### 1. Instalar
- macOS: ao digitar `git --version` sem o Git instalado, o sistema oferece as ferramentas de linha de comando da Apple. Outra opção: `brew install git`.
- Windows: instalador Git for Windows, em git-scm.com.
- Ubuntu e Debian: `sudo apt-get install git`. Fedora: `sudo dnf install git`.

### 2. Conferir a versão
```
git --version
```
![Versão do Git](img/01-versao.png)

O número pode ser diferente no seu computador.

### 3. Configurar
```
git config --global user.name "Maria Aluna"
git config --global user.email "maria@exemplo.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global --list
```
Troque o nome e o e-mail pelos seus. Eles ficam gravados em cada commit. A linha do editor é para quem usa o VS Code.

![Configuração](img/02-configuracao.png)

### 4. Primeiro commit
```
mkdir meu-projeto
cd meu-projeto
git init
echo "# Meu projeto" > README.md
git status
git add README.md
git commit -m "Primeiro commit"
git log --oneline
```
![Primeiro commit](img/03-primeiro-commit.png)

## Resultado esperado
O `git log --oneline` mostra um código curto e a mensagem "Primeiro commit". O código muda de um computador para outro.

## Cuidados
- Mais para frente, use no Git o mesmo e-mail da conta do GitHub, para os commits ficarem ligados ao seu perfil.
- A configuração com `--global` vale para todos os projetos do usuário naquele computador.

## O que não foi testado
- Instalação no Windows e no Linux: só a fonte oficial foi lida, nada foi executado.
- Aviso de instalação das ferramentas da Apple: não reproduzido.
- Abertura do VS Code pelo `core.editor`: não testada.

## Vídeo
- [Assistir à aula 01](https://youtu.be/lr7leFZpcuo) (disponível a partir de 09/12/2026)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)

[Voltar ao índice](../README.md)
