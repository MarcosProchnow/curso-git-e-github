# Aula 11: Codespaces: criar, usar, cotas e custos

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Criar, usar, parar e apagar um Codespace sabendo o que é cobrado.

## Quando usar
Quando você quer um ambiente de programação sem instalar nada no computador.

## Passo a passo
Cota mensal consultada na documentação do GitHub em 07/12/2026: GitHub Free, 120 horas de núcleo e 15 GB; GitHub Pro, 180 horas de núcleo e 20 GB. Acima da cota, a máquina de 2 núcleos custa US$ 0,18 por hora e o armazenamento US$ 0,07 por GB ao mês. Confira os valores atuais antes de usar.

### 1. Criar
```
gh codespace create -R SEU_USUARIO/SEU_REPOSITORIO -m basicLinux32gb --idle-timeout 10m --retention-period 24h --default-permissions
```
Troque pelo seu repositório. A criação leva alguns minutos. O `gh` pede o escopo `codespace` (`gh auth refresh -s codespace`).

### 2. Listar
```
CS=$(gh codespace list -R SEU_USUARIO/SEU_REPOSITORIO --json name -q '.[0].name')
gh codespace list
```

![lista](img/01-lista.png)

### 3. Entrar
```
gh codespace ssh -c $CS -- "uname -s; git --version; python3 --version"
```

![ssh](img/02-ssh.png)

### 4. Parar e apagar
```
gh codespace stop -c $CS
gh codespace delete -c $CS
gh codespace list
```

![apagar](img/03-apagar.png)

### Pelo site
No repositório, botão **Code**, aba **Codespaces**, criar. O editor abre no navegador.

## Resultado esperado
Depois de apagar, a lista não mostra mais o Codespace.

## Cuidados
- O que não foi enviado com `push` se perde quando o Codespace é apagado.
- Codespace parado ainda ocupa armazenamento.

## O que não foi testado
- O caminho pelo site e o editor no navegador não foram demonstrados.
- A página de cobrança não foi conferida.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 11](https://youtu.be/_7OnXPPWuy8) (disponível a partir de 13/01/2027)
- [Parte 2, pelo navegador](https://youtu.be/gJiziJIJC3c) (disponível a partir de 13/01/2027, 16h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
