# Aula 12: devcontainer.json: ambiente reproduzível

macOS com `git version 2.54.0 (Apple Git-157)` e `gh` 2.103.3.

## Objetivo
Descrever o ambiente em um arquivo para o Codespace nascer configurado.

## Quando usar
Quando várias pessoas precisam do mesmo ambiente.

## Passo a passo
Trabalhe dentro de um repositório seu já clonado.

### 1. Escrever o arquivo
```
mkdir .devcontainer
cat > .devcontainer/devcontainer.json <<'FIM'
{
  "name": "Receitas",
  "image": "mcr.microsoft.com/devcontainers/python:3",
  "features": {"ghcr.io/devcontainers/features/sshd:1": {}},
  "postCreateCommand": "pip install --user cowsay",
  "customizations": {"vscode": {"extensions": ["ms-python.python"]}}
}
FIM
```
`image` é a base, `features` acrescenta ferramentas, `postCreateCommand` roda depois de criar e `extensions` vale para o VS Code.

![arquivo](img/01-arquivo.png)

### 2. Enviar
```
git add .devcontainer
git commit -m "Configura o ambiente"
git push
```

### 3. Criar o Codespace
```
gh codespace create -R SEU_USUARIO/SEU_REPOSITORIO -m basicLinux32gb --idle-timeout 10m --retention-period 24h --default-permissions
```

### 4. Conferir
```
CS=$(gh codespace list -R SEU_USUARIO/SEU_REPOSITORIO --json name -q '.[0].name')
gh codespace ssh -c $CS -- "python3 --version; python3 -m cowsay -t Pronto"
```

![pronto](img/02-pronto.png)

### 5. Apagar
```
gh codespace delete -c $CS --force
```

![apagar](img/03-apagar.png)

## Resultado esperado
O Python responde e o pacote instalado pelo comando funciona.

## Cuidados
- Se mudar o arquivo, use **Rebuild Container**.
- Nunca coloque senhas no arquivo.

## O que não foi testado
- A extensão do VS Code e o Rebuild Container não foram demonstrados.
- Windows e Linux (computador local): não testados.

## Vídeo
- [Assistir à aula 12](https://youtu.be/PduzhNtSPag) (disponível a partir de 15/01/2027)
- [Parte 2, pelo navegador](https://youtu.be/lxPZn1LVgT8) (disponível a partir de 15/01/2027, 16h)
- [Playlist do curso](https://www.youtube.com/playlist?list=PLT45dMSb2C_I)
- [Repositório de treino](https://github.com/MarcosProchnow/curso-git-pratica)

[Voltar ao índice](../README.md)
